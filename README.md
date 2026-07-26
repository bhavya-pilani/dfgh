# Vync Desktop Architecture Study Guide for SDE Interviews

This document explains the architecture of the Vync desktop app in a way that is useful for SDE interviews. Use it to answer questions like:

- How does the app start?
- Why Electron?
- How do renderer windows communicate?
- How is screen/audio capture implemented?
- What are the important reliability, security, and scaling tradeoffs?
- What would you improve in production?

## 1. One-Line System Summary

Vync is an Electron desktop screen-recording app built with Vite, React, TypeScript, Tailwind CSS, Clerk authentication, a backend HTTP API, and Socket.IO streaming. The Electron main process owns native windows and OS-level capture APIs, while React renderer processes provide the control UI, studio tray, and webcam overlay.

## 2. High-Level Architecture

```mermaid
flowchart TD
  User["User"] --> MainWidget["Main widget renderer"]
  User --> StudioTray["Studio tray renderer"]
  User --> WebcamOverlay["Webcam overlay renderer"]

  MainWidget --> Clerk["Clerk auth"]
  MainWidget --> BackendAPI["Backend HTTP API"]
  MainWidget --> IPCPreload["Preload IPC bridge"]
  StudioTray --> IPCPreload
  WebcamOverlay --> MediaDevices["navigator.mediaDevices"]

  IPCPreload --> ElectronMain["Electron main process"]
  ElectronMain --> DesktopCapturer["desktopCapturer"]
  ElectronMain --> BrowserWindows["BrowserWindow management"]

  StudioTray --> MediaRecorder["MediaRecorder"]
  MediaRecorder --> SocketServer["Socket.IO server"]
  SocketServer --> VideoProcessing["Backend video processing"]
```

Main architectural idea:

- Electron main process = trusted native shell and process coordinator.
- Preload script = controlled bridge from renderer to Electron IPC.
- React renderers = UI surfaces.
- Backend API = user profile and persisted studio settings.
- Socket.IO = real-time transfer of recorded video chunks.
- Browser media APIs = camera, microphone, screen stream, and recording.

## 3. Runtime Processes and Windows

The app creates three Electron `BrowserWindow` instances in `electron/main.ts`.

### Main Widget Window

Purpose:

- Main app control surface.
- Handles auth-aware UI.
- Lets user choose screen, microphone, and resolution.

Important settings:

- Size: `500 x 400`
- Frameless: `frame: false`
- Transparent: `transparent: true`
- Always on top: enabled
- Focusable: `true`
- Loads `index.html`

Main React entry:

- `index.html`
- `src/main.tsx`
- `src/App.tsx`
- `src/layouts/ControlLayer.tsx`
- `src/components/Global/Widget/index.tsx`

### Studio Tray Window

Purpose:

- Floating recording control tray.
- Receives selected media sources from the main widget.
- Starts/stops recording.
- Shows recording timer and optional preview.

Important settings:

- Width: `400`
- Min height: `70`
- Frameless, transparent, always on top
- Focusable: `false`
- Loads `studio.html`

Main React entry:

- `studio.html`
- `src/studio_main.tsx`
- `src/studio_app.tsx`
- `src/components/Global/StudioTray/index.tsx`

### Floating Webcam Window

Purpose:

- Circular webcam overlay.
- Uses `navigator.mediaDevices.getUserMedia`.

Important settings:

- Size: `200 x 200`
- Frameless, transparent, always on top
- Focusable: `false`
- Loads `webcam.html`

Main React entry:

- `webcam.html`
- `src/web_cam_main.tsx`
- `src/web_cam_app.tsx`
- `src/components/Global/WebCam/index.tsx`

Note: the repo also has `src/webcam_main.tsx` and `src/webcam_app.tsx`, but `webcam.html` currently points to `src/web_cam_main.tsx`.

## 4. App Startup Flow

1. Electron starts from `dist-electron/main.js`, configured by `package.json` with:

   ```json
   "main": "dist-electron/main.js"
   ```

2. `electron/main.ts` runs.

3. Hardware acceleration is disabled:

   ```ts
   app.disableHardwareAcceleration();
   ```

4. App root and build paths are resolved:

   - `APP_ROOT`
   - `MAIN_DIST`
   - `RENDERER_DIST`
   - `VITE_PUBLIC`

