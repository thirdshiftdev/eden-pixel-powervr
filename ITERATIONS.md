# Iterations v1-v22

Base commit 40895a4a1eb4e494d1cf258e23b6272265e99cde. Each patch in `patches/` is cumulative vs base unless noted. Cache = Hades shader cache cleared before test where known/required.

| Ver | Change / hypothesis | Test result |
|---|---|---|
| v1 | PowerVR FIFO, RGBA swapchain surface/view match, no mutable-format, EDS cap EDS1, no VertexInputDynamicState. Presentation/swapchain fault. | **Battle Cats fixed**, round completed. Hades smear found after. |
| v2 | All ExtendedDynamicState disabled. | Hades identical, cache cleared. |
| v3 | Disable VK_EXT_custom_border_color + border_color_swizzle, swapchain logging. | Identical. Resolution/docked also no change. |
| v4 | Unsupported A8B8G8R8_*_PACK32 (format51) fallback R8G8B8A8_* in GetSupportedFormat. Log: format51 emulated as 37. | Identical. Real bug, not cause. GPU accuracy High / async GPU off / ASTC CPU all no. |
| v5-diag | Validation layer bundled, bounded image/view/sampler/framebuffer logging. Rendering = v4. | Validation errors found: storage view format51 (02275), dynamic commands without EDS feature/apiVersion (08971), generic noise. |
| v6 | Format spelling unified A8B8G8R8→R8G8B8A8 in MaxwellToVK::SurfaceFormat all usages. BC7 host 51→37. | Identical. 02275 still present via missed path. |
| v7 | Present layer/capture format51→37, wrapped view remap safety. | Identical. 02275 zero. Buffer Reorder ON no change. |
| v8 | EDS1 feature re-enabled on PowerVR (extension present, feature was cleared). First legal dynamic state. | Identical, validation 08971+02275 zero. Battle Cats clean. BCn patching ON no change. |
| v9 | Converted BCn skip mutable-format/extended-usage/view-format list/storage, usage 7. | Identical, validation zero. |
| v10 | Converted BCn VK_IMAGE_TILING_LINEAR. | Identical, tiling=linear logged. Anisotropy 1x/16x, bilinear, FXAA, SMAA no change. |
| v11-diag | Draw trace first 400, BC7 bind trace first 200. No fix. | Art draw icount12 viewport 640x-360, stride40 attrs, sampler aniso1 max_lod0 levels1. |
| v12-diag | BC7 CPU-decoded upload FNV-1a64 hash, shader dump request. | Hash stable, texture content consistent. Shader dumps obtained: implicit LOD only, no derivatives/fp16. |
| v13 | Implicit LOD → ExplicitLod 0 fragment, PowerVR profile flag. | No change, cache cleared. |
| v14 | Fragment Smooth inputs → NoPerspective. | Smeared, cache cleared. |
| v15 | Color2D sample → texelFetch clamp UV*size LOD0, sampler bypass. v13/v14 reverted. | Error still, cache cleared. Sampler/filter/wrap/LOD ruled out. |
| v16-diag | UV-as-color R=U G=V. | Streaks itself. Pixel analysis: V constant down columns, function of diagonal. UV varying broken. |
| v17 | Force VK_EXT_vertex_input_dynamic_state PowerVR. Normal sampling restored. | Not fixed, cache cleared. |
| v18-diag | Guest vertex/index dump signature draws. | Indices/UV corners sane, unusual position encoding y=1080 const, z vertical. |
| v19 | Split indexed Triangles >3 into one vkCmdDrawIndexed(3) per triangle. | Not it. Primitive grouping ruled out. |
| v20 | VS epilogue whole-vector Position store w=1. | No change. Partial component writes ruled out. |
| v21-diag | Extra varying loc15 NDC xy/w + vertex parity as color, pipeline state dump. v20 reverted. | Bottom-right R≈G constant columns. Generic interpolation broken, not UV-specific. State: vp_scale 640,-360 swizzle 0x6420 depth/cull off. |
| v22-diag | PowerVR never negative-height viewport, NDC viz identical, upside-down expected. | **Log received, screenshot verdict pending.** Smooth upside-down = negative-height culprit, fix positive height + VS y-flip. Same columns = exonerated, RenderDoc/bisect next. |

APK SHA256/sizes per version are in `readmes/README-v*.md`. APK binaries not in this packet.
