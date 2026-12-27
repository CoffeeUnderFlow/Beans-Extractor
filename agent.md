# agent.md — the complete manual for Beans Extractor

Written for the author (CoffeeUnderFlow) and for Claude. Goal: someone who has never seen the project can read this file and understand it, maintain it, or rebuild it. Where a detail is only known from memory of the code rather than from the file itself, it says "check the file".

Contents: 1 Product · 2 Principles · 3 Stack · 4 Repo layout · 5 Startup and runtime · 6 Backend modules · 7 Data on disk · 8 API reference · 9 Download pipeline · 10 Engine updates · 11 App updates · 12 Front end · 13 Design system · 14 Animations · 15 UI rules the owner decided · 16 Build, installer, release · 17 Licensing · 18 Testing · 19 Working with the owner · 20 Known gaps · 21 Rebuild order

---

## 1. Product
**Beans Extractor** is a free, open-source Windows desktop media downloader ("Paste a link. Get the file."). The user pastes a link, sees title, thumbnail and formats, and downloads video (MP4), audio (MP3 with cover art and tags) or images. It also does playlists and optional subtitles.
- Author: CoffeeUnderFlow. Site: https://coffeeunderflow.in/. Repo: https://github.com/CoffeeUnderFlow/Beans-Extractor.
- It is a semester project, shipped as a signed-less Inno Setup installer (Windows 10/11, 64-bit).
- Everything runs locally. The only network use besides the sites the user pastes: GitHub (app update check, installer download) and PyPI (yt-dlp engine update check).

## 2. Principles (why it looks and behaves the way it does)
1. **One window, one job.** A single home screen with a pill input; everything else is a drawer, a dialog or Settings.
2. **Never block the user.** Long work (inspect, download, update) runs in background threads; the UI polls.
3. **Local and private.** The Flask server only answers 127.0.0.1 and checks Host and Origin. Cookies stay on the PC.
4. **Fail friendly.** Raw yt-dlp errors are mapped to plain sentences (errors.py) and shown as toasts.
5. **Sites change; the engine must be updatable** without reinstalling the app (engine wheel override).
6. **Calm UI.** Dark first, one accent colour (amber), no pulsing, no native Windows message boxes, soft motion only.