5. When Electron is ready:

   ```ts
   app.whenReady().then(async () => {
     await createWindow();
     autoUpdater.checkForUpdatesAndNotify();
   });
   ```

6. `createWindow()` creates all three windows.

7. In dev, windows load `VITE_DEV_SERVER_URL`.

8. In packaged builds, the main process starts a tiny local HTTP server and serves the built Vite renderer from `dist`.

## 5. Packaged Renderer Serving

In dev:

- Electron loads the Vite dev server.
- Hot reload and React Fast Refresh work through Vite.

In production:

- `startRendererServer()` starts a Node HTTP server at `VITE_APP_URL`, defaulting to `http://localhost:5173`.
- `serveRendererFile()` serves files from `dist`.
- `getRendererFilePath()` prevents path traversal by resolving the requested path and ensuring it stays under `RENDERER_DIST`.
- If a non-file route is requested, the server falls back to `index.html`.

Interview talking point:

This design avoids direct `file://` URL issues and makes multiple HTML entry points easier to load consistently. The tradeoff is that the packaged app depends on a local port, so production hardening should handle port conflicts, custom ports, and server startup errors.

## 6. Build and Bundling

Build script:

```bash
npm run build
```

Actual script:

```bash
tsc && vite build && electron-builder
```

Vite config:

- React plugin for JSX/React support.
- Tailwind CSS v4 Vite plugin.
- `vite-tsconfig-paths`.
- `vite-plugin-electron/simple` for main/preload bundling.
- Multi-page renderer build:

```ts
rollupOptions: {
  input: {
    main: resolve(__dirname, "index.html"),
    studio_main: resolve(__dirname, "studio.html"),
    webcam_main: resolve(__dirname, "webcam.html"),
  },
}
```

Packaging:

- `electron-builder`
- Windows target: NSIS installer
- macOS target in `electron-builder.json5`: DMG
- Linux target in `electron-builder.json5`: AppImage
- GitHub release publishing is configured in `package.json`.

Important config files:

- `package.json`
- `vite.config.ts`
- `electron-builder.json5`
- `tsconfig.json`
- `tsconfig.node.json`

## 7. Authentication Architecture

Auth provider:

- Clerk

Where it is initialized:

- `src/main.tsx`
- `src/studio_main.tsx`
- `src/web_cam_main.tsx`

Required env var:

```txt
VITE_CLERK_PUBLISHABLE_KEY
```

Main widget behavior:

- `Widget` uses `useUser()` from Clerk.
- Once `user.id` exists, the app fetches:
  - User profile from backend.
  - Local media sources from Electron and browser APIs.

Relevant files:

- `src/components/Global/Widget/index.tsx`
- `src/lib/utils.ts`

Interview talking point:

The desktop app delegates identity to Clerk and uses the Clerk user id to fetch app-specific profile/studio data from the backend. Clerk handles authentication state, while the app backend owns domain data like subscription plan and saved recording settings.

## 8. Backend API Integration

HTTP client:

```ts
const httpsClient = axios.create({
  baseURL: import.meta.env.VITE_HOST_URL,
});
```

Required env var:

```txt
VITE_HOST_URL
```

Current API calls:

### Fetch User Profile

```ts
GET /auth/:clerkId
```

Used by:

- `fetchUserProfile(clerkId)`
- `Widget`

Expected profile shape:

- `id`
- `email`
- `firstName`
- `lastName`
- `clerkId`
- `subscription.plan`
- `studio.screen`
- `studio.camera`
- `studio.mic`
- `studio.plan`
- `studio.preset`

### Update Studio Settings

```ts
POST /studio/:id
```

Payload:

```json
{
  "screen": "screen-id",
  "audio": "audio-device-id",
  "preset": "HD"
}
```

Used by:

- `updateStudioSettings`
- `useStudioSettings`

Interview talking point:

Settings are persisted to the backend for future sessions, but also pushed locally to the studio tray immediately through IPC so recording can use the latest selected sources without waiting for a full app refresh.

## 9. IPC Architecture

The app uses Electron IPC for communication between isolated renderer windows and the main process.

### Preload Bridge

File:

- `electron/preload.ts`

Exposes:

```ts
window.ipcRenderer.on(...)
window.ipcRenderer.off(...)
window.ipcRenderer.send(...)
window.ipcRenderer.invoke(...)
```

Security setting:

```ts
nodeIntegration: false
contextIsolation: true
```

