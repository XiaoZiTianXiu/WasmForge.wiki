# Editor Packaging & Near-Lossless Lightweighting / 编辑器一键打包与轻量化

## 1. One-Click Editor Packaging / 编辑器图形化一键打包

WasmForge integrates directly into Unreal Editor's native **Platforms → Wasm → Package Project** workflow and **Project Settings → Platforms → Wasm → WasmForge**:

| Setting in `Project Settings → Platforms → Wasm → WasmForge` | Default | Effect / 作用 |
|---|---|---|
| **Instant-Play Packaging Preset** (`InstantPlayPreset`) | `Custom` | `Custom` / `InstantPlayBalanced` / `InstantPlayLossless` — one-click activation of `-WasmSizeOpt`, ThinLTO (Test/Shipping), Brotli q11, Oodle containers, native-only culture without ICU, OPFS differential cache, and Stage Size Analyzer |
| **Enable OPFS Differential Cache** (`bEnableOpfsCache`) | `True` | Emits `<meta name="ue-opfs-cache" content="1">`; keeps unchanged `sha1` blobs in OPFS across updates and prunes only obsolete hashes (`?opfs=0` bypasses; inspect `window.ueOpfsStats`) |
| **Enable WebGPU VRAM & Heap Watermark Guard** (`bEnableMemoryGuard`) | `True` | Emits `<meta name="ue-memory-guard" content="1">`; enables 3-tier hysteresis VRAM/heap protection (`r.WebGPU.MemoryGuard=1`, live telemetry in `window.ueMemoryGuard`) |
| **Zero-Black-Frame Pipelines** (`bZeroBlackFrame`) | `True` | Emits `<meta name="ue-zero-black-frame" content="1">`; keeps loading-cover prewarm async while live draws NEVER skip for compiling PSOs (0 transient black blocks) |
| **Domestic GPU Mode** (`DomesticGpuMode`) | `Auto` | `Auto` / `Performance` / `Conservative` / `Off` — writes `<meta name="ue-domestic-gpu">` (overridable via `?domestic=perf|safe|off`) |
| **Optimize Wasm Binary For Size** (`bOptimizeWasmForSize`) | `False` | Passes `-WasmSizeOpt` to UBT (`-Oz`/`-Os` for size-flagged modules; recommended for `Shipping`) |
| **Wasm Link-Time Optimization** (`WasmLtoMode`) | `None` | `None` / `Thin` / `Full` — passes `-WASMLTO=thin|full` to UBT (`Thin` recommended for `Shipping`) |
| **Strip Debug Info At Link** (`bStripLinkDebugInfo`) | `False` | Strips DWARF in `wasm-ld` before Binaryen to drastically lower peak host RAM during linking |
| **Native Wasm Exceptions** (`bUseWasmExceptions`) | `False` | Enables `-fwasm-exceptions -sSUPPORT_LONGJMP=wasm` (requires `FreeType2WasmEH` & `libPNGWasmEH`) |
| **Log Stage Size & Lightweighting Report After Packaging** (`bRunStageSizeAnalyzer`) | `True` | Automatically runs `WasmStageAnalyzer.py` at the end of `Package()` and prints wire-size breakdown & load times right into the Editor Output Log |
| **Include Domestic GPU Launchers In Archive** (`bIncludeDomesticGpuLaunchers`) | `True` | Generates `Play_<Game>_DomesticGPU.bat` (Windows Vulkan) and `play-<game>-uos-kylin.sh` (UOS/Kylin Linux) beside `Play_<Game>.bat` |
| **Include One-Click Prewarm Capture Launcher In Archive** (`bIncludePrewarmCaptureLauncher`) | `True` | Generates `Capture_Prewarm_<Game>.bat` / `capture-prewarm-<game>.sh` + `WasmPrewarmCapture.py` to capture PSOs in browser and auto-pack `WebGPUPrewarm-<ShaderFormat>.json` |

After adjusting settings, simply click **Platforms → Package Project → Wasm** in the Unreal Editor toolbar.

### Editor Preview Modes / 编辑器内实时预览与伴随真机预览

1. **In-Viewport Preview (No Packaging Required)**: open **Settings → Preview Platform → Wasm** and select:
   - **`WebGPU Desktop SM5`** (`SP_WEBGPU_SM5` + `Wasm_Desktop` DeviceProfile — appears when `bTargetDesktopTier=True`)
   - **`WebGPU Deferred`** (`SP_WEBGPU_ES3_1_DEFERRED` + `Wasm_Mobile`)
   - **`WebGPU Forward`** (`SP_WEBGPU_ES3_1` + `Wasm_Mobile`)
