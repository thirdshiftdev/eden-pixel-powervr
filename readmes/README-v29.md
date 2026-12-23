# Eden PowerVR v29 — Padded push range/data only (incomplete)

Base: upstream Eden `e6bedeeef9934bb639294124d77bb8c50a64b37e`, on top of v28.

## Change (v28 → v29)

- `present_push_constants.h`: added `PresentPushConstantsPadded` (128 + 16 = 144 bytes).
- `window_adapt_pass.{h,cpp}`: when the PowerVR swapchain fix toggle is enabled and `maxPushConstantsSize >= 144`, set the pipeline layout push range to 144 bytes and pushed `PresentPushConstantsPadded`. Left `vulkan_present.vert` unchanged at 128 bytes.

## Build (this workspace)

- Full Gradle build (`./gradlew assembleMainlineRelWithDebInfo --no-daemon`)
- APK: `eden-powervr-v29-e6bedee.apk` (`52,124,003` bytes, `versionCode=34645512`, `versionName=e6bedee-relWithDebInfo`)
- SHA-256: `3ef2f84581f3ba8f8d630de8816a8c2635707805a4315285850ad5cbf7e0eda6`
- Signing cert SHA-256: `9d09b2001be0dde93ea0444c536b72270fab3eb1a2fccfd56e1a3c46cc0d7af1`

*(Note: an earlier repackaged build in the v29 handoff packet had SHA-256 `7a2b6da799b55a01cfea5ebce5dc0775e67f2734e6e94dde245c6378951d94fb`.)*

## Phone test result (Pixel 11 Pro XL)

- **The Battle Cats Unite!:** clean (no regression).
- **Hades title screen:** **still smeared** — padding only the pipeline layout range and `vkCmdPushConstants` call was not enough because the SPIR-V `PushConstants` block in `vulkan_present.vert` remained 128 bytes. Fixed in [v30](README-v30.md).

## Patches

- [`patches/powervr-patch-v29.diff`](../patches/powervr-patch-v29.diff) — cumulative vs `e6bedee`
- [`patches/powervr-patch-v29-incremental.diff`](../patches/powervr-patch-v29-incremental.diff) — v28 → v29