This is the correct Electron direction: renderers do not get direct Node.js access, and main-process functionality is exposed through preload.

### IPC Channels

#### `closeApp`

Renderer sends:

```ts
window.ipcRenderer.send("closeApp")
```

Main handles:

```ts
ipcMain.on("closeApp", ...)
```

Effect:

- Quits app on non-macOS platforms.

#### `getSources`

Renderer invokes:

```ts
window.ipcRenderer.invoke("getSources")
```

Main handles:

```ts
ipcMain.handle("getSources", async () => {
  return desktopCapturer.getSources(...)
})
```

Effect:

- Returns available windows and screens.

#### `media-sources`

Main widget sends selected recording settings:

```ts
window.ipcRenderer.send("media-sources", {
  screen,
  id,
  audio,
  preset,
  plan,
})
```

Main process forwards:

```ts
studio?.webContents.send("profile-received", payload)
```

Studio tray receives:

```ts
window.ipcRenderer.on("profile-received", ...)
```

Effect:

- Main widget controls the studio tray.

#### `resize-studio`

Renderer sends:

```ts
window.ipcRenderer.send("resize-studio", { shrink })
```

Main resizes studio window:

- Shrink: `400 x 100`
- Expand: `400 x 250`

#### `hide-plugin`

Renderer sends:

```ts
window.ipcRenderer.send("hide-plugin", { state })
```

Main forwards:

```ts
win?.webContents.send("hide-plugin", payload)
```

Effect:

- Hides/shows main widget visually during recording.

Interview talking point:

IPC forms an internal event bus. The main process acts as the broker because renderer windows should not talk to each other directly.

## 10. Media Source Discovery

File:

- `src/lib/utils.ts`

Function:

```ts
getMediaSources()
```

What it does:

1. Calls Electron main process:

   ```ts
   window.ipcRenderer.invoke("getSources")
   ```

2. Main process calls:

   ```ts
   desktopCapturer.getSources({
     thumbnailSize: { height: 100, width: 150 },
     fetchWindowIcons: true,
     types: ["window", "screen"],
   })
   ```

3. Renderer enumerates audio inputs:

   ```ts
   navigator.mediaDevices.enumerateDevices()
   ```

4. Audio devices are filtered to:

   ```ts
   device.kind === "audioinput"
   ```

React hook:

- `src/hooks/useMediaSources.ts`

State shape:

- `displays`
- `audioInput`
- `error`
- `isPending`

Interview talking point:

Screen/window source discovery requires Electron's `desktopCapturer`, while microphone discovery can use the browser's `navigator.mediaDevices` API from the renderer.

## 11. Studio Settings Flow

Files:

- `src/components/Global/MediaConfiguration/index.tsx`
- `src/hooks/useStudioSettings.ts`
- `src/schemas/studio-setting-schema.ts`

Form fields:

- Screen
- Audio input
- Resolution preset

Validation schema:

```ts
z.object({
  screen: z.string(),
  audio: z.string(),
  preset: z.enum(["HD", "SD"]),
})
```

Flow:

1. `MediaConfiguration` chooses default active screen/audio from:
   - Saved backend studio settings.
   - First available local device fallback.

2. `useStudioSettings` registers form controls with React Hook Form and Zod.

3. On field changes, `watch()` triggers:
   - Backend mutation through React Query.
   - IPC event to send settings to studio tray.

4. The studio tray receives the payload and calls `selectSources()`.

Important subscription logic:

- Free users cannot choose HD in the UI because the HD option is disabled when:

  ```ts
  user?.subscription?.plan === "FREE"
  ```

## 12. Recording Flow

Files:

- `src/components/Global/StudioTray/index.tsx`
- `src/lib/recorder.ts`

Recording has two phases:

1. Select and prepare sources.
2. Start/stop MediaRecorder.

### Source Selection

When the studio tray gets source settings:

```ts
selectSources(onSources, videoElement)
```

`selectSources()`:

- Builds Electron desktop capture constraints.
- Requests screen stream through `navigator.mediaDevices.getUserMedia`.
- Requests microphone stream with selected `deviceId`.
- Assigns screen stream to a preview video element.
- Combines video and audio tracks into one `MediaStream`.
- Creates a `MediaRecorder`.

Screen constraints:

- `chromeMediaSource: "desktop"`
- `chromeMediaSourceId: onSources.screen`
- HD preset:
  - `1920 x 1080`
