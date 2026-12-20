# Multiplayer Networking & Browser Native Media / 多人联机与浏览器视频材质

## 1. Multiplayer Transport (`SocketSubsystemWasm` + `WasmNetGateway`)

Browsers cannot open raw UDP sockets. WasmForge upgrades `SocketSubsystemWasm` to prefer **HTTP/3 WebTransport unreliable datagrams** (eliminating TCP head-of-line blocking for UE replication) with **automatic WebSocket (`WS`/`WSS`) fallback**.

### Standalone Rust `WasmNetGateway` (MIT OR Apache-2.0)
Located in `Engine/Platforms/Wasm/Programs/WasmNetGateway/` (zero third-party fork dependencies, independently dual-licensed **MIT OR Apache-2.0**):
- Bridges browser WebTransport (HTTP/3 QUIC datagrams) and WebSocket clients to any standard Unreal Dedicated Server over UDP.
- Supports TLS (`--cert` / `--key`), CIDR allowlists (`--allow-cidr`), session auth tokens (`--token`), and self-signed cert pinning (`-WebTransportCertHash=<base64-sha256>`).

```bash
# Build & test WasmNetGateway
cargo test --manifest-path Engine/Platforms/Wasm/Programs/WasmNetGateway/Cargo.toml
cargo build --release --manifest-path Engine/Platforms/Wasm/Programs/WasmNetGateway/Cargo.toml
```

See `Engine/Platforms/Wasm/Docs/MultiplayerGateway.md` for deployment examples and UE client arguments (`-WebRelayUrl`, `-WebTransportUrl`, `-WebRelayToken`).

---

## 2. Browser Native `<video>` Media (`WasmBrowserMedia`)

`WasmBrowserMedia` is a clean-room UE 5.9 Media Framework player plugin (`PlayerName = WasmBrowserMedia`, enabled by default in WasmForge) that decodes **MP4, WebM, OGV, MOV, HLS (`.m3u8`), and DASH (`.mpd`)** via the browser's hardware `<video>` pipeline into standard `UMediaPlayer` & `UMediaTexture` assets.

### Key Capabilities
- **Memory64-Safe Addressing**: All `EM_JS` pointer reads/writes use `Number(ptr)` arithmetic (safe on `> 2 GiB / > 4 GiB` Wasm64 heaps).
- **Local WasmFS + Remote HTTP(S)**: Works with both `StreamMediaSource` (HTTP/HTTPS) and `FileMediaSource` (loose web files or files inside Emscripten's virtual `FS`, bridged automatically to managed `Blob` URLs with cleanup on close).
- **Autoplay & Tab Visibility**: Automatically starts muted for browser autoplay compliance, retries muted on `NotAllowedError`, unmutes on the first user gesture when `Volume > 0`, and pauses/resumes with tab visibility.
- **H.264 / H.265 (HEVC) Notes**:
  - **H.264 (`avc1`)**: Universally supported across browsers; recommended baseline.
  - **H.265 (`hvc1` / `hev1`)**: Requires browser + OS GPU hardware HEVC decoding. For MP4/fMP4 containers, encode with the **`hvc1`** sample entry tag (`ffmpeg ... -tag:v hvc1`). On playback errors, `WasmBrowserMedia` logs `[WasmBrowserMedia]` console diagnostics with `video.error` and `canPlayType` probes for `avc1`, `hvc1`, and `hev1`.
  - **CORS & COOP/COEP**: Remote media hosts must return `Access-Control-Allow-Origin` and `Cross-Origin-Resource-Policy: cross-origin` (and `Accept-Ranges: bytes` for seeking).

See `Engine/Platforms/Wasm/Docs/BrowserMedia.md` for full usage details.

---

## 3. Clean-Room Browser Ecosystem Plugins & Platform Features / 浏览器全生态插件与平台特性

All plugins below live under `Engine/Platforms/Wasm/Plugins/` (or `Source/Runtime/`) and are **opt-in (`EnabledByDefault: false`)** so standard projects pay zero binary overhead unless enabled:

| Plugin / Feature | Path | Highlights |
|---|---|---|
| **`WebXR` + `OpenXR_Wasm`** | `Plugins/Runtime/{WebXR,OpenXR}` | Dual-view split-viewport stereo HMD (`FWebXRHMD` + `WebGPUViewport::CustomPresent`), `XRWebGLLayer` + `XRGPUBinding` submission, motion controllers & hand tracking; `OpenXR_Wasm` cleanly denies native OpenXR on Wasm builds |
| **`NNERuntimeWasm`** | `Plugins/NNE/NNERuntimeWasm` | Host Win64/Mac/Linux Cooker support (`RuntimeAndProgram`) + browser ORT-Web WASM/WebGPU execution sharing `UE::WebGPU::GetNativeDeviceHandle()` for zero-copy `IModelInstanceRDG` |
| **`AudioCaptureWasm`** | `Source/Runtime/AudioCaptureWasm` | `getUserMedia` + Blob-URL `AudioWorkletProcessor` SPSC lock-free ring sharing `Module["ueAudioContext"]` (zero `-sAUDIO_WORKLET=1` requirement) |
| **`VoiceChatWasm`** | `Plugins/Online/VoiceChatWasm` | Full UE 5.9 `IVoiceChat` / `IVoiceChatUser` WebRTC mesh/SFU + HRTF 3D spatialization |
| **`WasmWebRTCNet`** | `Plugins/Online/WasmWebRTCNet` | Unreliable unordered `RTCDataChannel` (`{ ordered: false, maxRetransmits: 0 }`) + Browser P2P Listen Server (`UWasmWebRTCNetDriver` / `UWasmWebRTCNetConnection`) |
| **`OnlineSubsystemWasm`** | `Plugins/Online/OnlineSubsystemWasm` | OAuth2 PKCE (`FOnlineIdentityWasm`), REST + WebSocket signaling lobbies (`FOnlineSessionWasm`), OPFS write-through cloud saves (`FOnlineUserCloudWasm`), `TitleFile` & `ExternalUI` |
| **`WasmMovieCapture`** | `Plugins/MovieScene/WasmMovieCapture` | Offline fixed-timestep WebCodecs `VideoEncoder` + zero-readback WebGPU `SetPostPresentCallback` capture to streaming fMP4 / WebM (`showSaveFilePicker` or Blob download) |
| **3D/2D `WebBrowserWidget_Wasm`** | `Source/Runtime/WebBrowser` & `Plugins/Runtime/WebBrowserWidget` | `UWebBrowser` Auto / 2D DOM `<iframe>` / 3D same-origin `VideoFrame` → `UWasmWebBrowserTexture2D` GPU capture (`copyExternalImageToTexture`) + configurable reverse-proxy prefix |
| **FSA, Multi-Window, Dual-Arch & Diagnostics** | `ApplicationCore`, `WasmToolChain.cs`, `WasmNetGateway`, `wasmforge-cli` | File System Access API (`OpenFileDialogAsync`/`SaveFileDialogAsync`), same-origin `popup.html` + `OffscreenCanvas` multi-window WebGPU swapchains, OPFS `SharedWorker` multi-tab leases (`wasm-opfs-broker.js`), opt-in `-WasmDualArch` (`wasm64` + lowered `wasm32` auto-routing for Safari/iOS), opt-in `-WasmLLM` (with WebGPU VRAM tracking), `WasmNetGateway /v1/trace` Unreal Insights relay, and `wasmforge-cli symbolicate` |
