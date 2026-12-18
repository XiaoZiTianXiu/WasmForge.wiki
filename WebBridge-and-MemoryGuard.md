# Web Frontend Bridge (`WasmWebBridge`) & Memory Guard / 前端通信桥与显存水位守卫

## 1. `WasmWebBridge` — Blueprint/C++ ↔ Vue/React/Next.js Bidirectional SDK

`WasmWebBridge` (`Engine/Platforms/Wasm/Plugins/Runtime/WasmWebBridge/`, enabled by default) provides zero-boilerplate JSON and binary (`Uint8Array` / `Float32Array`) messaging between Unreal Engine (`UWasmWebBridgeSubsystem`) and your host web application (`window.wasmforge` from `wasmforge-bridge.js`).

### Key Properties
- **Pre-Ready Queue**: Web frontends can call `window.wasmforge.send()` or `sendBinary()` immediately on mount; messages flush automatically once UE initializes.
- **Thread & Memory64 Safe**: Browser → UE dispatches on the **GameThread** via lock-free MPSC `TQueue`; UE → Browser proxies to the browser main thread via `emscripten_proxy_async`; all pointers pass as `double` (`UPTRINT`) for full Memory64 compatibility.
- **Editor-Safe**: Compiles cleanly on Win64/Linux/Mac Editor and PIE (`IsRunningInBrowser()` returns `false`).
- **TypeScript Definitions**: Bundled at `Engine/Platforms/Wasm/Plugins/Runtime/WasmWebBridge/WebSDK/wasmforge-bridge.d.ts`.

### Quick Frontend Example (Vue / React / TS)

```ts
const bridge = window.wasmforge!;

// Receive JSON from UE Blueprint/C++
const off = bridge.on<{ actor: string; progress: number }>('scene.state', (msg) => {
  console.log(msg.actor, msg.progress);
});

// Receive binary Float32Array telemetry
bridge.onBinary('camera.pose', (u8) => {
  const pose = new Float32Array(u8.buffer, u8.byteOffset, u8.byteLength / 4);
  console.log('XYZ:', pose[0], pose[1], pose[2]);
});

// Send JSON or floats to UE (auto-queued if engine is still booting)
bridge.send('ui.select', { id: 'Building_03', focus: true });
bridge.sendFloats('camera.orbit', [45.0, -20.0, 1200.0]);

bridge.whenReady().then((meta) => console.log('Ready:', meta));
```

### Blueprint / C++ API (`UWasmWebBridgeSubsystem`)

| API | Description |
|---|---|
| `OnMessageReceived` / `OnMessageReceivedNative` | GameThread event triggered by `window.wasmforge.send()` |
| `OnBinaryReceived` / `OnBinaryReceivedNative` | GameThread event triggered by `window.wasmforge.sendBinary()` / `sendFloats()` |
| `SendMessageToWeb(Channel, PayloadJson)` | Sends UTF-8 JSON/text to `window.wasmforge.on(Channel, fn)` |
| `SendBinaryToWeb` / `SendBinaryViewToWeb` | Sends binary bytes (`Uint8Array`) to `window.wasmforge.onBinary(Channel, fn)` |
| `NotifyWebReady(MetadataJson)` | Resolves `window.wasmforge.whenReady()` |
| `IsRunningInBrowser()` | `true` in Wasm browser, `false` in native Editor/desktop |
| `SetCanvasTransparent(bTransparent)` | Toggles transparent page/canvas CSS background for overlay UIs |

---

## 2. `<wasmforge-viewport>` Web Component, React 18 & Vue 3 SDK (`@wasmforge/sdk`)

Mounting Unreal Engine inside an isolated same-origin `<iframe>` lets React/Vue/Next.js SPAs reclaim **100% of Wasm linear memory, pthread Web Workers, and WebGPU GPU resources** when unmounting a route.

Package location: `Engine/Platforms/Wasm/Plugins/Runtime/WasmWebBridge/WebSDK/`:
- **`<wasmforge-viewport>` (`wasmforge-viewport.js`)**: Zero-dependency Custom Element with customizable `<slot name="loading">` shell, automatic `postMessage` JSON/binary relay (`wasmforge-bridge.js`), 1 Hz `memoryGuard` & `opfs` telemetry events, and `unmount()` safe cleanup.
- **React 18+ (`@wasmforge/sdk/react`)**: `<WasmForgeViewport />` + `useWasmForge()` hook.
- **Vue 3 (`@wasmforge/sdk/vue`)**: `useWasmForge()` reactive composable with automatic `onUnmounted` cleanup.

