# Eden PowerVR variant 10

Fix candidate, unproven until Hades test. Keeps v1 presentation fix, EDS1 cap + v8 feature re-enable (08971 zero), v4 alternatives, v6/v7 format unification (02275 zero), v9 plain converted-BCn images, diagnostic logging retagged `PowerVR diag v10`. V9 Hades smear identical (screenshot FPS 44.9, diag v9, mutable_format=skipped x9, BC7 usage_img=7, validation zero), so mutable-format/storage usage ruled out.

## Investigation

Symptom geometry: diagonal boundary is a quad triangle edge; above it art (head) clean, below it V stuck at the diagonal edge row, vertical streak columns. Menu/logo clean. That is sampled-image corruption on the large converted BC7 art (1848x1512 / 2048x2048, levels=1, host RGBA8), not decode pitch (CPU decode, strides sane) and not mip/LOD (single level, sampler aniso=1, max_lod=0 in diag). Remaining texture-path variable not yet isolated: image tiling. Every texture-cache image is created VK_IMAGE_TILING_OPTIMAL, i.e. PowerVR proprietary TBDR layout; a driver bug in optimal-tiling sampling of large RGBA8 would corrupt exactly the sampled art while framebuffers/menu paths stay clean.

## Change vs v9: linear tiling for converted BCn

In `MakeImage` (`vk_texture_cache.cpp`): on PowerVR, converted BCn images (guest BCn, BCn not natively supported) now use VK_IMAGE_TILING_LINEAR instead of OPTIMAL. These images are sampled-only (usage 7: transfer src/dst + sampled), no storage/attachment, so linear tiling is legal if the format supports sampled+transfer in linear features; validation will flag it in log if not. Bounded diag log `PowerVR diag v10 bcn image: ... tiling=linear` for large BCn images. Risk: linear sampled images may be slower, and any blit/copy path needing optimal-only features would show validation errors; Battle Cats regression covers common case.

Honest caveat: diagonal triangle-edge geometry could also be derivative/interpolation related; if smear persists with linear tiling, texture layout is ruled out and next candidates are sampler derivative/mipmap-mode forcing, vertex-input limits (16 < 32 warning), and shader textureGrad handling.

## Install
Install `eden-powervr-test-40895a4-v10.apk` over v9. Same package `dev.eden.eden_emulator.relWithDebInfo`, settings/saves carry over. BCn Texture Patching OFF, Disable Buffer Reorder OFF.

## Test
1. Graphics debugging ON.
2. Hades same settings: title art clean/changed/identical, screenshot.
3. Play 10+ min if possible: freezes (during play vs exit), FPS, heat. Note FPS vs v9 44.9, linear tiling may cost performance.
4. Close Eden, send eden_log.txt before launching another game. Check: `PowerVR diag v10`, `bcn image ... tiling=linear` lines, any new validation errors about linear tiling/format features, 08971/02275 stay 0.
5. Battle Cats regression round after sending Hades log.
6. Second smeared ROM same scene.

No Nintendo keys, firmware, or games included. Nothing submitted upstream.
