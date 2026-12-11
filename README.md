# Eden Pixel PowerVR

Unofficial PowerVR patch project for Eden on Pixel devices. Iteration history and debugging notes for developers and coding agents (e.g. Google Antigravity). Not an official Eden release, not merge-ready as-is. No Nintendo keys, firmware, games, saves, or personal data included. Do not add any.

## TL;DR

- Base: Eden commit `40895a4a1eb4e494d1cf258e23b6272265e99cde`
- Device: Google Pixel 11 Pro XL, Tensor G6, PowerVR C-Series CXTP-48-1536 MC1, Vulkan driver 1.662.3024, Vulkan API 1.4.317, 12 GB RAM model
- **v1 fix confirmed:** The Battle Cats Unite! live frame was black with colored speckles (audio OK, pause snapshot correct) on Eden Nightly 34de325f73-master. v1 PowerVR quirk patch fixed live picture; full round playable. Battle Cats is the regression case, protect it.
- **Open bug:** Hades title/menu character art diagonal smearing. Top triangle correct, bottom triangle vertical streaks, value stuck at diagonal. Pause snapshot also smeared (unlike Battle Cats). Confirmed with 2 ROMs, playable, freezes reported, exit `host_memory.cpp` assert may be separate shutdown issue.
- **v21 decisive evidence:** NDC-as-color varying visualization also breaks. Bottom-right triangle R≈G constant down columns. Generic varying interpolation broken in that draw, not UV/texture/sampler specific.
- **v22 pending verdict:** Negative-height viewport diagnostic built and log received, screenshot verdict pending at handoff time. See decision tree below. Do not assume result.

## Symptom geometry (Hades)

Art quad = 2 triangles. Top-left triangle samples/interpolates correctly. Bottom-right triangle: interpolated V (and in v21, NDC x/y) is a function of position along diagonal only, constant down columns, as if bottom-right vertex weight is zero. Menu/UI left side clean. Thin vertical lines / yellow streak / magenta edge at far right in diagnostics.

Guest data is sane (v18 dump):
- Art draw: indexed Triangles, icount=12, base_index=8, vertices 8-15, indices `0 1 2 / 1 3 2 / 4 5 6 / 5 7 6` (relative)
- Attributes stride 40: a0 offset0 R32G32B32A32 Float position, a1 offset16 R8G8B8A8 UNorm color, a2 offset20 R32G32 Float UV, a3 offset28 R32G32B32 Float
- UV quad1 U 0.000541-0.693182, V 0.478175-0.954365; quad2 V 0.955688-0.999339
- Positions unusual encoding: x 0/1920, y constant 1080, z -623.5385..623.5386 carries vertical, a3 = 960,1080,-1 constant
- Viewport scale (640,-360,1), translate (640,360,0), swizzle 0x6420, rect 1280x720, depth_test=0, depth_write=0, cull_en=0, front_face=2305, window_origin_mode=0, flip_y=0, swizzle_y=2 (v21/v22 state log)
- BC7 large art textures 2048x2048, 1848x1512 etc., guest format 30 BC7_UNORM, CPU-decoded (gpu_unswizzle_enabled=false), hash stable across runs (1848x1512 FNV-1a64 0x79671fcfb5192aec)
- Shader: VS 2e562176 in_attr0-3 → out color/UV; FS 8f8feff9 single OpImageSampleImplicitLod, no bias/LOD/Grad, no derivatives, no fp16/RelaxedPrecision, no Flat/NoPerspective/Centroid/Sample in original. Smooth perspective default.

## v1 confirmed fix (Battle Cats)

PowerVR only, vendor 0x1010:
- Force FIFO present mode
- Prefer R8G8B8A8_UNORM swapchain surface, view format matches surface (instead B8G8R8A8 surface + RGBA view via mutable-format)
- Disable VK_KHR_swapchain_mutable_format
- Cap ExtendedDynamicState at EDS1 (disable EDS2/EDS3), disable VertexInputDynamicState

Context: Eden issue #398 Pixel 10 Pro XL PowerVR glitches, bisected commit 5edcdea enabling EDS features. Community patches in issue were NOT downloaded/applied; v1 written from evidence.

## Ruled out — do not repeat without new evidence

Settings: shader cache clear, docked/handheld, resolution, GPU accuracy High, async GPU off, ASTC CPU, anisotropy 1x/16x, bilinear window filter, FXAA, SMAA, BCn Texture Patching ON, Disable Buffer Reorder ON.

Builds (cache cleared where shader change, see ITERATIONS.md):
v2 all EDS off, v3 custom border color/swizzle off, v4 A8B8G8R8→R8G8B8A8 format alternatives, v6 format spelling unification, v7 present/capture format51→37 (validation 02275 to zero), v8 legal EDS1 feature re-enable (08971 to zero, validation clean), v9 BCn mutable-format/extended-usage/storage skip, v10 linear tiling converted BCn, v13 explicit LOD0, v14 NoPerspective, v15 texelFetch sampler bypass, v16 UV-as-color (itself streaks), v17 dynamic vertex input forced, v19 split one draw per triangle, v20 whole-vector Position w=1, v21 UV-attribute-specific fault.

