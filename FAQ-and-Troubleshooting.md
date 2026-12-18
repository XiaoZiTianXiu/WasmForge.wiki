# FAQ & Troubleshooting / 常见问题与排错

### Q1. Page says "Cross-Origin Isolation is required" (`SharedArrayBuffer` unavailable)
- **Cause**: Wasm pthreads require `COOP`/`COEP` headers, or the page was opened directly via `file://`.
- **Fix**: Serve via HTTP/HTTPS (for local testing double-click `Play_<Game>.bat`) and configure your web server with:
  ```
  Cross-Origin-Opener-Policy: same-origin
  Cross-Origin-Embedder-Policy: require-corp
  ```
  If your static host cannot set custom headers, enable **Project Settings → Platforms → Wasm → Data cache → Inject Isolation Headers** (`bInjectIsolationHeaders=True`).

---

### Q2. Low FPS on a Windows dual-GPU PC (Moore Threads / NVIDIA / AMD / Jingjia discrete GPU ignored)
- **Cause**: Chrome/Edge on Windows runs WebGPU on the OS compositor GPU and ignores `powerPreference: "high-performance"`.
- **Fix**: Open **Windows Settings → System → Display → Graphics**, add `chrome.exe` / `msedge.exe`, set **High performance**, and restart all browser windows. Verify with `?compat=1`.

---

### Q3. Slow first-load shader compilation on Windows (`shader_compiler: "fxc (likely)"`)
- **Cause**: Dawn D3D12 fell back from DXC to FXC (~6× slower shader compile).
- **Fix**: Update your GPU driver, or launch with `Play_<Game>_DomesticGPU.bat` (`--enable-features=Vulkan --use-angle=vulkan`). Also package a `WebGPUPrewarm-*.json` prewarm pack.

---

### Q4. WebGPU unavailable or SwiftShader software rendering on 统信 UOS / 银河麒麟 Kylin Linux
- **Cause**: Stock Linux Chromium keeps WebGPU/Vulkan off by default or blocklists domestic Vulkan ICDs.
- **Fix**:
  1. Check Vulkan ICD health: `bash Engine/Platforms/Wasm/Build/Tools/DomesticGPU/launch_chromium_uos_kylin.sh --check-only`
  2. Launch using the archived `play-<game>-uos-kylin.sh` (passes `--enable-unsafe-webgpu --enable-features=Vulkan --use-angle=vulkan --ignore-gpu-blocklist`; add `--prime` on dual-GPU machines).

---

### Q5. Transient black mosaic / silhouette blocks on first camera rotation
- **Cause**: Async PSO compilation skipped live draws, or SSR temporal history produced NaNs.
- **Fix**: Ensure **Project Settings → Platforms → Wasm → WasmForge → Zero-Black-Frame Pipelines** (`bZeroBlackFrame=True`) is enabled (on by default in WasmForge). Pair with `prewarm_pack.py` so PSOs compile behind the loading cover.

---

### Q6. Link OOM on 16–32 GB Windows dev PCs
- **Fix**: Enable **Project Settings → Platforms → Wasm → WasmForge → Strip Debug Info At Link** (`-WasmStripLinkDebugInfo`) and optionally set `BINARYEN_CORES=4` before linking.

---

### Q7. Using Native Wasm Exceptions (`-WasmExceptions`)
- **Fix**: Build the matching Wasm EH third-party archives first:
  ```bat
  python Engine\Platforms\Wasm\Build\BuildThirdParty.py FreeType2WasmEH libPNGWasmEH
  ```
  WasmForge includes thread-entry exception guards (`WasmExceptionGuard.h`), worker C++ exception decoding (`wasm_crash.js`), and the `PngImageWrapper.cpp` Wasm SJLJ use-after-free fix so corrupt PNGs never crash workers.

---

### Q8. H.265 / HEVC video does not play in `<video>` (`WasmBrowserMedia`)
- **Fix**: Open DevTools Console and look for `[WasmBrowserMedia] <video> error ... | canPlayType: H.264(avc1)=..., H.265(hvc1)=..., H.265(hev1)=...`.
  - If `hvc1=probably` but `hev1=no`, remux/re-encode MP4 with `-tag:v hvc1` (FFmpeg).
  - If both are `no`, the host browser/OS lacks hardware HEVC decoding — serve H.264 (`avc1`) or WebM (VP9/AV1).
  - If playback starts but the UE texture stays black, check that the media server sends `Access-Control-Allow-Origin` and `Cross-Origin-Resource-Policy: cross-origin`.

---

### Q9. UAT packaging fails to connect to local ZenServer (`[::1]:8558`) when a Windows HTTP proxy (Clash / v2ray) is enabled
- **Fixed natively in WasmForge**: Windows WinINET proxy bypass lists typically include `localhost;127.*` but omit IPv6 `[::1]`. WasmForge patches `ZenUtils.cs` (`IsLoopbackHost`) and `WasmPlatform.Automation.cs` so all loopback HTTP requests (`localhost`, `127.*`, `[::1]`, `::1`) automatically set `SocketsHttpHandler { UseProxy = false }`, allowing packaging to succeed with local proxies running.

---

### Q10. Cannot type Chinese/Japanese/Korean (IME) or open the mobile soft keyboard inside UMG `EditableTextBox` / Slate inputs
- **Supported natively in WasmForge**: `FWasmTextInputMethodSystem` (`ApplicationCore`) + `wasm-ime.js` automatically focus a hidden caret-anchored `<input>` whenever an editable Slate/UMG text widget activates, rendering live IME composition text and committing UTF-8 strings cleanly while suppressing `keyCode == 229` duplicate key events. Make sure `wasm-ime.js` is present alongside `index.html` (staged automatically by WasmForge).

---

### Need Help? / 社区求助
Join **QQ Group `597551670`** or open a thread in [GitHub Discussions](https://github.com/XiaoZiTianXiu/WasmForge/discussions) — attach the JSON downloaded from `?compat=1` (**Download JSON**) for fastest diagnosis!
