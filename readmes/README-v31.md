# Eden PowerVR v31 — Clean build (pending phone test)

Base: upstream Eden `e6bedeeef9934bb639294124d77bb8c50a64b37e`.

## Changes (v30 → v31)

Removed all superseded diagnostic code and the leftover `v10` tiling workaround, shrinking the cumulative patch from **98 KB (28 files, +1,077/−39)** to **40 KB (19 files, +316/−34 + 1 new shader)**.

### Kept (four verified PowerVR fixes)
1. **`v1` swapchain fix** (`vk_swapchain.cpp`, `vulkan_device.h`) — disable `VK_KHR_swapchain_mutable_format`, prefer `R8G8B8A8_UNORM` with matching `image_view_format`, force `FIFO`.
2. **`R8G8B8A8` format canonicalization** (`maxwell_to_vk.cpp`, `present/layer.cpp`, `present/util.cpp`, `renderer_vulkan.cpp`, `vk_texture_cache.cpp`, `vulkan_device.cpp`).
3. **EDS1 cap + feature re-enable** (`vulkan_device.cpp`) — fixes `VUID-08971` when EDS is disabled in settings.
4. **`v30` padded present shader** (`vulkan_present_padded.vert`, `host_shaders/CMakeLists.txt`, `present_push_constants.h`, `window_adapt_pass.{h,cpp}`) — 144-byte SPIR-V push-constant block fixing the Hades presentation smear.
- Plus the minimal Android GPU Profile header card and the 3 matching toggles (`swapchain_fix`, `format_canonical`, `eds1_cap`).

### Removed
- Leftover `v10` `VK_IMAGE_TILING_LINEAR` override and `v9` `MUTABLE_FORMAT_BIT | EXTENDED_USAGE_BIT` skip on converted BCn textures in `vk_texture_cache.cpp` (restores `VK_IMAGE_TILING_OPTIMAL` for better TBDR cache locality/bandwidth).
- Synchronous CPU FNV-1a byte-hashing (`bc7hash`) on up to 50 large BC7 texture uploads.
- All `v12`–`v27` diagnostic logging, `ReadBlockUnsafe` vertex dumps, `DiagBudget` counters, and `v22/v27` viewport logging.
- All diagnostic shader/recompiler/rasterizer/instance hooks (`emit_spirv_*`, `profile.h`, `pipeline_helper.h`, `vk_pipeline_cache.cpp`, `vk_rasterizer.cpp`, `vulkan_instance.cpp`) and the 5 dead UI toggles (`positive_viewport`, `ndc_diag`, `quad_subdivide`, `vertex_normalize`, `frame_capture`).

## Build

- Incremental Gradle build (`./gradlew assembleMainlineRelWithDebInfo --no-daemon`, `BUILD SUCCESSFUL in 9m 13s`)
- APK: `eden-powervr-v31-e6bedee.apk` (`52,105,491` bytes, `versionCode=34645816`, `versionName=e6bedee-relWithDebInfo`)
- SHA-256: `7f84f8bc74c9a7e8f1ebdd305d89e48ede125470c5b4eb2f20143be3072c75c4`
- Signing cert SHA-256: `9d09b2001be0dde93ea0444c536b72270fab3eb1a2fccfd56e1a3c46cc0d7af1` (matches `v28`/`v29`/`v30` — installs directly over `v30`).

### Binary verification
- Confirmed present in `lib/arm64-v8a/libyuzu-android.so`:
  - `PowerVR present push pad active: range={} maxPushConstantsSize={} shader=vulkan_present_padded.vert`
  - `PowerVR present push pad skipped: swapchain_fix={} maxPushConstantsSize={}`
  - `PowerVR quirk: EDS1 cap={}, format canonicalization={}, swapchain fix={}`
  - `PowerVR quirk: EDS1 feature re-enabled`
- Confirmed absent: `PowerVR diag v12`, `bc7hash`, `v18 vtxdump`, `v21 state`, `tiling=linear`, `VK_LAYER_LUNARG_gfxreconstruct`, `v27 viewport0`.

## Test protocol (pending on Pixel 11 Pro XL)

1. Install `eden-powervr-v31-e6bedee.apk` over `v30`.
2. **Hades:** launch to title + short gameplay check — confirm diagonal/vertical smear stays gone with `OPTIMAL` BCn tiling, and compare load/transition stutters vs `v30`.
3. **The Battle Cats Unite!:** regression check — confirm clean live presentation and playable round.
4. For lowest stutter, also turn off `Miscellaneous.flush_line`, `Debugging.gpu_log_shader_dumps`, and `Renderer.debug`, and set `Debugging.gpu_log_level` off/minimal.
5. Check `eden_log.txt` for `PowerVR present push pad active: range=144 maxPushConstantsSize=256 shader=vulkan_present_padded.vert` (at `Info` level).

## Patch

- [`patches/powervr-patch-v31.diff`](../patches/powervr-patch-v31.diff) — clean cumulative patch vs `e6bedee` (verified with `git apply --reverse --check`).
