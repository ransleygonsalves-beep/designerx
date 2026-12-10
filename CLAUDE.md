# DesignerX — Codebase Guide

## What this app does

DesignerX is a Chrome extension for UAT (User Acceptance Testing). Designers visit any website, activate annotation mode, click anywhere to drop numbered pins with severity-tagged comments or drag to highlight a rectangular area, record the screen (with optional mic audio), attach multiple video recording entries (each with a link and a comment), export a full-site PDF report, or generate a shareable link so developers can view annotations and recordings live on the real page.

## Important: no source files

There is no `src/` directory. The original Vite/TypeScript source was lost. **All edits are made directly to the compiled files in `dist/`**. The `manifest.json` at the root is the source of truth — always copy it to `dist/manifest.json` after editing:

```bash
cp manifest.json dist/manifest.json
```

The compiled files to edit are:
- `dist/background.js` — plain ES module, human-readable
- `dist/content.js` — IIFE, minified but editable with care
- `dist/assets/sidepanel-CRpMuMsr.js` — minified React bundle; use targeted Python string replacements, never manual edits
- `dist/sidepanel.html` — thin HTML shell, rarely needs changing

When editing `sidepanel-CRpMuMsr.js`, always verify bracket balance in `bm()` afterwards:

```python
with open('dist/assets/sidepanel-CRpMuMsr.js') as f: sp = f.read()
start, end = sp.find('function bm()'), sp.find('function zm({ann:h')
bm = sp[start:end]
opens  = bm.count('(') + bm.count('{') + bm.count('[')
closes = bm.count(')') + bm.count('}') + bm.count(']')
print(opens, closes, opens - closes)  # must be 0
```

## Architecture

Three JS bundles loaded by Chrome's extension runtime:

| Bundle | Format | Purpose |
|---|---|---|
| `dist/background.js` | ES module service worker | Icon-click handler, screenshot capture, message relay |
| `dist/content.js` | IIFE | Injected into every page — pins, annotation form, float panel, share viewer |
| `dist/sidepanel.html` + `dist/assets/` | React app | Side panel UI — annotations, recording, overlay, export, share |

## Key files

| File | Purpose |
|---|---|
| `manifest.json` / `dist/manifest.json` | Extension config — permissions, content script, side panel, web_accessible_resources |
| `dist/background.js` | Service worker — mode-aware icon click, screenshot capture, side-panel open |
| `dist/content.js` | All in-page UI: pins, area overlays, drag-select, comment form, float iframe, share viewer |
| `dist/assets/sidepanel-CRpMuMsr.js` | React sidebar app — all UI state and logic |
| `dist/assets/export-ZZotpHiB.js` | PDF generation via jsPDF |
| `dist/getperm.html` | Popup page shown when mic permission is needed (opened via `window.open`) |
| `dist/getperm.js` | Calls `getUserMedia`, sends `DX_PERM_OK`/`DX_PERM_ERR` to sidebar, closes popup |
| `dist/icons/` | Extension icons at 16/32/48/128 px, rendered from `icon.svg` |

## Storage

All data lives in `chrome.storage.local`. `pageUrl` is the page URL **without its `#hash`**, read at the moment of each read/write (content script `pu()`, sidebar normalises the tab URL in `et()`), so pages that rewrite their URL after load (e.g. Shopify stripping `?_ab=0&_fd=0&_sc=1` via `history.replaceState`) still match between page and sidebar:

| Key | Value | Written by |
|---|---|---|
| `dx_${pageUrl}` | `Annotation[]` | Content script on every annotation change |
| `dx_recs_${pageUrl}` | `{id,link,comment}[]` | Sidebar on every add/delete recording entry |
| `dx_overlay_${pageUrl}` | `string` (data URL) | Sidebar when designer uploads a design overlay image |
| `dx_overlay_opacity_${pageUrl}` | `number` (0–1) | Sidebar opacity slider |
| `dx_window_mode` | `"side"` \| `"float"` | Sidebar Float/Dock toggle; read by background on every icon click |

## Message protocol

### Sidebar → content script (`chrome.tabs.sendMessage`)

