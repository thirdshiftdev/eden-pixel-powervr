# Eden PowerVR v32 — Pure upstream patch series on `8bc56280e7` (pending phone test)

Base: upstream Eden `8bc56280e7287cc887479d5a2821858e279c67d8` (Dec 22, 2026 — 19 commits ahead of `e6bedeeef9`, including C++20 Named Modules ports, occlusion-query order fix `#4736`, Android drawer fix `#4926`, and translations).

## Changes (`v31` → `v32`)

- Rebased onto upstream `master` (`8bc56280e7`).
- Built directly from the **4 toggle-free upstream PR patches** (`upstream-prs/0001`–`0004`):
  - **13 files, +216/−33 (27 KB cumulative diff)** — zero `settings.h` edits, zero Android UI toggles, zero diagnostics, zero `LINEAR` tiling overrides.
  - All behavior changes are strictly gated on `Device::IsPowerVR()` (`properties.properties.vendorID == 0x1010`).
  - Only rebase adjustment needed: 1-line `#include` → `import common.frontend;` context update in `window_adapt_pass.cpp` (`0004`).

## Build

- Full C++20 Named Modules native build (`ninja -j4` → `NINJA_RC=0`) + Gradle package (`./gradlew assembleMainlineRelWithDebInfo --no-daemon`, `BUILD SUCCESSFUL in 1m 11s`)
- APK: `eden-powervr-v32-8bc5628.apk` (`52,332,279` bytes, `versionCode=34662305`, `versionName=0b0251e-relWithDebInfo`)
- SHA-256: `36f108faa2d189eceea8987168ef2f1b631bcc18ecf223981817d36c6a7c5e70`
- Signing cert DN: `C=US, O=Android, CN=Android Debug`
- Signing cert SHA-256: `9d09b2001be0dde93ea0444c536b72270fab3eb1a2fccfd56e1a3c46cc0d7af1` (matches `v28`–`v31` — installs directly over `v31`).

### Binary verification
- Confirmed present in `lib/arm64-v8a/libyuzu-android.so`:
  - `PowerVR present push pad active: range={} maxPushConstantsSize={} shader=vulkan_present_padded.vert`
  - `PowerVR present push pad skipped: maxPushConstantsSize={}`
  - `PowerVR quirk: EDS1 feature re-enabled`
- Confirmed absent: all `v12`–`v27` diagnostic strings, `tiling=linear`, `VK_LAYER_LUNARG_gfxreconstruct`, and all `gpu_profile_*` toggle keys.

## Test protocol (pending)

1. **Pixel 11 Pro XL:** install over `v31`; verify **Hades** title + gameplay (clean, no smear) and **The Battle Cats Unite!** regression check.
2. **Optional Samsung regression test:** install on Samsung Galaxy (Adreno/Xclipse) to confirm PowerVR quirks stay inactive and rendering matches stock Eden.

## Patches

- [`patches/powervr-patch-v32.diff`](../patches/powervr-patch-v32.diff) — cumulative diff vs `8bc56280e7` (27 KB)
- [`upstream-prs/`](../upstream-prs/UPSTREAM_PRS.md) — split 4-patch `git format-patch` series ready for upstream PRs
