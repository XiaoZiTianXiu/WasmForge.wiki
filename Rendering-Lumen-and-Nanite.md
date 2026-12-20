# Rendering, Large-World Lumen & Opt-In Nanite / 渲染、大世界 Lumen 与实验性 Nanite

## 1. 3-Tier Automatic WebGPU Rendering Pyramid / 三级自适应渲染体系

| Tier | Shader Platform | Target Hardware | Key Capabilities |
|---|---|---|---|
| **Tier 3 — Desktop** | `SP_WEBGPU_SM5` | NVIDIA / AMD / Intel Arc / high-end Moore Threads (when `bTargetDesktopTier=True`) | Deferred shading, Software Lumen GI & **Lumen Reflections**, GlobalSDF, VolumetricFog, TAA, opt-in WebGPU Nanite |
| **Tier 2 — Mobile Deferred** | `SP_WEBGPU_ES3_1_DEFERRED` | **Golden sweet spot for domestic GPUs**, laptops, macOS, Linux (`bTargetMobileDeferredTier=True`, on by default) | Full PBR deferred shading, dynamic lights, cached CSM shadows, **no `subgroups` / `tier2` / 16-storage-buffer requirements** |
| **Tier 1 — Mobile Forward** | `SP_WEBGPU_ES3_1` | Phones, tablets, integrated GPUs, `device.lost` auto-recovery fallback | Widest WebGPU compatibility |

---

## 2. Large-World Lumen & GlobalSDF Enhancements / 大世界 Lumen 增强

1. **Lumen Reflections Enabled by Default on SM5 (`r.Lumen.Reflections.Allow=1`)**:
   - Fixes WGSL wave-prefix tile classification divergence in `LumenReflections.usf` and promotes reflection UAV storage to `PF_FloatRGBA` in `LumenReflections.cpp`.
2. **2D / Chunked GlobalSDF Compose Dispatch**:
   - Eliminates WebGPU `maxComputeWorkgroupsPerDimension` (`65,535`) overflow on large worlds (`> 8,191` GlobalSDF pages) by factoring 1D page dispatch into 2D / chunked passes (`GlobalDistanceField*`).
3. **Lumen Radiosity Temporal Accumulation**:
   - Uses `PF_FloatRGBA` (`rgba16float`) in `LumenSceneDirectLighting.cpp` so radiosity probes accumulate cleanly across frames instead of snapping on non-storage `R11G11B10`.
4. **Heightfield `R16Unorm` 2×2 Bilinear Depth Gather**:
   - Performs manual 2×2 `GatherRed` bilinear interpolation in `LumenSoftwareRayTracing.ush`, removing stepped terrain artifacts when `r16unorm` lacks linear filtering.
5. **Zero-Copy 16-Storage-Buffer Offscreen Shadows**:
   - Keeps directional offscreen shadow shaders inside WebGPU's 16-storage-buffer-per-stage ceiling (`LumenSceneDirectLightingSoftwareRayTracing.usf`).
6. **SM5 `SRT.UniformBlockMap` & Type-Safe `StageResource` Binding Parity**:
   - Passes `PLATFORM_SUPPORTS_UNIFORM_BUFFER_OBJECTS` (`bSupportsUniformBufferObjects=true` on `SF_WEBGPU_SM5`) into `BuildResourceTableMapping` in `ShaderFormatWGSL.cpp` and adds `SRT.UniformBlockMap` + reverse/type-filtered `StageResource` lookup in `WebGPUBindGroups.cpp`, eliminating buffer-SRV vs `SceneDepthTexture` slot-0 collisions (such as `UBO_View_DistantSkyLightLutBufferSRV` shadowing `SceneTexturesStruct_SceneDepthTexture` in `ExponentialPixelMain` and blacking out geometry below the 3D horizon).
7. **Background-Tab / Freeze / Occlusion Render-Fence Protection**:
   - Tracks browser `visibilitychange`, `freeze`/`resume`, and `pagehide`/`pageshow` events (`WasmIoWorker.cpp`, `WebGPUDevice.cpp`, `WebGPUViewport.cpp`, `RenderCommandFence.cpp`) so backgrounded tabs pause the 120s render-thread timeout instead of aborting.

<table>
  <tr>
    <td width="50%" align="center">
      <img src="images/wasmforge-lyra-webgpu-expanse.png" alt="Lyra L_Expanse running live in Chrome WebGPU Desktop SM5" />
      <br />
      <sub><b>Verified Desktop SM5 (`SP_WEBGPU_SM5`)</b> — Lyra <code>L_Expanse</code> with Lumen GI, floor specular reflections, shadows &amp; height fog.</sub>
    </td>
    <td width="50%" align="center">
      <img src="images/wasmforge-lyra-webgpu-lobby.png" alt="Lyra FrontEnd Lobby running live in Chrome WebGPU Desktop SM5" />
      <br />
      <sub><b>Verified Desktop SM5 (`SP_WEBGPU_SM5`)</b> — Lyra FrontEnd Lobby with full depth-aware height fog and Lumen GI.</sub>
    </td>
  </tr>