- SD preset:
  - `1280 x 720`
- Frame rate:
  - `30`

Recorder config:

```ts
new MediaRecorder(combineStream, {
  mimeType: "video/webm; codecs=vp9",
})
```

### Start Recording

Triggered by studio tray record button.

```ts
StartRecording({
  audio,
  id,
  screen,
})
```

What happens:

- Main widget is hidden via `hidePluginWindow(true)`.
- A unique `.webm` filename is generated using `uuid`.
- `mediaRecorder.start(1000)` starts chunking every 1 second.

Filename pattern:

```txt
{uuid}-{userIdPrefix}.webm
```

### Chunk Upload

On each `dataavailable` event:

```ts
socket.emit("video-chunks", {
  chunks: e.data,
  filename,
})
```

### Stop Recording

Triggered by:

- User pressing stop.
- Free-plan timer reaching 5 minutes.

What happens:

- Main widget is shown again via `hidePluginWindow(false)`.
- `mediaRecorder.stop()` is called.
- On recorder stop:

```ts
socket.emit("process-video", {
  filename,
  userId,
})
```

Interview talking point:

The app streams chunks incrementally rather than waiting for a full recording blob. That reduces peak memory usage and enables backend processing to begin soon after recording stops.

## 13. Socket.IO Architecture

File:

- `src/lib/recorder.ts`

Socket connection:

```ts
const socket = io(import.meta.env.VITE_SOCKET_URL as string);
```

Required env var:

```txt
VITE_SOCKET_URL
```

Events emitted:

### `video-chunks`

Payload:

- `chunks`: one-second `Blob`
- `filename`: generated recording filename

Purpose:

- Stream recording data to backend.

### `process-video`

Payload:

- `filename`
- `userId`

Purpose:

- Tell backend all chunks are uploaded and video processing can start.

Production considerations:

- Add reconnect handling.
- Add upload acknowledgement/retry.
- Add sequence numbers for chunks.
- Add final checksum or manifest.
- Handle partial uploads.
- Handle socket auth.

## 14. UI Architecture

UI stack:

- React 18
- Tailwind CSS v4
- shadcn-style UI components
- Radix/Base UI primitives
- Lucide icons
- Sonner toasts
- React Query
- React Hook Form
- Zod

Important folders:

- `src/components/ui`: reusable UI primitives.
- `src/components/Global`: app-level feature components.
- `src/hooks`: shared React hooks.
- `src/lib`: utility and recording logic.
- `src/layouts`: layout wrappers.
- `src/schemas`: validation schemas.

Global styling:

- `src/index.css`

Important CSS utilities:

```css
.draggable {
  -webkit-app-region: drag;
}

.non-draggable {
  -webkit-app-region: no-drag;
}
```

These are important for frameless Electron windows. Draggable regions let the user move the transparent floating windows, while interactive controls must be marked non-draggable so clicks work.

## 15. State Management

The app uses local React state and small hooks instead of a global store.

State types:

- Clerk auth state from Clerk.
- Query/mutation state from React Query.
- Media source state from `useReducer`.
- Form state from React Hook Form.
- Recording/timer state from local `useState` and refs.
- Cross-window state through IPC.

Why this is reasonable:

- The app has a small number of windows and workflows.
- Recording state is localized to the studio tray.
- Auth and profile fetching are localized to the main widget.
- IPC is used only for cross-window/native boundaries.

When to introduce a larger state layer:

- More windows need shared state.
- Recording sessions need replayable lifecycle state.
- Offline mode is added.
- Settings become complex enough to require caching and optimistic updates.

## 16. Data Flow: First Launch to Recording

```mermaid
sequenceDiagram
  participant User
  participant Widget as Main Widget
  participant Clerk
  participant API as Backend API
  participant Main as Electron Main
  participant Tray as Studio Tray
  participant Socket as Socket.IO Backend

  User->>Widget: Opens app
  Widget->>Clerk: Reads auth state
  Widget->>API: GET /auth/:clerkId
  Widget->>Main: invoke getSources
  Main->>Main: desktopCapturer.getSources
  Main-->>Widget: screens/windows
  Widget->>Widget: enumerate audio devices
  Widget->>Widget: Render settings form
  Widget->>API: POST /studio/:id on changes
  Widget->>Main: send media-sources
  Main->>Tray: send profile-received
  Tray->>Tray: selectSources + prepare MediaRecorder
  User->>Tray: Start recording
  Tray->>Main: hide-plugin true
  Tray->>Socket: emit video-chunks every second
  User->>Tray: Stop recording
  Tray->>Socket: emit process-video
  Tray->>Main: hide-plugin false
```