## 3. Stack
- **Python 3.10+**, Flask (local API and page serving), **pywebview** (native window with WebView2).
- **yt-dlp** (most sites; installed as `yt-dlp[curl-cffi]`), **curl_cffi** (browser impersonation, needed for TikTok), **gallery-dl** (image galleries; run as a helper process through the app's own exe with `--gallery-dl`), **FFmpeg** (`ffmpeg.exe` shipped beside the app; merge, MP3 conversion, subtitle embedding).
- Front end: plain HTML, CSS and vanilla JavaScript. No framework, no build step, no external fonts or CDNs (system font stack).
- Packaging: **PyInstaller** (onedir, `BeansExtractor.spec`) then **Inno Setup 7** (`installer.iss`).
- `requirements.txt` lists the Python packages (check the file for exact pins).

## 4. Repo layout
```text
Beans-Extractor/
├── app.py                  # startup only (see section 5)
├── core.py                 # re-exports the base layer
├── engine.py config.py state.py errors.py system.py history.py security.py   # base layer
├── cleanup.py ytdlp_opts.py subtitles.py extractors.py downloader.py        # features
├── routes/
│   ├── __init__.py         # imports every route module (this registers the routes)
│   ├── engine_routes.py    # engine + app updates, restart
│   ├── inspect_routes.py   # /api/inspect, cancel, active-count
│   ├── settings_routes.py  # settings, theme, cookies, folder picker
│   ├── history_routes.py   # url + download history, progress, reveal, serve
│   └── system_routes.py    # ping, clipboard, license files, index page
├── templates/index.html    # home screen; includes sidebar.html
├── templates/sidebar.html  # sidebar, downloads drawer, settings, legal templates
├── static/main.js style.css        # home screen logic and styles
├── static/sidebar.js sidebar.css   # shell, drawer, settings, updates; design tokens
├── BeansExtractor.spec     # PyInstaller
├── installer.iss + wizard/ # Inno Setup script and wizard images (BMP)
├── icon.ico bean.svg assets/       # app icon, logo source, README images
├── ffmpeg.exe              # not in git (large); bundled at build time
├── LICENSE (GPL-2.0)  THIRD_PARTY_NOTICES.md  licenses/GPL-3.0.txt
├── README.md  agent.md  RELEASE_NOTES_x.y.z.md
└── requirements.txt  .gitignore
```

## 5. Startup and runtime
`app.py` order matters:
1. **`--gallery-dl` guard first.** If `argv[1] == '--gallery-dl'` the exe behaves as gallery-dl (UTF-8 stdout fix, then `gallery_dl.main()`) and exits. This must stay above everything else so the helper never opens a window or touches history.
2. `import core` (loads engine, config, state, history, security), `import cleanup` (purges stale cache, starts a daily cleaner), `import routes` (registers every route).
3. If env `BEANS_RESTARTED` is set (set by the Restart feature), wait up to 10 s for port 5000 to be free.
4. `pick_free_port()` (prefers 5000, else any free port), set `ALLOWED_HOSTS` to that port, start Flask in a daemon thread, wait until it accepts connections.
5. `webview.create_window('Beans Extractor', url, 1024x768, resizable)` then `webview.start(icon=icon.ico)`.

**Security gate** (`security.py`, `@app.before_request`): reject any request whose Host is not in `ALLOWED_HOSTS` (403); for POST/PUT/PATCH/DELETE also check the Origin/Referer host. This stops web pages from driving the local API.

**Restart** (`/api/restart`): spawns the app again (exe when frozen, `python app.py` otherwise) with `BEANS_RESTARTED=1`, then `os._exit(0)`. The UI shows a full-screen overlay of white dots meanwhile.

## 6. Backend modules
Layering is by star-import chains; every module ends with `__all__ = [n for n in dir() if not n.startswith('__')]`.

| Module | Role |
|---|---|
| `engine.py` | If a newer `yt_dlp-*.whl` is in `%APPDATA%\Beans Extractor\engine`, put it first on `sys.path` (keeps only the newest wheel). Else the bundled yt-dlp is used. |
| `config.py` | `APP_VERSION`, `GITHUB_REPO`, `UPDATE_API_URL`, paths (`APP_DATA_DIR`, `COOKIE_PATH`, `SETTINGS_FILE`), `DEFAULT_CONFIG`, `CONFIG`, `normalize_download_dir`, `clamp_parallel` (1–4). |
| `state.py` | The one Flask `app`, `TASKS`, `TASKS_LOCK` (RLock), `CANCEL_EVENTS`, `ACTIVE_PROCESSES`, `TERMINAL_TASK_STATUSES`, `DownloadLimiter` (resizable semaphore) as `DOWNLOAD_SLOTS`, `CURRENT_TASK_ID`, `DownloadCancelled`. `CURRENT_TASK_ID` is reassigned, so other modules must use `state.CURRENT_TASK_ID`. |
| `errors.py` | `strip_ansi`, `classify_error` (raw message to friendly sentence, e.g. sign-in required, geo-block, unsupported URL, network). |
| `system.py` | `is_online`, `read_clipboard_text` (PowerShell/ctypes clipboard read so no browser permission prompt), version comparison helpers. |
| `history.py` | URL history and download history JSON files, atomic writes, `HISTORY_LIMIT = 100`, `update_url_history`, `upsert_download_history`. |
| `security.py` | Host/Origin gate, `pick_free_port`. |
| `core.py` | Re-exports the above for the feature modules. |
| `cleanup.py` | Deletes files older than 30 days inside `<download_dir>\.beans` (the resumable cache) at start and daily; removes empty folders. |
| `ytdlp_opts.py` | `find_program` (ffmpeg next to the app first, then PATH), `get_base_opts` (noplaylist, socket_timeout 15, resumable parts, ffmpeg location, `cookiefile` when `cookies.txt` exists and is non-empty). |
| `subtitles.py` | Fetch subtitles for the chosen language and embed them with FFmpeg. Prefers the `<lang>-orig` track for auto-generated captions. |
| `extractors.py` | `_inspect_url` (yt-dlp metadata; falls back to gallery-dl for image pages), playlist detection and entry list, gallery-dl image extraction. |
| `downloader.py` | `/api/download` and `/api/cancel`. The worker function is a closure inside `api_download` (a known cleanup candidate). |

## 7. Data on disk
`%APPDATA%\Beans Extractor\` (never touched by reinstall/update):
- `settings.json` — `download_dir`, `include_subtitles`, `subtitle_language`, `max_parallel` (1–4, default 2). Download dir is always normalised to end in a `Beans Extractor` folder (default `~\Downloads\Beans Extractor`).
- `url_history.json`, `download_history.json` (max 100 each), `cookies.txt` (Netscape format, private).
- `engine\yt_dlp-*.whl` — engine updates.

Download folder layout:
```text
<download_dir>\Video\      MP4 files, playlists in Video\<playlist name>\
<download_dir>\Audio\      MP3 files
<download_dir>\Images\     gallery images
<download_dir>\.beans\     resumable partial files (purged after 30 days)
```
Install folder (default per-user `%LocalAppData%\Programs\Beans Extractor`): exe, `_internal`, `LICENSE`, `THIRD_PARTY_NOTICES.md`, `licenses\`.
Temp: `%TEMP%\BeansExtractorUpdate\` holds a downloaded app installer.

## 8. API reference (all JSON, all local)
| Route | Notes |
|---|---|
| `GET /` | index page |
| `GET /api/ping` | `{online}` connectivity check for the offline banner |
| `POST /api/inspect` | body `{url, request_id}`. Runs `_inspect_url` in a background thread (`INSPECT_JOBS`, 60 s `INSPECT_TIMEOUT`). Returns `{success, data}` where data is a video `{original_url,title,duration,thumbnail,formats[]}`, an image gallery, or a `{type:'playlist',entries[],count,skipped,truncated,...}`. 499 when cancelled, 504 on timeout |
| `POST /api/inspect/cancel` | `{request_id}` stops a running inspect |
| `GET /api/active-count` | number of running downloads (used before restart/install) |
| `POST /api/download` | `{url, mode:'video'\|'mp3'\|'image', height, format_id, image_url, playlist fields}`; returns `{task_id,status}`. 409 for an identical duplicate task |
| `POST /api/cancel` | `{task_id}` |
| `GET /api/progress/<id>` and list | task dicts: `status, percent, overall_percent, title, error, filepath...` |
| `GET /api/history/urls`, `/api/history/downloads` + DELETE/clear | |
| `POST /api/reveal/<id>`, `GET /api/serve/<id>` | open the file in Explorer / serve thumbnails and files |
| `GET/POST /api/settings` | read and save config (clamped, persisted); changing `max_parallel` resizes `DOWNLOAD_SLOTS` live |
| `GET/POST /api/theme` | `'dark'`/`'light'` persisted |
| `POST /api/select-folder` | native folder picker |
| `GET /api/clipboard` | clipboard text for the Paste button |
| `POST /api/cookies` (upload), `DELETE`, `GET /api/cookies/status` | |
| `GET /api/engine`, `/api/engine/check`, `POST /api/engine/update` | engine version info, PyPI check (adds `notes_url` to the yt-dlp release page), wheel download/install |
| `GET /api/update-check` | latest GitHub release: `latest, current, update_available, url, notes[], installer` |
| `POST /api/app-update/start`, `GET /api/app-update/status`, `POST /api/app-update/install` | in-app update (section 11) |
| `POST /api/restart` | section 5 |
| `GET /api/license-files`, `POST /api/license-files/open` | whitelist of LICENSE, THIRD_PARTY_NOTICES.md and `licenses\*`; opens in Notepad |

## 9. Download pipeline
**Inspect.** yt-dlp extracts metadata; formats are reduced to one entry per height (highest first). If yt-dlp fails or the page is an image gallery, gallery-dl is run as a subprocess of the exe (`BeansExtractor.exe --gallery-dl ...`). TikTok works because yt-dlp uses curl_cffi to impersonate a browser.

**Modes.**
- `video`: format string like `bestvideo[height<=H]+bestaudio/best[height<=H]` (or best when no height), `merge_output_format = mp4`, output `Video\<title>.mp4`.
- `mp3`: best audio, FFmpeg postprocessor to MP3, thumbnail and metadata embedded, output `Audio\`.
- `image`: gallery-dl downloads the chosen images to `Images\`.
- File names come from the title, sanitised; a numbered suffix avoids collisions. Cache key: hash of URL + mode + height + format (`make_download_cache_key`), partials live in `.beans\<key>`.

**Tasks.** `TASKS[task_id]` moves through `queued → starting → downloading → merging → (subtitles → embedding) → completed`, or `failed`, `cancelling → cancelled`, `interrupted`. Terminal set is in `state.py`. Progress comes from the yt-dlp hook (percent is monotonic via `progress_floor`; merging and embedding are pinned near 90–94%).

**Queue.** FIFO. `DownloadLimiter` allows `max_parallel` workers; the rest wait as `queued`. Raising the limit mid-queue lets waiting tasks start. Cancelling a queued task removes it without ever taking a slot. Playlists create one normal task per ticked video, in playlist order.

**Playlists.** The picker shows every entry with checkbox, thumbnail, duration; "Select all" toggles; one quality choice applies to all (Best, 1080p, 720p, 480p, Audio MP3). Files go to `Video\<playlist name>` or `Audio\<playlist name>`; a retry of a failed item inherits its playlist folder.

**Subtitles.** Optional (Settings). Language from settings; fetched, converted and embedded into the MP4 with FFmpeg; status `subtitles` then `embedding`.

**Cookies.** If `cookies.txt` exists it is passed to yt-dlp as `cookiefile`. Used for age-restricted or sign-in content.

**Errors.** `classify_error` maps messages; the task gets `status: failed` and a friendly `error`. The drawer shows Retry for failed items.

## 10. Engine updates (yt-dlp)
- At startup `engine.py` loads the newest wheel in the engine folder, else the bundled yt-dlp.
- `GET /api/engine/check` compares the installed version with PyPI. If newer, the UI shows the **engine update dialog** (cannot be dismissed, only minimized to a bottom chip), because broken extractors are the most common failure.
- `POST /api/engine/update` downloads the wheel from PyPI into the engine folder (verified), keeps one wheel, and reports ready. The user then presses **Restart** (the app restarts itself; no second confirm unless downloads are running).
- Notes line is always "Fixes and improvements for supported sites" plus a "See full changes" link to the yt-dlp release page.

## 11. App updates
1. `GET /api/update-check` asks `UPDATE_API_URL` (GitHub `releases/latest`; drafts and pre-releases are ignored). `notes` = first 6 plain lines of the release body (`_release_notes`: strips markdown, links, code, HTML; skips title headings; stops at the first heading after the bullets; max 150 chars per line). `installer` is true when the release has a `*-Setup.exe` asset under `https://github.com/<repo>/releases/download/`.
2. The dialog offers **Not now** (remembered per version in `localStorage['beans-app-bar-dismissed']`) and **Update**.
3. **Update** calls `/api/app-update/start`: the server re-fetches the release itself (never trusts the page), downloads the installer to `%TEMP%\BeansExtractorUpdate`, checks size and the SHA-256 digest GitHub publishes, then phase `ready`.
4. **Install and restart** calls `/api/app-update/install`: runs the installer with `/SILENT /SUPPRESSMSGBOXES /NOCANCEL /CLOSEAPPLICATIONS` detached, then `os._exit(0)`. The installer's `[Run]` entry (no `skipifsilent`) relaunches the app.
5. Works only for per-user installs (a Program Files install needs admin rights, so a silent update cannot write there).
6. Write release notes as plain bullets first; see section 16.

## 12. Front end
**Shell.** `.beans-app-shell` (fixed, full window) contains the left sidebar (72 px collapsed, 240 px expanded), the home content, the downloads drawer (right), the Settings modal, toasts and dialogs. `window.*` functions connect the two scripts (`triggerDownload`, `resetToPhase2`, `openSettingsModal`, `showRestarting`, `beansConfirm`, ...).

**Home (index.html + main.js).** Three phases toggled with `display`:
- `#phase-2` input: hero text "Paste a link. / Get the file.", pill form `#inspect-form` with `#url-input`, `#inspect-clear` ("Clear"), `#inspect-btn` (text `#btn-text`, dots `#btn-loader`), `#inspect-stop` (✕).
- `#phase-3` result, one of: `#video-ui` (thumbnail, title, duration, quality pills `#quality-grid`, Download button), `#image-ui` (carousel + selectable grid + "Download selected"), `#playlist-ui` (list + quality pills + Download).
- Error banner `#error-banner`; offline banner.

**Input pill logic** (`syncInspectButton`, `pasteFromClipboard`, `isMusicLink`):
- Empty field: main button says **Paste** and fills from `/api/clipboard` (fallback `navigator.clipboard`). Field has text: **Extract**.
- While inspecting: the button keeps its 108x46 size and shows four white bouncing dots; the ✕ **Stop** button appears on the right (Esc also stops; `/api/inspect/cancel` plus AbortController).
- **Clear** (text pill, left of the main button) appears only while the whole link is selected and the input or Clear is focused; never during a lookup. Never all three of Clear, main, Stop at once. Selected link text is `greenyellow`.
- Links on `music.youtube.com` preselect the Audio·MP3 pill (single videos and playlists).

**Settings (sidebar.html + main.js/sidebar.js).** Tabs: Preferences (download folder + picker, subtitles switch + language, Appearance switch, **Parallel downloads stepper**, Cookies upload/remove with green "Uploaded" state) and About (version, engine status with Check/Update, app update, links: Website, Source code, Troubleshooting, Report a problem; Privacy, Terms, Licenses). Legal pages render from `<template id="legal-…">` blocks into `#legal-body`; Licenses also lists openable license files; Troubleshooting ends with an "Open GitHub Issues" button.
- **Theme** changes only through the switch button (`#beans-theme-toggle`, role switch), never by clicking the row.
- **Parallel stepper** (`#setting-max-parallel`, role spinbutton): − / + buttons, arrow keys, Home/End, mouse wheel (throttled 140 ms); an odometer digit strip (1–4) rolls with a mask fade; four ticks fill as a micro progress bar; readout fades between Gentle / Balanced / Fast / Maximum.

**Drawer (sidebar.js).** Download icon in the header and sidebar opens it. Sections: running (progress bars, cancel), queued, history (open folder, retry, remove). Polls `/api/progress` every second while open or while tasks run; badge count on the nav button.

**Sidebar URL history.** Clock icon expands history; clicking an entry calls `analyzeUrl` (fills the field and submits).

**Dialogs.** `window.beansConfirm({title,message,confirmText,cancelText,danger})` replaces every native `confirm()`. Info icons (ⓘ) open a click-to-open tip (`CLICK_TIP`); other icons use hover tips. Toasts via `toast(message, kind, ms)`; empty-history clears just toast "…is already empty."

**Update dialog** (`showDialog`, `engineRender`, `appBar`; styles injected by JS as `#beans-upd-style` so it never depends on sidebar.css):
- Centred card: icon, title, one-line text, "What's new" box (always shown, so the card keeps a constant height, `min-height 380px`), buttons.
- Engine: phases avail → downloading → ready → error; minimize (button, Esc, backdrop) docks it as a bottom-centre chip; no way to ignore it.
- App: Offer → Downloading… x% → Ready (Later / Install and restart) → error (Download manually / Try again).
- Primary buttons are the accent colour, no pulsing, no focus ring on click.
- Sync rule: dialog, chip and Settings About always show the same state (`engineUi`, `setEngine`).

## 13. Design system
**Feel:** dark, quiet, rounded, amber accent. Inspired by iOS/macOS sheets: pills, soft shadows, frosted layers.
**Tokens** (`:root` in sidebar.css, light theme overrides under `[data-theme="light"]`):
```text
dark : --bg-main #0a0a0b  --bg-card #161618  --bg-input #1f1f22  --text-main #f5f5f7  --text-muted #98989f  --border #2c2c30
light: --bg-main #fafafa  --bg-card #fff     --bg-input #f2f2f4  --text-main #0f172a  --text-muted #64748b  --border #e6e6ea
accent #d97706 (hover #f59e0b dark / #b45309 light)  success #10b981 / #059669  error text #ef4444 / #dc2626
derived (color-mix): --ctrl-bg 5%  --ctrl-bg-hover 9%  --accent-tint 14%  --accent-tint-strong 24%  --accent-line 45%
```
- **Font:** system stack (-apple-system, SF Pro, Segoe UI Variable, ...). No web fonts.
- **Radii:** pills 999px, buttons 10–14px, cards 14–20px, input pill 999px. **Spacing:** 6/8/12/18 px rhythm. Shadows: `--shadow` for floating layers, glow `0 12px 32px rgba(0,0,0,.25)` on the input pill, accent halo on focus (`0 0 0 4px --accent-tint`).
- **Background:** a faint amber radial gradient at the top (`radial-gradient(1100px 520px at 62% -8%, accent 9%, transparent)`).
- **Components:** quiet round icon buttons; "pill" quality buttons (`.pill-btn`, active = accent tint); `.btn-primary` accent filled; `.beans-settings-button` soft pill; iOS-style switches (46x28, white knob, accent when on); badge counts in accent with black text.
- **z-index map:** drawer scrim 1190, drawer 1200, update dialog and chip 1100, Settings modal 1300/1301, tooltips 1600, toast 1700, confirm 2000, restart overlay 3000, context menu 9999 (legacy, unused).
- **Layout rule:** keep the "RESPONSIVE — must stay LAST" block at the end of sidebar.css; new rules go above it.
- **Window:** 1024x768 default, must work half-width (split screen) without shifted elements; Settings height `min(722px, 96vh)` so no scrollbar on Preferences or About.

## 14. Animations (all soft, none pulse)
| Name | Where | Spec |
|---|---|---|
| `bouncePattern` | `.loader-dots` in the Extract button, update button, restart overlay | 1.2 s infinite, scale .4→1.1→.4, opacity .4→1; delays -0.45/-0.30/-0.15/0 s; dots white, 8 px (22 px with 18 px gap in the restart overlay) |
| `beansFadeIn` | Settings tab panels | .18 s, opacity 0→1 and 3 px rise |
| `beansConfirmFade` / `beansConfirmPop` | confirm dialog | backdrop fade, card scale .96 + 6 px rise |
| `ctx-in` | legacy context menu | scale .88→1 |
| Odometer strip | Parallel stepper | `transform: translateY` with `cubic-bezier(.3,1.35,.5,1)` over .38 s, mask-image top/bottom fade |
| Readout fade | stepper text | 140 ms opacity + 3 px shift |
| Switch knob | theme / subtitles | .25 s ease |
| Update dialog | open/close | opacity + small scale, backdrop blur; chip docks to bottom centre |
| Toast | bottom centre | fade/slide in, auto hide 4.5 s |
Restart overlay: full-screen, white dots only (text deliberately removed).

## 15. UI rules the owner decided (do not undo)
- No native `confirm()`; use `beansConfirm`.
- No pulsing buttons. Update buttons use the accent colour because the Extract button is blurred behind the modal.
- Engine update cannot be ignored; app update can ("Not now").
- Restart button sits below Settings in the sidebar, asks to confirm, overlay shows white dots only.
- Theme toggles only from the switch. Info icons open on click.
- Max parallel 1–4, default 2, odometer stepper.
- Input pill: Paste→Extract, Clear left, Stop right (rules in section 12).
- YouTube Music links default to MP3.
- Release notes are short plain bullets (first 6 lines feed the dialog).
- Installer keeps user data on uninstall unless the user says Yes to the question (default No).

## 16. Build, installer, release
**Version in two places:** `APP_VERSION` in `config.py` and `#define MyAppVersion` in `installer.iss`.
```powershell
python -m PyInstaller BeansExtractor.spec --noconfirm --clean   # ALWAYS rebuild; Inno only packs dist\
# then compile installer.iss in Inno Setup 7 -> Output\BeansExtractor-<version>-Setup.exe
```
- Spec must bundle `templates`, `static`, `ffmpeg.exe`, `icon.ico` and include yt-dlp/gallery-dl/curl_cffi data. New backend modules are found through the imports in `app.py`.
- `installer.iss`: AppId `{288553C3-9D4A-4ED0-BD72-F21F876B6A98}`, per-user install (`PrivilegesRequired=lowest`), `WizardStyle=modern dynamic`, side/small images in `wizard\` (light) and `...DynamicDark` variants, `InfoBeforeFile=LICENSE`, files: `dist\BeansExtractor\*`, `LICENSE`, `THIRD_PARTY_NOTICES.md`, `licenses\GPL-3.0.txt`; `[Run]` relaunch without `skipifsilent`; Code section asks whether to delete `%APPDATA%\Beans Extractor` and `%LOCALAPPDATA%\Beans Extractor` (default No). `CloseApplications=yes`.
- Wizard art: 164x314 banner (dark panel, bean icon, "Beans Extractor", orange line, "by CoffeeUnderFlow"), 55x55 logo; extra sizes for DPI. Made from `bean.svg` (orange gradient `#F69C0E→#D97A00` rounded square with a dark bean glyph).

**Release steps**
1. Bump the version in both places; write `RELEASE_NOTES_x.y.z.md`.
2. Rebuild with PyInstaller `--clean`; run `dist\BeansExtractor\BeansExtractor.exe` and smoke test.
3. Compile the installer; uninstall the old app, install the new one, test again.
4. Commit, `git tag vX.Y.Z`, push with tags.
5. GitHub release for the tag (published, not draft/pre-release); attach `BeansExtractor-X.Y.Z-Setup.exe`.
6. Release text: the 6 plain bullets first (no title line above), blank line, `## Details` with the longer version, install note (SmartScreen: More info → Run anyway; installer is not code-signed).
7. On an older install: Update → Downloading → Install and restart must land on the new version.

**Optional distribution:** winget (`wingetcreate new <installer URL>`, ID `CoffeeUnderFlow.BeansExtractor`, type inno, scope user).

## 17. Licensing
App: **GPL-2.0-only** (`LICENSE`). Bundled: FFmpeg build (GPL-3.0-or-later, text in `licenses\GPL-3.0.txt`), gallery-dl (GPL-2.0), yt-dlp (Unlicense), Flask and pywebview (BSD-3), curl_cffi (MIT), Python (PSF). Credits and links appear in Settings → About → Licenses and in `THIRD_PARTY_NOTICES.md`. Keep both in step when adding a dependency. Sharing the app requires making source available (the GitHub repo does that).

## 18. Testing
The cloud sandbox cannot build or run the Windows app. Method used:
- **UI:** Playwright (Chromium) loading `index.html` with `sidebar.html` inlined and all `/api/*` routes stubbed. Checks: stepper (click, keys, wheel), theme only via the switch, About visible, button states, dialog flows, no page errors.
- **Backend:** Flask test client with a stub yt-dlp (writes files, tracks concurrency): duplicate 409, max 2 concurrent, playlist order and folders, limit raised mid-queue, cancelling a queued task, inspect cancel 499 and timeout 504, settings clamping and persistence, cookies cycle, no stuck slots.
- **Static:** `node --check` on both JS files; an HTML tag-balance check on `sidebar.html` (a missing `</div>` once hid the About tab); an AST undefined-name check after splitting `app.py`.
- **Real-world (owner):** installed exe — YouTube, YouTube Music, TikTok, Instagram, a playlist, images, parallel downloads, Stop on a slow link, Restart, engine update, app update, uninstall keeps data.
- Never claim the real UI was seen from the sandbox.

## 19. Working with the owner
- Short answers (limited usage). Deliver complete files or patch scripts (`python patch_xx.py file`), never half snippets. State what changed in one or two lines.
- The owner sometimes edits labels in `main.js`, `sidebar.js`, `sidebar.html`, `style.css`; patch rather than overwrite unless they hand the files over.
- Rejected ideas (do not propose again): top pill and top strip for updates, spinner for restart, pulsing buttons, native confirm boxes, theme change by clicking the whole row, a language switcher next to the theme.
- Commit messages: plain; Claude attribution lines are optional and the owner may drop them.

## 20. Known gaps and ideas
Installer not code-signed (SmartScreen) · Stop on a slow gallery-dl process not fully verified · long download worker closure in `downloader.py` · MAX_PATH on very long titles · clearer "sign-in required" message · duplicate `restartApp` definitions exist in `main.js` and `sidebar.js` (works; tidy later) · winget submission · light-theme visual pass.

## 21. Rebuild order (if starting from nothing)
1. `config.py`, `state.py`, `errors.py`, `system.py`, `history.py`, `security.py`, `engine.py`, `core.py`.
2. `ytdlp_opts.py`, `extractors.py` (inspect), then `/api/inspect` routes.
3. `downloader.py` with `DownloadLimiter`, progress, cancel; history routes.
4. `index.html`, `style.css`, `main.js` home flow; then `sidebar.css` tokens, `sidebar.html`, `sidebar.js` shell, drawer, settings.
5. Playlists, images (gallery-dl helper mode in `app.py`), subtitles, cookies, parallel stepper.
6. Engine update, app update (notes, in-app installer), restart.
7. Spec, installer, wizard images, licences, README, release notes.