Real bugs found but not smear cause: unsupported A8B8G8R8_*_PACK32 format51 usage, storage view format51 validation error, EDS extension/feature inconsistency (extension present, feature cleared, apiVersion<1.3 dynamic commands).

## Current code state

Checkout at base commit, working tree = v22 diagnostic, 16 files, +511/-33:
`emit_spirv_image.cpp, emit_spirv_special.cpp, spirv_emit_context.cpp/.h, profile.h, maxwell_to_vk.cpp, pipeline_helper.h, present/layer.cpp, present/util.cpp, renderer_vulkan.cpp, vk_pipeline_cache.cpp, vk_rasterizer.cpp, vk_swapchain.cpp, vk_texture_cache.cpp, vulkan_device.cpp/.h`

This accumulates v1 fix + format fixes + diagnostics (draw/bc7bind/bc7hash/vtxdump/state logging, NDC visualization, positive-height viewport). **Split before any upstream PR:** (1) clean v1 PowerVR quirk, (2) format51 fixes, (3) EDS feature fix, (4) diagnostics branch only. Diagnostic visualization/logging must not merge.

Full cumulative diff per version in `patches/`, per-version notes in `readmes/`, table in `ITERATIONS.md`.

## Build

- JDK 17, Android SDK 36, NDK 30.0.16248370, CMake 3.31.6, AGP 8.13.2
- `./gradlew assembleMainlineRelWithDebInfo` (offline after deps cached)
- arm64-v8a only, package `dev.eden.eden_emulator.relWithDebInfo`, minSdk 33, targetSdk 36, debug-signed, installs alongside nightly, settings/saves carry on upgrade
- Incremental ~4-6 min, clean ~1.5-2 hr on 4-core/7.8GB host, ninja -j2 to avoid OOM thrash
- APKs ~52 MB each, do NOT commit to git. Optional GitHub Release asset for v1 + latest diagnostic only, with SHA256.

## Test protocol (device owner)

1. Install APK over previous (same package).
2. Clear Hades shader cache for any shader/SPIR-V change. Required, ledger entry invalid without it.
3. Settings: Graphics debugging ON, BCn Texture Patching OFF, Disable Buffer Reorder OFF, anisotropy Default, AA None, window filter Nearest. One variable at a time.
4. Hades title 15-30s, screenshot full frame, note clean/changed/identical.
5. Close Eden, send `eden_log.txt` before launching another game. Path: `Android/data/dev.eden.eden_emulator.relWithDebInfo/files/log/eden_log.txt` (scoped storage may hide; use Eden Share debug logs or USB/adb). GPU log only if GPU Log Level set; Standard suppresses shader lines, Verbose for `[Shader] Compiled`.
6. Battle Cats regression after log captured, clear its shader cache, one round, crash/freeze/glitch check.
7. Longer Hades play 10+ min for freeze timing (play vs exit), FPS, heat, once title clean.
8. Restore normal play: Graphics debugging OFF, shader dumps OFF.

Automation note: adb install/screenshot/log pull script is safe; `pm clear` wipes settings/saves/keys — never without explicit owner approval and exact paths shown. Delete only shader-cache folders, after listing them.

## Next steps decision tree

### A. v22 screenshot verdict first
v22 = PowerVR never negative-height VkViewport (skip both Y-flip negations in GetViewportState), NDC visualization identical to v21, image upside-down expected.

- **Gradients smooth both triangles, upside down:** negative-height viewport interpolation is culprit. Proper fix: positive height + flip `gl_Position.y` in VS epilogue (check front-face/winding), scoped to PowerVR draws that would have negated Y. Remove NDC visualization, restore normal sampling. Test Hades right-side-up clean, Battle Cats, second ROM, true 3D perspective scene, 10+ min.
- **Same R≈G constant columns:** negative height exonerated. Compare v21/v22 `diag v21 state` lines, then RenderDoc capture (needs debuggable build + PC RenderDoc + adb; current debug-signed APK debuggable flag not set) or minimal homebrew quad repro, or bisect older Eden v0.0.4 (worked Pixel 10 per issue #398). No blind hypothesis builds.
- **Nothing renders / culling flipped:** cull/front-face interacts, log+screenshot decide.

### B. Other decisive instrumentation if v22 same
- RenderDoc Android frame capture of Hades title draw, inspect vertex outputs, barycentrics, pipeline state vs clean UI draw.
- Minimal Vulkan repro app: fullscreen quad, negative-height viewport, smooth varyings, PowerVR — isolates driver vs Eden state.
- Compare clean draw vs art draw full pipeline state (provoking vertex, primitive restart, polygon mode, rasterization stream, viewport count).
- Upstream issue with v1 fix + Hades evidence, ask maintainers about NV viewport swizzle fallback path. Nothing submitted upstream yet; owner approval required before posting.

## Warnings

- PowerVR closed driver, no Turnip. Some bugs may be unfixable in Eden; workaround scoping matters.
- v20 w=1 and v14 NoPerspective break true 3D; diagnostic only, already reverted/ruled out.
- Do not claim Hades fixed from title screenshot alone; require gameplay + Battle Cats regression.
- Inspect screenshots full frame, pixel-sample columns; v16 was initially misread as smooth, owner correction + pixel analysis reversed it.
