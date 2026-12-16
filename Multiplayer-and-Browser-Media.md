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
