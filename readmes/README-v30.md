# Eden PowerVR v30 — Padded SPIR-V presentation push constants (**FIX CONFIRMED**)

Base: upstream Eden `e6bedeeef9934bb639294124d77bb8c50a64b37e`, on top of v29.

## Root cause

Under Eden's 37-extension/feature Vulkan device bundle on PowerVR C-Series CXTP-48-1536 MC1 (`vendor=0x1010`, `device=0x70061042`, driver `1.677.310` / `26.1@6967606`, Vulkan API `1.4.344`), the driver drops the last float (`vertices[3].tex_coord.y`, byte offset `124`) of the 128-byte `PresentPushConstants` push-constant block in Eden's host presentation composite shader (`vulkan_present.vert`). That collapses the second triangle's UVs so every pixel below the BL→TR diagonal samples row `0`, producing the diagonal/vertical smear on Hades.

## Change (v29 → v30)

Matching the minimal repro's verified `comp_pad16.vert` shader:

- Added `src/video_core/host_shaders/vulkan_present_padded.vert` — identical to `vulkan_present.vert`, with `vec4 pad;` appended to the `PushConstants` block (SPIR-V offset `128`, total `144` bytes; verified via `glslangValidator` + `spirv-dis` + `spirv-val --target-env spv1.3`).
- Registered `vulkan_present_padded.vert` in `src/video_core/host_shaders/CMakeLists.txt`.
- Updated `src/video_core/renderer_vulkan/present/window_adapt_pass.cpp` to select `VULKAN_PRESENT_PADDED_VERT_SPV` when `pad_push_constants` is active (`UsePowerVRSwapchainFix() && maxPushConstantsSize >= 144`), and bumped the status log to `LOG_WARNING` (`PowerVR v30 present push pad ACTIVE: range=144 maxPushConstantsSize=... shader=vulkan_present_padded.vert`).
- Updated the comment in `src/video_core/renderer_vulkan/present/present_push_constants.h`.

## Build

- Incremental Gradle build (`./gradlew assembleMainlineRelWithDebInfo --no-daemon`, `BUILD SUCCESSFUL in 1m 3s`)
- APK: `eden-powervr-v30-e6bedee.apk` (`52,125,087` bytes, `versionCode=34645605`, `versionName=e6bedee-relWithDebInfo`)
- SHA-256: `e19a98433fbce029f79407a5a84b79c88bf6428f795860f2ad3a58dfa88bbdc6`
- Signing cert SHA-256: `9d09b2001be0dde93ea0444c536b72270fab3eb1a2fccfd56e1a3c46cc0d7af1`

## Phone test result (Pixel 11 Pro XL)

- **Log verification:** `PowerVR v30 present push pad ACTIVE: range=144 maxPushConstantsSize=256 shader=vulkan_present_padded.vert` fired on **both** Battle Cats Unite! and Hades.
- **The Battle Cats Unite!:** clean, no regression (28.7 FPS while compiling shaders).
- **Hades title screen:** **clean — diagonal/vertical smear completely resolved**, crisp logo/character/menu at **59.7 FPS**, no gameplay crash reported.
- **Known caveat:** `src/video_core/host_shaders/present_area.frag` still declares a 128-byte `PushConstants` block (only used when switching the scaling filter to Area instead of Nearest Neighbor).
- **Separate log note:** `Userspace PANIC! result=0x1a80a (2010-0212)` was observed in `eden_log.txt` during `NvSwapchain::QueuePresentKHR` → `android::BpBinder::transact` → `android::IPCThreadState::getNativeHandle` → `nn::diag::detail::Abort`, likely on game close/teardown (device owner confirmed it did not crash during testing).

## Patches

- [`patches/powervr-patch-v30.diff`](../patches/powervr-patch-v30.diff) — cumulative vs `e6bedee` (includes diagnostics + v10 workaround; cleanup planned in v31)
- [`patches/powervr-patch-v30-incremental.diff`](../patches/powervr-patch-v30-incremental.diff) — v29 → v30 (the 4-file shader-padding fix only)