| Type | Payload | Effect |
|---|---|---|
| `GET_STATE` | — | Returns `{ isAnnotating, count }` |
| `ACTIVATE_ANNOTATION` | — | Enters annotation mode |
| `DEACTIVATE_ANNOTATION` | — | Exits annotation mode, keeps pins |
| `DELETE_ANNOTATION` | `{ id }` | Removes pin, re-numbers, re-renders |
| `CLEAR_ALL` | — | Removes all pins and storage for this URL |
| `SCROLL_TO` | `{ id }` | Smooth-scrolls to pin, pulses it |
| `SET_OVERLAY` | `{ dataUrl, opacity }` | Renders design overlay image on page |
| `REMOVE_OVERLAY` | — | Removes overlay image |
| `SET_OVERLAY_VISIBLE` | `{ visible }` | Shows/hides overlay without removing |
| `SET_OVERLAY_OPACITY` | `{ opacity }` | Updates overlay transparency |
| `INJECT_FLOAT` | — | Injects floating panel iframe onto page |

### Content script → background (`chrome.runtime.sendMessage`)

| Type | Payload | Effect |
|---|---|---|
| `CAPTURE_TAB` | — | Returns `{ screenshot: base64jpeg }` via `captureVisibleTab` |
| `OPEN_SIDE_PANEL` | `{ tabId }` | Background calls `chrome.sidePanel.open({ tabId })` |

### Content → sidebar (via `window.postMessage`)

| Type | Direction | Effect |
|---|---|---|
| `DX_CLOSE_FLOAT` | float iframe → parent page | Content script removes the float wrapper div |

### Content → sidebar (via `chrome.runtime.sendMessage`)

| Type | Effect |
|---|---|
| `DEACTIVATED` | Sent when user presses Esc; sidebar updates toggle state |

## Float panel

The "↗ Float" button in the side panel switches to a floating overlay mode:

1. Saves `dx_window_mode = "float"` to storage.
2. Calls `Hu(tabId)` (ensures content script is running) then `Gt(tabId, {type:"INJECT_FLOAT"})`.
3. Content script's `injectFloat()` creates a 340×520px `position:fixed` wrapper containing:
   - A black drag-handle bar at the top (mousedown → mousemove with a transparent shield div to prevent the iframe from swallowing events)
   - An `<iframe src="chrome-extension://.../sidepanel.html">` taking the remaining height
4. `sidepanel.html` in the iframe uses the same React app. It detects it is inside an iframe via `window !== window.top`.
5. The "← Dock" button inside the iframe sends `OPEN_SIDE_PANEL` to background and `DX_CLOSE_FLOAT` to the parent page.

When the extension icon is clicked in float mode, `background.js` calls `sendInjectFloat(tabId)`, which auto-reinjects `content.js` if the tab's content script is stale.

`sidepanel.html` and `assets/*` are declared in `web_accessible_resources` so they can be loaded in an iframe on any page.

## Share link

The "⛓ Copy Share Link" button serialises the current page's annotations and recording entries into the URL hash and copies it to clipboard:

```
https://example.com/page#__dx__=[encodeURIComponent(JSON.stringify({a: annotations, r: recordings}))]
```

The payload shape is `{a: Annotation[], r: {id,link,comment}[]}`. Older share links that serialised a bare array are still supported — `content.js` detects the format and handles both.

On the receiving end, `content.js` checks `window.location.hash` on every page load. If it starts with `#__dx__=`, it decodes the data, renders read-only pins, and shows:
- A "Viewing N annotations · M recordings" toast for 5 seconds.
- If recordings are present, a floating **Recordings panel** listing each entry as a clickable link with its comment. The panel persists until dismissed with ×.

Shared annotations are read-only — hovering shows the tooltip but annotation mode is not activated.

## Content script design notes

- **All UI uses inline styles** — no CSS classes, to avoid conflicts with host-page stylesheets.
- **`text-transform: none`** is set on all form elements because many pages apply `uppercase` globally.
- Annotation mode uses `mousedown` → `mousemove` → `mouseup` in **capture phase** to intercept before the page's own handlers. A drag > 6 px triggers area-select; a click is a point annotation.
- The annotation form's internal listeners use **bubble phase** so button clicks fire before propagation is stopped.
- **`position: fixed` is unreliable** on pages that apply `transform` to `<body>` (common on SPAs). The drag-selection overlay uses `position: absolute` with page coordinates instead.
- The 400ms delay in `activate()` prevents the popup-close click from being treated as an annotation click.

