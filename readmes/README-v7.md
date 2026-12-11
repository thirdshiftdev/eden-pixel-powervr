# Eden PowerVR variant 7

Fix candidate, unproven until Hades test. Keeps v1 presentation fix, EDS1 cap, v4 A8B8G8R8 alternatives, v6 format unification, diagnostic logging (tag now `PowerVR diag v7`). V6 Hades smear was unchanged; Disable Buffer Reorder ON in v6 also no change (log confirms `disable_buffer_reorder: true`), buffer reorder ruled out.

## Change vs v6: complete the format unification in present/capture paths
V6 log still had storage-view VUID 02275 x10, format A8B8G8R8_UNORM_PACK32 (51) with storage usage, even though texture-cache views were all host_format 37. Remaining format-51 creation paths found:
- `present/layer.cpp` raw framebuffer images: `GetFormat()` returned format 51 for Rgba8888/Rgbx8888. `CreateWrappedImage` creates images with STORAGE usage and `CreateWrappedImageView` sets no view-usage restriction, so views inherit storage usage -> VUID 02275. Now returns R8G8B8A8_UNORM on PowerVR.
- `renderer_vulkan.cpp` applet capture: `CaptureFormat` was format 51, same wrapped-image storage inheritance. Now device-dependent, R8G8B8A8 on PowerVR.
- `present/util.cpp` `CreateWrappedImageView`: safety net remaps format 51 to R8G8B8A8 on PowerVR and logs `PowerVR diag v7 wrapped view format51 remapped` if any caller still passes 51, so a remaining caller is identifiable in log.

Checked and not format-51 storage paths: present manager storage view uses swapchain surface format (37 since v1), blit screen uses B8G8R8A8, FSR/SGSR/FXAA/SMAA/post-process use float/R8 formats, texture-cache storage views already unified in v6. Screenshot RenderToBuffer uses B8G8R8A8 (44) with wrapped storage usage, screenshot-only path, left alone.

Honest expectation: this should zero the 02275 validation errors. Whether it fixes Hades smear is unproven; raw layer is only used when display acceleration misses and capture is applet layer, so smear may persist, in which case next candidates are EDS feature enablement bug (dynamic-state commands issued without feature enabled, validation 08971) and BC7 transcode/upload pitch. Buffer reorder is ruled out.

## Install
Install `eden-powervr-test-40895a4-v7.apk` over v6. Same package `dev.eden.eden_emulator.relWithDebInfo`, settings/saves carry over. Turn Disable Buffer Reorder back OFF (ruled out, costs performance).

## Test
1. Graphics debugging ON.
2. Hades same settings: title art clean/changed/identical, screenshot.
3. Play 10+ min if possible: freezes (during play vs exit), FPS, heat.
4. Close Eden, send eden_log.txt before launching another game. Check: `PowerVR diag v7`, storage-view VUID 02275 count should be 0, any `wrapped view format51 remapped` lines.
5. Battle Cats regression round after sending Hades log.
6. Second smeared ROM same scene.

No Nintendo keys, firmware, or games included. Nothing submitted upstream.