## 17. Error Handling Today

Current approach:

- Most async failures are logged to console.
- Profile load failure shows a basic connection error UI.
- Studio settings mutation shows success/error toast based on backend response.
- Recorder source errors log full error details.

Examples:

- `Widget` catches profile/source loading errors.
- `useMediaSources` stores an `error`.
- `recorder.ts` catches `getUserMedia` errors.

Production improvements:

- User-facing permission errors for microphone/screen capture.
- Retry state for backend calls.
- Socket disconnected state.
- Recording failed state.
- A recovery path when `MediaRecorder` is not initialized.
- Structured logs in main and renderer processes.

## 18. Security Model

Good security decisions already present:

- `nodeIntegration: false`
- `contextIsolation: true`
- Preload bridge used instead of direct Node access in renderer.
- Packaged server has path traversal protection.
- Renderer file serving only allows `GET` and `HEAD`.

Security risks and improvements:

### IPC Allow-List

Current preload exposes generic `on`, `off`, `send`, and `invoke` for any channel.

Better:

- Expose narrow APIs:

```ts
window.vync.getSources()
window.vync.closeApp()
window.vync.sendMediaSources(payload)
window.vync.onProfileReceived(callback)
```

Why:

- Reduces attack surface.
- Makes payload validation easier.
- Prevents accidental use of unknown IPC channels.

### IPC Payload Validation

Current IPC payloads are mostly unvalidated.

Better:

- Validate IPC payloads in main process using Zod or hand-written validators.
- Reject unknown shape or invalid types.

### DevTools in Production

Current windows set:

```ts
devTools: true
```

Better:

- Enable only in dev.

### Socket Auth

Current socket connection is initialized from URL only.

Better:

- Authenticate socket with a token.
- Authorize chunk uploads per user/session.
- Validate filename/session ownership server-side.

### Sensitive Media

Because the app captures screen/audio/camera, it should have:

- Clear permission handling.
- Clear active recording indicator.
- Robust stop controls.
- Explicit user consent for each source.
- Safe behavior if backend/socket is unavailable.

## 19. Reliability and Scalability

### Current Strengths

- Uses one-second chunks instead of storing entire video in memory.
- Separates control UI from recording tray.
- Keeps recording logic isolated in `src/lib/recorder.ts`.
- Uses React Query for backend mutations.
- Uses Electron main process for native APIs.

### Reliability Concerns

1. Recorder globals:

   `mediaRecorder`, `videoTransferFileName`, and `userId` are module-level mutable variables.

   Impact:

   - Makes concurrent recordings hard.
   - Makes lifecycle bugs easier.
   - Harder to test.

   Improvement:

   - Create a `RecordingSession` object with explicit lifecycle.

2. Chunk delivery has no acknowledgement:

   Impact:

   - Lost socket chunks may corrupt the final video.

   Improvement:

   - Add chunk sequence numbers, ack/retry, and a final manifest.

3. No recorder state machine:

   Impact:

   - User can hit start before recorder is initialized.
   - Edge cases around stop/error are hard to reason about.

   Improvement:

   - Model states like `idle`, `selectingSources`, `ready`, `recording`, `stopping`, `failed`.

4. Free-plan limit depends on timer string:

   Current code stops when `recordingTime.minute === "05"`.

   Improvement:

   - Compare elapsed milliseconds against `5 * 60 * 1000`.

5. Initial IPC payload may omit some fields:

   The initial `media-sources` send in `useStudioSettings` sends `screen`, `id`, `audio`, and `preset`, but not always `plan`.

   Impact:

   - Free-plan auto-stop may not apply until a watched form change sends the plan.

6. Listener cleanup mismatch:

   Preload exposes `off`, but components check for `removeListener`.

   Impact:

   - IPC listeners may not clean up correctly.

   Improvement:

   - Use `window.ipcRenderer.off(...)` consistently or expose a typed unsubscribe helper.

7. Form hook signature issue:

   `useZodForm(schema, mutation, defaultValues)` expects the second argument to be a mutation function, but `useStudioSettings` passes default values as the second argument.

   Impact:

   - Type confusion and default-value bugs.

   Improvement:

   - Fix the hook signature or call site.