## Coordinate system

Each annotation stores two representations:

- `pageX / pageY` — absolute page pixels (`clientX + scrollX`), used to position `position: absolute` elements that scroll with the page.
- `nx / ny` — normalised viewport fractions (0–1), used to draw the pin on the screenshot in the PDF.

Area annotations additionally store `area.pageX/Y/W/H` (page pixels for overlay rendering) and `area.nx/ny/nw/nh` (normalised fractions for PDF drawing).

## Background service worker

`background.js` does NOT use `openPanelOnActionClick`. Instead it listens to `chrome.action.onClicked` and reads `dx_window_mode` from a cached module-level variable (kept in sync via `chrome.storage.onChanged`) to decide whether to open the side panel or inject the float panel. This avoids `await` before `chrome.sidePanel.open()`, which would break the user-gesture requirement.

## Video recording

### Screen capture + mic

Recording is handled in the sidebar via `navigator.mediaDevices.getDisplayMedia({video:true,audio:false})`. An optional **Mic** toggle adds audio: when clicked, the sidebar checks `navigator.permissions.query({name:"microphone"})`:

- **granted** — mic enabled immediately.
- **prompt** — `window.open("getperm.html?mic", "_blank", "popup=yes")` opens a small popup that calls `getUserMedia` (Chrome will show its permission dialog there, not in the side panel where it would be auto-dismissed). The popup sends `DX_PERM_OK` / `DX_PERM_ERR` via `chrome.runtime.sendMessage`. After receiving the result the sidebar calls `chrome.tabs.update(origTab, {active:true})` to restore the original tab as `lastFocusedWindow`.
- **denied** — shows an error message with instructions to allow in Chrome settings.

At record-start, if mic is enabled, `getUserMedia({audio:true})` is called and its audio track is added to the display stream via `MediaStream.addTrack()`. All tracks are stopped in `MediaRecorder.onstop`. The recording is auto-downloaded as a `.webm` file.

### Recording entries

After recording, designers upload the `.webm` to Google Drive or Dropbox and add an entry in the sidebar. Each entry has a **link** (URL) and an optional **comment**. Multiple entries are supported per page.

- **"+ Add Recording"** button reveals an inline form (link input + comment textarea + Add/Cancel).
- Saved entries appear as cards with a clickable link, comment text, and a × delete button.
- All entries are stored as `dx_recs_${pageUrl}` (a JSON array of `{id, link, comment}`).
- Entries are included in the PDF export (one section per recording, with link and comment).
- Entries are included in the share link payload under the `r` key.

## Common gotchas

- **Extension reload vs. tab reload** — reloading the extension disconnects content scripts from existing tabs. `Hu()` in the sidebar handles re-injection via `chrome.scripting.executeScript`. The background's `sendInjectFloat()` does the same for float mode.
- **`currentWindow` unreliable from side panels** — `chrome.tabs.query({ active: true, currentWindow: true })` can return empty from a side panel. Always fall back to `lastFocusedWindow: true`.
- **`chrome.sidePanel.open()` requires a synchronous user gesture** — never `await` anything before calling it inside `chrome.action.onClicked`. The cached `windowMode` variable exists precisely to avoid this.
- **IIFE format for content script** — content scripts in `content_scripts` manifest entries cannot be ES modules.
- **`host_permissions: <all_urls>`** is required for `chrome.scripting.executeScript` from the side panel (not just `activeTab` from a direct icon click).
- **Editing the minified sidepanel bundle** — always use Python string replacements with unique anchors, verify bracket balance in `bm()` after every change, and check for accidentally doubled/dropped quote characters around string literals.

## Permissions used

| Permission | Why |
|---|---|
| `activeTab` | Access the currently focused tab |
| `storage` | Persist annotations, overlay images, video links, window mode |
| `tabs` | Read tab URL/title, track tab switches |
| `scripting` | Re-inject `content.js` into tabs opened before the extension loaded |
| `sidePanel` | Register and open the Chrome side panel |
| `host_permissions: <all_urls>` | Allow `executeScript` and `tabs.sendMessage` on any site |
| `web_accessible_resources` | Allow `sidepanel.html` and assets to be loaded in an iframe on any page (float panel) |