```html
<script type="module" src="./WebSDK/wasmforge-viewport.js"></script>
<wasmforge-viewport id="vp" src="/ue-build/index.html" compat="auto" transparent>
  <div slot="loading">Loading 3D Scene...</div>
</wasmforge-viewport>
```

### Editor Companion Preview Live Camera Sync (`?wf-sync=1`)
- Built directly into `WasmPlatformEditor`, `wasmforge-cli serve` / `serve.py`, `wasmforge-bridge.js`, and `UWasmWebBridgeSubsystem`.
- Launch from **Tools → WasmForge → WasmForge WebGPU Preview** or `Wasm.Preview`: moves a transient `ACameraActor` view target in the packaged browser build in lockstep (20 Hz) with the active Unreal Editor viewport camera (`bAutoApplyEditorCameraSync=true`; call `ReleaseEditorCameraSync()` or `Wasm.CameraSync 0` to restore the player pawn camera).

---

## 3. Native CJK IME & Mobile Virtual Keyboard (`FWasmTextInputMethodSystem` + `wasm-ime.js`)

WasmForge implements Unreal Engine's `ITextInputMethodSystem` natively for WebAssembly (`WasmTextInputMethodSystem.h/.cpp` in `ApplicationCore`) paired with `wasm-ime.js`:
- Automatically activates a hidden caret-anchored `<input>` when Slate `SEditableText` / UMG `EditableTextBox` focuses, placing the OS Chinese/Japanese/Korean IME candidate popup directly next to the in-engine text box.
- Bridges `compositionstart`, `compositionupdate` (live pre-edit underline), `compositionend`, and mobile soft-keyboard input via lock-free MPSC queue to the GameThread, while suppressing browser `keyCode == 229` (`"Process"`) duplicate keydowns.

---

## 4. `WebGPUMemoryGuard` — 3-Tier VRAM & Wasm Heap Watermark Protection

Long-session WebGPU apps (large worlds, digital twins) can exceed browser memory limits if texture pools stay static. `WebGPUMemoryGuard` monitors live `FWebGPUTexture` + `FWebGPUBuffer` GPU bytes and Wasm linear heap (`emscripten_get_heap_size()`) at 1 Hz:

| State | Watermark | Action |
|---|---|---|
| **`Normal`** | `< 60%` for `5 s` | Restores original baseline `r.Streaming.PoolSize` and `r.ScreenPercentage` |
| **`Pressure`** | `>= 75%` VRAM or Heap | Scales `r.Streaming.PoolSize` to `75%` (floor `128 MB`) and `r.ScreenPercentage` to `85%` (floor `70%`) |
| **`Critical`** | `>= 85%` VRAM or Heap | Scales `r.Streaming.PoolSize` to `50%` (floor `96 MB`), `r.ScreenPercentage` to `72%` (floor `60%`), evicts stale WebGPU bind-group cache entries (`>= 15` frames old), and triggers `FCoreDelegates::GetMemoryTrimDelegate()` |

### Configuration & Live Telemetry
- **Editor toggle**: **Project Settings → Platforms → Wasm → WasmForge → Enable WebGPU VRAM & Heap Watermark Guard** (`bEnableMemoryGuard=True`; disable via `?memguard=0` or `-NoWebGPUMemoryGuard`).
- **CVars**: `r.WebGPU.MemoryGuard`, `r.WebGPU.MemoryGuard.VramBudgetMB` (`0` = auto), `r.WebGPU.MemoryGuard.HeapWarnRatio`, `r.WebGPU.MemoryGuard.HeapCriticalRatio`, `r.WebGPU.MemoryGuard.RecoveryRatio`, `r.WebGPU.MemoryGuard.RecoverySeconds`.
- **Inspect live**: Run console command `webgpu.MemoryGuardStatus` or read `window.ueMemoryGuard` in JavaScript.
