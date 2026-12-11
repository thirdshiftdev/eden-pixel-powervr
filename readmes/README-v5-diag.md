# Eden PowerVR diagnostic v5

Diagnostic build, not a new fix. Rendering behavior matches v4 (v1 presentation fix + EDS1 cap + A8B8G8R8 format alternatives). Added bounded `PowerVR diag v5` logging only. Hades smear is expected to reproduce; the log is the deliverable.

## Install
Install `eden-powervr-test-40895a4-v5-diag.apk` over v4. Same package `dev.eden.eden_emulator.relWithDebInfo`, settings/saves carry over.

## Exact test
1. In Eden Settings, turn ON **Graphics debugging** (Renderer > Graphics debugging). This enables VK_EXT_debug_utils messenger + bundled `libVkLayer_khronos_validation.so` (24 MB, arm64, already inside APK). Expect slow performance; that is normal for validation.
2. Launch Hades, same settings as v4 otherwise. Get to smeared title screen, wait 15 seconds.
3. Play 2-3 minutes if it lets you, note freeze timing (during play vs exit).
4. Screenshot title screen.
5. Close Eden completely.
6. Send `eden_log.txt` from `Android/data/dev.eden.eden_emulator.relWithDebInfo/files/log/` (share via Eden Settings share-log, or Material Files). Send before launching another game; log rotates.
7. Also send `eden_gpu.log` from same folder if present.
8. Battle Cats quick regression round, note result. (Separate log not needed unless it breaks; if you run it after Hades it overwrites Hades log, so send Hades log first.)

## What log now contains
Search tag: `PowerVR diag v5`
- image: large (>=512px) guest format, type, size, levels, layers, samples, pitch, block, layer stride, tile spacing, sparse, GPU address (max 200)
- view: guest/host format, type, size, base level/layer, levels/layers, swizzle, identity, requested/image/clamped usage, attachable/storage (max 200)
- sampler: anisotropy, default anisotropy, guest aniso power, wrap modes, mag/min/mipmap filters, LOD bias/min/max, reduction, depth compare, sRGB conversion (max 100)
- framebuffer: render area, color count/formats, depth format, samples, layers, rescaled, resolve flags, attachments (max 100)
- plus v4 lines: swapchain extent/format/present/transform, format emulation, unsupported Format 44 enumeration
- plus validation layer messages via debug utils callback if Graphics debugging on

## Validation limits
- Khronos validation layer IS bundled in this APK, so core validation + debug utils should run on Pixel. Sync validation / GPU-assisted validation are NOT enabled by Eden settings; enabling them needs layer settings injection (vk_layer_settings.txt / VK_LAYER_SETTINGS_PATH) not wired in Android app, and GPU-assisted is very slow / can change timing. This build does not enable them.
- Validation catches API misuse (bad usage flags, layout, sync hazards it can see), not closed PowerVR driver rendering bugs. Clean validation + smeared art still points to driver/texture path; validation errors give precise first fault.
- Graphics debugging may itself change performance/timing and could mask or worsen freeze. Note in report whether smear/freeze matched v4.

## Known ruled out
Cache, docked, resolution, all-EDS-off, border color off, GPU accuracy High, async GPU off, ASTC CPU, A8B8G8R8 mapping (v4). Format 44 unsupported only in enumeration burst, no in-game repeat in v4 log.
