# WasmForge Wiki

Welcome to the official documentation hub for **WasmForge** — an independently maintained modified fork of **Unreal Engine 5.9.0-release** for production WebAssembly + WebGPU deployment.

欢迎来到 **WasmForge** 官方文档知识库——基于纯净官方 **UE 5.9.0-release** 独立重构维护的 WebAssembly + WebGPU 生产级引擎分支。

---

## Navigation / 文档导航

| Topic / 专题 | Summary / 内容概览 |
|---|---|
| **[Quick Start / 快速上手](Quick-Start)** | Prerequisites (VS2022, Emscripten 6.0.10), `Setup.bat`, SDK validation, optional `MikkTSpace` / `WasmEH` libs, first build |
| **[Editor Packaging & Lightweighting / 编辑器一键打包与轻量化](Editor-Packaging-and-Lightweighting)** | **Project Settings → Platforms → Wasm → WasmForge**, `InstantPlayPreset`, **OPFS differential cache**, **one-click PSO Prewarm capture (`WasmPrewarmCapture.py`)**, ThinLTO/SizeOpt, Brotli-11, Oodle Leviathan, `WasmSpatialChunks.py`, `WasmStageAnalyzer.py`, COOP/COEP deployment |
| **[Web Bridge & Memory Guard / 前端通信桥与显存水位守卫](WebBridge-and-MemoryGuard)** | Clean-room **`WasmWebBridge`** plugin (`UWasmWebBridgeSubsystem`) + **`window.wasmforge` JS/TS SDK** (Vue/React JSON & binary `Float32Array`, transparent canvas), plus **`WebGPUMemoryGuard`** 3-tier VRAM & Wasm heap watermark protection (`window.ueMemoryGuard`) |
| **[Domestic GPU & Zero-Black-Frame / 国产显卡与信创全栈适配](Domestic-GPU-and-Zero-Black-Frame)** | Spec-compliant Compatibility Mode, `unorm8x4` `.zyxw` BGRA→RGBA swizzle, Chromium 124–132 / ArkWeb M132, ETC2/ASTC TBDR, `VK_LAYER_WASMFORGE_domestic` implicit layer, CEF/Electron/Nginx/systemd kit, `wasmforge-cli` (`xinchuang-audit`, `inspect-wasm`, `wgsl-lint --compat-mode`), live Chromium `PackagedLyraV2` (`83/100 Grade B`, 0 errors) |
| **[Rendering, Lumen, Nanite & SoftwareRT / 渲染、大世界 Lumen、Nanite 与软件光追](Rendering-Lumen-and-Nanite)** | 3-tier WebGPU pyramid, Lumen Reflections, 2D GlobalSDF, **opt-in Nanite + Tessellation**, **Buffer-Atomic VSM**, **Substrate Adaptive GBuffer**, **OIT (Sorted Triangles + Buffer-Atomic PPLL)**, **HairStrands PPLL & Voxelization**, **SVT/RVT**, **4-slot HZB**, **NNERuntimeRDG**, **NiagaraFluids**, and **opt-in Compute BVH2 SoftwareRT + Software MegaLights + Software Path Tracing** |
| **[Multiplayer, WebXR, NNE & Browser Ecosystem / 多人联机、WebXR、AI 与浏览器插件生态](Multiplayer-and-Browser-Media)** | HTTP/3 WebTransport + WS fallback (`WasmNetGateway` + `/v1/trace`), **`WasmWebRTCNet`** P2P Listen Server, **`OnlineSubsystemWasm`** (OAuth2 PKCE + OPFS UserCloud), **`AudioCaptureWasm`** + **`VoiceChatWasm`** (HRTF 3D), **`WasmBrowserMedia`**, **`WasmMovieCapture`** (WebCodecs MP4/WebM), **3D/2D `WebBrowserWidget_Wasm`**, **`WebXR` + `OpenXR_Wasm`**, **`NNERuntimeWasm`** (Host Cooker + ORT-Web RDG), **FSA + Multi-Window `popup.html`**, **`-WasmDualArch`** & **`-WasmLLM`** |
| **[FAQ & Troubleshooting / 常见问题与排错](FAQ-and-Troubleshooting)** | COOP/COEP headers, Windows integrated GPU hijacking, FXC vs DXC, Linux UOS/Kylin Vulkan flags, `-WasmExceptions`, Memory64 > 4 GiB, `device.lost` recovery |