## 20. Performance Considerations

Main performance-sensitive areas:

- Screen capture resolution.
- VP9 encoding.
- Chunk frequency.
- Socket upload bandwidth.
- React rendering during active recording.

Current choices:

- 30 FPS capture.
- HD = 1080p.
- SD = 720p.
- VP9 WebM.
- 1-second chunks.

Interview tradeoffs:

- Smaller chunks reduce memory and latency but increase socket event overhead.
- Larger chunks reduce event overhead but increase memory and retry cost.
- VP9 can improve compression but may have higher CPU usage.
- Disabling hardware acceleration may improve compatibility in some environments but can hurt rendering/capture performance.
- Always-on-top transparent windows are useful for a recorder overlay but can interact oddly with full-screen apps.

## 21. Platform Considerations

Electron lifecycle:

- On non-macOS, `window-all-closed` quits the app.
- On macOS, app remains active until explicit quit.
- On macOS `activate`, windows are recreated if none exist.

Packaging:

- Windows NSIS installer.
- macOS DMG.
- Linux AppImage.

OS-specific concerns:

- Screen recording permissions on macOS.
- Camera/microphone permissions on macOS and Windows.
- Full-screen overlay behavior.
- Multiple monitor behavior.
- Audio device labels may be empty until permissions are granted.

## 22. Auto-Update Flow

Dependency:

- `electron-updater`

Main process events:

- `update-available`
- `update-downloaded`

Behavior:

- Shows dialog when an update is available.
- Shows dialog when update is downloaded.
- Lets user restart now or later.

Publishing:

- GitHub releases configured in `package.json`.

Interview talking point:

Auto-update belongs in the main process because it is native application lifecycle behavior, not renderer UI state.

## 23. Environment Variables

Required or important env vars:

```txt
VITE_CLERK_PUBLISHABLE_KEY
VITE_HOST_URL
VITE_SOCKET_URL
VITE_DEV_SERVER_URL
VITE_APP_URL
```

Usage:

- `VITE_CLERK_PUBLISHABLE_KEY`: Clerk auth.
- `VITE_HOST_URL`: REST API base URL.
- `VITE_SOCKET_URL`: Socket.IO backend URL.
- `VITE_DEV_SERVER_URL`: Vite dev server URL injected by Electron/Vite.
- `VITE_APP_URL`: packaged local renderer server URL, defaulting to `http://localhost:5173`.

## 24. Important Files to Know

### Electron

- `electron/main.ts`: window creation, IPC, renderer serving, auto-update.
- `electron/preload.ts`: renderer-safe IPC bridge.
- `electron/electron-env.d.ts`: Electron environment typing.

### Renderer Entry Points

- `index.html`: main widget HTML entry.
- `studio.html`: studio tray HTML entry.
- `webcam.html`: webcam overlay HTML entry.
- `src/main.tsx`: main widget React bootstrap.
- `src/studio_main.tsx`: studio tray React bootstrap.
- `src/web_cam_main.tsx`: webcam overlay React bootstrap.

### Main App UI

- `src/App.tsx`: main widget app composition.
- `src/layouts/ControlLayer.tsx`: frameless shell, close control, hide behavior.
- `src/components/Global/Widget/index.tsx`: auth-aware data loading and media configuration rendering.
- `src/components/Global/MediaConfiguration/index.tsx`: screen/audio/preset settings UI.

### Recording UI

- `src/studio_app.tsx`: studio tray composition.
- `src/components/Global/StudioTray/index.tsx`: recording controls, timer, preview, source listener.
- `src/components/Global/WebCam/index.tsx`: webcam stream overlay.

### Shared Logic

- `src/lib/utils.ts`: API helpers, IPC helpers, time formatting, class merging.
- `src/lib/recorder.ts`: source selection, MediaRecorder, Socket.IO chunk upload.
- `src/hooks/useMediaSources.ts`: source discovery state.
- `src/hooks/useStudioSettings.ts`: settings form, mutation, IPC updates.
- `src/hooks/useZodForm.ts`: React Hook Form + Zod adapter.
- `src/schemas/studio-setting-schema.ts`: settings validation.

### Build and Styling

- `vite.config.ts`: Vite, Electron plugin, multi-page inputs, aliases.
- `src/index.css`: Tailwind theme and Electron drag utilities.
- `components.json`: shadcn/component configuration.
- `electron-builder.json5`: packaging targets.
- `package.json`: scripts, dependencies, app metadata.

