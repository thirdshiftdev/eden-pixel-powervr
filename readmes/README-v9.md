# Eden PowerVR variant 9

Fix candidate, unproven until Hades test. Keeps v1 presentation fix, EDS1 cap + v8 feature re-enable (08971 zero), v4 alternatives, v6/v7 format unification (02275 zero), diagnostic logging retagged `PowerVR diag v9`. V8 Hades smear still same; Battle Cats v8 regression clean, no glitch/freeze, validation zero.

## Investigation

BC7 path is not compute: `gpu_unswizzle_enabled: false` in log, BCn decode is CPU (`decode_bc.cpp`), then buffer-to-image upload. No BC7 dispatch/barrier to fix. Diag: guest30 BC7 2048x2048 and 1848x1512, host37, view usage_req=7 but usage_img=15 — image carries STORAGE usage the view never asks for. Source: BC7 tuple usage is 0 in `maxwell_to_vk.cpp`, but `MakeImage` sees view_formats.size() > 1 (view-compatible format list) and adds MUTABLE_FORMAT + EXTENDED_USAGE, plus STORAGE usage because a view format supports it. So every converted BCn texture on PowerVR is a mutable-format storage image, though it is only ever sampled as plain RGBA8. Mutable-format sampling is a known driver-bug surface on TBDR parts; smear pattern (vertical streaks below a diagonal, V stuck at edge row) fits sampled-image corruption, not decode pitch (CPU decode sizes/strides sane, menu art from same path clean).

## Change vs v8: plain images for converted BCn

In `MakeImage` (`vk_texture_cache.cpp`): on PowerVR, when guest format is BCn and BCn is not natively supported, skip mutable-format/extended-usage/format-list and the storage-usage addition. Image stays transfer+sampled RGBA8, usage 7. Bounded diag log `PowerVR diag v9 bcn image: ... mutable_format=skipped` for large BCn images, with view_formats count. Risk: a game that reinterprets a BCn texture through a different-format view would lose that path; validation/log will show it. Battle Cats regression covers the common case.

Honest caveat: if smear persists, next candidates are sampler/derivative behavior on large textures, linear tiling for converted BCn, and vertex-input limits (16 < 32 warning).

## Install
Install `eden-powervr-test-40895a4-v9.apk` over v8. Same package `dev.eden.eden_emulator.relWithDebInfo`, settings/saves carry over. BCn Texture Patching OFF, Disable Buffer Reorder OFF.

## Test
1. Graphics debugging ON.
2. Hades same settings: title art clean/changed/identical, screenshot.
3. Play 10+ min if possible: freezes (during play vs exit), FPS, heat.
4. Close Eden, send eden_log.txt before launching another game. Check: `PowerVR diag v9`, `bcn image ... mutable_format=skipped` lines, BC7 view usage_img should now be 7 not 15, 08971/02275 stay 0.
5. Battle Cats regression round after sending Hades log.
6. Second smeared ROM same scene.

No Nintendo keys, firmware, or games included. Nothing submitted upstream.