2. **Side-by-Side True WebGPU Companion Preview + 20 Hz Camera Sync**:
   - Open **Tools → WasmForge → WasmForge WebGPU Preview** (or run console command `Wasm.Preview [desktop|deferred|forward|compat]`).
   - Serves `Saved/StagedBuilds/Wasm` via `wasmforge-cli serve` (or `serve.py`), opens a borderless Chrome/Edge `--app` window, and streams your active Editor viewport camera (location, rotation, FOV) at 20 Hz directly into the live WebGPU build via `WasmWebBridge` (`Wasm.CameraSync 0` / `Wasm.PreviewStop` to release or stop).

<table>
  <tr>
    <td width="50%" align="center">
      <img src="images/wasmforge-editor-package.png" alt="Unreal Editor Platforms -> Package Project -> Wasm" />
      <br />
      <sub><b>Platforms → Package Project → Wasm</b> directly beside <code>Windows</code>.</sub>
    </td>
    <td width="50%" align="center">
      <img src="images/wasmforge-editor-settings.png" alt="Project Settings -> Platforms -> Wasm (Web) -> WasmForge" />
      <br />
      <sub><b>Project Settings → Platforms → Wasm (Web) → WasmForge</b> one-click configuration panel.</sub>
    </td>
  </tr>
</table>

### Real Measured Stage Report (Epic Lyra Starter Game, Development)

- **`LyraGame.wasm`**: `214.78 MiB` raw → **`43.13 MiB` Brotli (`.br`)** (`-79.9%` wire)
- **Full 3-tier build (`L_LyraFrontEnd` + `L_Expanse`, `4,044` cooked packages)**: `550.68 MiB` raw → **`370.45 MiB` total wire**, **`239.28 MiB` first-paint wire**
- Switching to `Shipping` + `Optimize Wasm Binary For Size` + `Wasm LTO = Thin` + `BrotliQualityRelease = 11` + `balanced` TextureLODGroup caps cuts wire size substantially further.

---

## 2. Near-Lossless Web Lightweighting Toolkit / 无损与近无损瘦身工具链

### Step A — Generate Project Config Presets (`WasmStageAnalyzer.py`)
```bash
# 100% bit-exact lossless savings (Shipping + ThinLTO + SizeOpt + Brotli-11 + Oodle Leviathan + RADA audio)
python Engine/Platforms/Wasm/Build/Tools/WasmStageAnalyzer.py --emit-preset lossless --out-dir <YourProjectDir>

# Near-lossless balanced (adds perceptual TextureLODGroup caps: 2048 Hero/UI/Sky, 1024 WorldNormal/Specular — 45-65% smaller containers)
python Engine/Platforms/Wasm/Build/Tools/WasmStageAnalyzer.py --emit-preset balanced --out-dir <YourProjectDir>

# Domestic high-VRAM discrete GPU performance unlock + Zero-Black-Frame
python Engine/Platforms/Wasm/Build/Tools/WasmStageAnalyzer.py --emit-preset domestic-perf --out-dir <YourProjectDir>

# Domestic Xinchuang conservative + Zero-Black-Frame
python Engine/Platforms/Wasm/Build/Tools/WasmStageAnalyzer.py --emit-preset domestic-safe --out-dir <YourProjectDir>
```

### Step B — World Partition Spatial Chunking (`WasmSpatialChunks.py`)
Split large World Partition maps into deterministic 2D Morton Z-order pak chunks (`pakchunk1+`) so browsers download only the spawn neighborhood before first frame:
```bash
python Engine/Platforms/Wasm/Build/Tools/WasmSpatialChunks.py --help
```

### Step C — One-Click Pipeline Prewarm Capture & Auto-Writeback (Zero Hitch + Zero Black Blocks)
1. Double-click the archived `Capture_Prewarm_<Game>.bat` (or run `python Engine/Platforms/Wasm/Build/Tools/web/WasmPrewarmCapture.py --stage <StagedWasmDir> --project-dir <ProjectDir>`).
2. Orbit and explore your scene in the browser, then wait for auto-upload or click the floating **Save & Pack Prewarm** button.
3. `WasmPrewarmCapture.py` automatically runs `prewarm_pack.py`, installs `WebGPUPrewarm-<ShaderFormat>.json` into the stage (updating `wasm-manifest.json`, `wasm-cache.json`, and `.br`), and writes a copy directly to `<Project>/Build/Wasm/PipelinePrewarm/` for all future packages.