---

## Live Showcase & Diagnostics / 真机实跑与编辑器实拍

### Official Epic Lyra Starter Game in Chrome WebGPU (`desktop SM5`)

- **`LyraGame.wasm` (Development)**: **`214.78 MiB` raw → `43.13 MiB` Brotli (`.br`)** (`-79.9%` wire)
- **Full 3-tier staged build (`4,044` cooked packages)**: **`550.68 MiB` raw → `370.45 MiB` wire**, **`239.28 MiB` first-paint wire**
- **Live Chrome WebGPU (`SP_WEBGPU_SM5`)**: **`4.7 s`** to interactive 3D lobby (`1.0 s` engine boot), full Lumen GI + Lumen Reflections + Shadows + Height Fog + AI bots + HUD, **`0` console errors**

<table>
  <tr>
    <td width="50%" align="center">
      <img src="images/wasmforge-lyra-webgpu-expanse.png" alt="Lyra L_Expanse running live in Chrome WebGPU Desktop SM5" />
      <br />
      <sub><b>Chrome WebGPU (Desktop SM5)</b> — Lyra <code>L_Expanse</code> Elimination Arena with Lumen GI, reflections, height fog &amp; live bots.</sub>
    </td>
    <td width="50%" align="center">
      <img src="images/wasmforge-lyra-webgpu-lobby.png" alt="Lyra FrontEnd Lobby running live in Chrome WebGPU Desktop SM5" />
      <br />
      <sub><b>Chrome WebGPU (Desktop SM5)</b> — Lyra 3D FrontEnd Lobby (<code>4.7 s</code> load, 0 errors).</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="images/wasmforge-editor-package.png" alt="WasmForge Editor Platforms -> Package Project -> Wasm" />
      <br />
      <sub><b>Editor One-Click Packaging</b> — <code>Platforms → Package Project → Wasm</code>.</sub>
    </td>
    <td width="50%" align="center">
      <img src="images/wasmforge-editor-settings.png" alt="Project Settings -> Platforms -> Wasm (Web) -> WasmForge" />
      <br />
      <sub><b>Project Settings → Platforms → Wasm (Web) → WasmForge</b> — all 8 visual production controls.</sub>
    </td>
  </tr>
</table>

<p align="center">
  <img src="images/wasmforge-compat-report.png" alt="WasmForge Live Chromium WebGPU Diagnostic Report (?compat=1)" width="510" />
  <br />
  <sub>Real Chromium WebGPU <code>?compat=1</code> live probe &amp; diagnostic export (<code>gpu_bench</code>, shader compiler detection, and one-click JSON export).</sub>
</p>

---

## Community & Support / 社区交流

- **QQ 交流群 / QQ Group**: **`597551670`**
- **GitHub Discussions**: https://github.com/XiaoZiTianXiu/WasmForge/discussions
- **Issue Tracker**: https://github.com/XiaoZiTianXiu/WasmForge/issues

---

## License Boundaries / 协议边界

- **Unreal Engine & Engine Modifications**: Governed by the **Unreal Engine End User License Agreement** (`LICENSE.md`, https://www.unrealengine.com/eula).
- **`WasmNetGateway`** & **`wasmforge-cli`** (`Engine/Platforms/Wasm/Programs/`): Independently dual-licensed under **MIT OR Apache-2.0**.
- WasmForge is maintained independently by **XiaoZiTianXiu** and contributors and is not affiliated with or endorsed by Epic Games, Inc.