## 25. How to Explain This in an Interview

Use this answer as a template:

> Vync is an Electron desktop recorder with three renderer windows: a main authenticated settings widget, a studio tray that performs capture and recording, and a webcam overlay. The Electron main process creates the windows, manages always-on-top transparent behavior, exposes desktop capture through IPC, and handles app lifecycle and updates. The renderer uses React, Clerk, React Query, React Hook Form, and Tailwind. The main widget fetches the user's profile and saved studio settings, discovers local screen and audio sources, persists changes to the backend, and sends the active selection through IPC. The studio tray receives those settings, prepares a combined screen and microphone MediaStream, records it with MediaRecorder, and streams one-second WebM chunks to a Socket.IO backend. When recording stops, it emits a process-video event so the backend can finalize the upload.

Then add tradeoffs:

> The architecture keeps native concerns in Electron main and UI concerns in React renderers. IPC is used as the boundary between trusted native code and isolated renderer windows. For production, I would harden the preload API with channel allow-lists, add IPC payload validation, add socket acknowledgements/retries, model recording as an explicit state machine, and improve user-facing permission/error handling.

## 26. Common Interview Questions and Strong Answers

### Why Electron?

Electron gives access to native desktop windows, always-on-top overlays, frameless transparent UI, auto-updates, and screen/window capture APIs while allowing the product UI to be built in React.

### Why multiple renderer windows?

Each visible surface has a different job:

- Main widget: settings/auth.
- Studio tray: active recording control.
- Webcam overlay: independent camera surface.

Separate windows make it easier to position overlays and control focus behavior.

### Why not let renderers talk directly?

Electron renderer windows are isolated web contexts. The main process is the correct broker for cross-window communication because it owns the windows and can validate or route events.

### Why use `contextIsolation: true`?

It prevents the loaded web app from sharing the same JavaScript context as the preload script. This reduces the risk that compromised renderer code can directly access privileged Electron or Node APIs.

### Why use Socket.IO for video chunks?

Socket.IO supports event-based real-time transfer and works well for streaming chunks as they are produced. The tradeoff is that production upload reliability requires acknowledgements, retries, sequencing, and auth.

### Why React Query?

React Query manages mutation state, pending UI, and server synchronization for studio setting updates without manually tracking every request lifecycle.

### Why React Hook Form and Zod?

React Hook Form keeps form rendering efficient, and Zod provides a clear schema for valid setting payloads.

### How would you scale recording reliability?

I would introduce a recording session id, chunk sequence numbers, backend acknowledgements, retry queues, resumable uploads, and a final manifest. The backend should only process a recording after all expected chunks are present and verified.

### How would you improve testability?

I would extract recording lifecycle into a pure state machine or session class, mock IPC and sockets behind interfaces, and add unit tests for timer limits, source selection state, and event sequencing.

### What is the biggest security improvement?

Replace the generic `ipcRenderer` exposure with a narrow, typed `window.vync` API and validate all IPC payloads in the main process.

## 27. Best Production Improvements to Mention

High impact:

- Add typed, allow-listed preload API.
- Validate IPC payloads.
- Add socket authentication.
- Add chunk ack/retry/sequence handling.
- Model recording with an explicit state machine.
- Fix IPC listener cleanup.
- Fix `useZodForm` argument mismatch.
- Compare free-plan limit using elapsed milliseconds.
- Add user-facing capture permission errors.
- Disable DevTools in production.
- Handle local packaged server port conflicts.

Medium impact:

- Add structured logging.
- Add source refresh button.
- Add device permission onboarding.
- Add recording session ids.
- Add upload progress.
- Add backend health/socket connection indicator.
- Clean up duplicate webcam entry files.
- Add tests for hooks and recorder lifecycle.

## 28. Mental Model to Remember

Think of the app as three layers:

1. Native shell layer:

   Electron main process creates windows, manages app lifecycle, exposes desktop capture, handles updates, and routes IPC.

2. Control layer:

   Main React widget authenticates the user, loads profile/settings, discovers media sources, persists settings, and sends the current configuration to the tray.

3. Capture layer:

   Studio tray and webcam overlay use browser media APIs. The studio tray creates a combined screen/mic stream, records it, and streams chunks to the backend.

That is the core architecture.