### Step D — Analyze Any Staged Folder
```bash
python Engine/Platforms/Wasm/Build/Tools/WasmStageAnalyzer.py <Project>/Saved/StagedBuilds/Wasm
```

---

## 3. Production Static CDN / Server Headers (COOP / COEP / Brotli)

Wasm pthreads require Cross-Origin Isolation. Ready-to-use templates live in `Engine/Platforms/Wasm/Build/Tools/deploy/templates/` (`nginx.conf`, `_headers`, `netlify.toml`, `.htaccess`, `web.config`):

```nginx
add_header Cross-Origin-Opener-Policy "same-origin" always;
add_header Cross-Origin-Embedder-Policy "require-corp" always;
```

- Serve pre-compressed `.br` siblings (`Content-Encoding: br`) for `.wasm`, `.js`, `.json`, `.data`, `.ucas`, `.utoc`.
- Never double-compress already Oodle-compressed `.ucas` files on the fly without pre-generated `.br`.
- For local preview, double-click the archived `Play_<Game>.bat`, `Play_<Game>_DomesticGPU.bat`, or run `sh play-<game>-uos-kylin.sh`.

---

## 4. Zero-Python Single-Binary Rust Toolchain (`wasmforge-cli`, MIT / Apache-2.0)

Build once locally (`cd Engine/Platforms/Wasm/Programs/wasmforge-cli && cargo build --release`, ~4.2 MiB static binary):
- **Direct UAT `Package()` Parallel Brotli**: `WasmPlatform.Automation.cs` (`WriteBrotliSiblings`) automatically detects `wasmforge-cli` and runs `compress --skip-containers` across all CPU cores (with automatic C# fallback if absent). On the 550.76 MiB Lyra stage, Brotli finishes in **`3.91 s`** (`5.64 s` total `Package()` time).
- **Auto-bundled into archives**: When built, UAT automatically copies `wasmforge-cli(.exe)` beside `serve.py` so `Play_<Game>.bat`, `Play_<Game>_DomesticGPU.bat`, `play-<game>-uos-kylin.sh`, and `Capture_Prewarm_<Game>.bat` run with **zero Python required** on end-user PCs (gracefully falling back to Python scripts if absent).
- **WGSL Prewarm Minifier + Auto `wgsl-lint`**: `wasmforge-cli prewarm` strips comments & compacts whitespace in every WGSL module and verifies each shader with `naga` (opt out via `--no-minify-wgsl`); UAT also runs `wasmforge-cli wgsl-lint` automatically after packaging whenever prewarm packs are present.
- **OPFS Binary Delta Hot Updates (`WFDP` v1)**: `wasmforge-cli diff --old Stage_v1 --new Stage_v2` generates rolling-hash `patches/*.wfdelta` (+ `.br`) and `wasm-delta.json`. Returning browsers patch warm OPFS blobs in place via `wasm-opfs-cache.js` (SHA-1 verified via WebCrypto) before pruning old hashes — turning a 40+ MiB `.wasm` re-download into a tiny delta patch! (Standalone `wasm32` crate: `Engine/Platforms/Wasm/Programs/wasmforge-delta-wasm/`.)
- **Automated UE 5.9 IoStore Boot Hot-Zone Relayout**:
  ```bash
  # 1. Capture live boot byte-range trace
  wasmforge-cli serve --root Saved/StagedBuilds/Wasm --log-json boot-trace.ndjson
  # 2. Reorder hot compressed blocks to offset 0 (preserves exact .ucas byte length for -WasmRelayoutDir=)
  wasmforge-cli relayout --stage Saved/StagedBuilds/Wasm --trace boot-trace.ndjson --out Saved/RelayoutWasm
  ```
- **Measured real-world performance (550.76 MiB Epic Lyra stage)**:
  - `wasmforge-cli check <stage>` — full 22-check parallel SHA-1 / size / `.br` integrity audit in **`0.21 s`** (~140× faster than Python `check_stage.py`).
  - `wasmforge-cli compress --skip-containers` (inside UAT `Package()`) — **`3.91 s`** (`301.82 MiB → 121.70 MiB`, `-59.7%`).
  - `wasmforge-cli relayout` — reordered all **7/7** real Lyra `.utoc`/`.ucas` containers with exact byte-length parity (`pakchunk0-Wasm.ucas`: `148,650,176 == 148,650,176`, `1,023 / 13,801` hot blocks moved to offset `0`).