</table>

---

## 3. Experimental Opt-In WebGPU Nanite / 实验性 WebGPU Nanite

- **Disabled by default** (`r.Nanite.ProjectEnabled=False` in `BaseWasmEngine.ini`) so standard web cooks keep full non-Nanite fallback meshes and zero experimental overhead.
- **How to opt in** (desktop Chrome/Edge with WebGPU `subgroups` and `SP_WEBGPU_SM5`):
  ```ini
  ; <Project>/Platforms/Wasm/Config/WasmEngine.ini
  [/Script/Engine.RendererSettings]
  r.Nanite.ProjectEnabled=True

  [WebGPU.SM5]
  r.Nanite.Tessellation=0
  r.Nanite.PersistentThreadsCulling=0
  ```
- **Architecture**: Uses a wait-free, tear-free **2-word (`8 bytes/pixel`) 32-bit storage-buffer atomic VisBuffer** emulation under `COMPILER_WGSL` (`NaniteWritePixel.ush`, `NaniteWebGPUEmulatedVisBuffer.usf`), avoiding WebGPU's lack of 64-bit texture atomics while eliminating depth/payload bit tearing.
- **Nanite Tessellation & Visibility**: Packs `TessellationTable` into `Texture2D<uint>`, merges patch-split control/indirect buffers under WebGPU's 16-storage-buffer cap, uses subgroup-only `WorkDistribution.ush`, and adds async `FNaniteWebGPUActiveBinTracker` direct dispatch plus distance/screen-size visibility culling.
- See `Engine/Platforms/Wasm/Docs/ExperimentalNanite.md` for full details.

---

## 4. Advanced WebGPU SM5 Rendering Parity / 进阶 WebGPU 渲染特性

- **Buffer-Atomic VSM (`VSM_EMULATED_TEXTURE_ATOMICS`)**: Linear `PhysicalPagePoolLinear` + `PageRequestFlagsLinear` + dirty-page indirect resolve CS (`VirtualShadowMapEmulatedResolve.usf`), keeping `SP_WEBGPU_SM5` within WebGPU storage-texture limits (`<= 8`) while avoiding texture atomics.
- **Substrate Adaptive GBuffer (`bSupportsAdaptiveGBuffer=true`)**: Non-aliasing `MaterialTextureArrayExtra` UAV sync across BasePass & SingleLayerWater with automatic `PF_FloatRGBA` UAV fallbacks.
- **OIT (`bSupportsOIT=true`)**: Sorted Triangles (32-bit index UAV) + 32-bit Buffer-Atomic PPLL with explicit Reversed-Z Late-Z depth culling and Dual-Source Blending resolve.
- **HairStrands (Groom)**: Buffer-Atomic PPLL visibility (with Late-Z depth test), buffer-atomic 3D virtual voxelization + resolve CS, subgroup-agnostic LDS tile reduction (`HairSupportsWaveOps`), and `CFLAG_Wave32` WebGPU guards.
- **SVT / RVT Virtual Textures & 4-Slot Async HZB Occlusion**: WebGPU-safe virtual texture UAV formats & page table updates, 4-slot async `FRHIGPUTextureReadback` HZB occlusion pipeline, and opaque exponential height-fog distance culling.
- **NNERuntimeRDG (`bSupportsNNEShaders=true`) & NiagaraFluids**: Lock-free 3-pass Blelloch `CumSum` (preventing WGSL cross-workgroup spinlock TDR) + `NNERuntimeRDG_Wasm` extension (`WITH_NNE_RUNTIME_HLSL`), plus Buffer-Atomic `IntRenderTarget2D` & `RasterizationGrid3D` resolve (`NiagaraIntAtomicResolve.usf`).

---

## 5. Opt-In SoftwareRT, Software MegaLights & Compute Path Tracing / 软件光追与路径追踪

All three layers are **opt-in** (zero overhead when disabled):
- **Layer 0 — Compute BVH2 `SoftwareRT`** (`r.WebGPU.SoftwareRT=1`): CPU binned-SAH BLAS pool + 7-pass GPU Compute Karras LBVH TLAS (`SoftwareRTBuildTLAS.usf`, 4 read-only storage buffers).
- **Layer 1 — Software MegaLights** (`r.MegaLights.SoftwareRayTracing.Allow=1`, `r.MegaLights.SoftwareRayTracing.UseComputeBVH=1`): Analytic shadow ray tracing against the Compute BVH2 scene + automatic 2-pass `StochasticLighting` tile classification split (`<= 8` storage textures per stage).
- **Layer 2 — Compute Software Path Tracing** (`r.WebGPU.SoftwarePathTracing=1` + `ShowFlag.PathTracing`): Progressive 8×8 `RGBA32F` ping-pong path tracer with multi-bounce GGX/Lambert BSDF sampling, NEE across Directional/Point/Spot/Rect/Sky lights, and optional Lumen Surface Cache shading.
