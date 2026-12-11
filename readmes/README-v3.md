# Eden PowerVR test APK v3 (40895a4)

Install over v1/v2. Same package `dev.eden.eden_emulator.relWithDebInfo`, settings/saves carry over.
No Nintendo keys, firmware, or games included.

## What changed
- v3 = v1 baseline (FIFO present, RGBA swapchain + matching view, no mutable-format,
  EDS capped at EDS1, no VertexInputDynamicState) PLUS one new variable:
  `VK_EXT_custom_border_color` and `VK_EXT_border_color_swizzle` disabled on PowerVR.
- V2 disabling ALL ExtendedDynamicState changed nothing in Hades, so EDS restored to
  EDS1 cap for performance; EDS is not the smear cause.
- Extra diagnostic log line: `PowerVR swapchain v3: extent=... surface_format=...`
  plus `PowerVR quirk v3: disabling VK_EXT_custom_border_color...` in eden_log.txt.
- Why border color: Hades menu/logo clean, Zagreus art smeared into vertical
  edge-pixel streaks, pause snapshot also smeared, docked = handheld, cache cleared,
  2 ROMs. That points at game rendering / sampler clamp-border handling, not live
  presentation. Custom border color was touched by the bisected regression refactor.

## Test checklist
Same settings first (Vulkan, NCE, 1x, handheld):
1. Hades title screen: art clean, changed, or identical smear? Screenshot either way.
2. Hades 10+ min: freezes, FPS, heat.
3. Battle Cats Unite regression round: live picture still correct?
4. Second smeared ROM, same scene.
5. If still smeared, send `eden_log.txt` from
   `Android/data/dev.eden.eden_emulator.relWithDebInfo/files/`
   plus exact settings: resolution, GPU accuracy, ASTC decoding mode,
   anisotropic filtering, scaling filter. Look for `Format=` unsupported-format
   errors and the `PowerVR swapchain v3` line.

Next candidates if v3 fails: texture format alternatives for A8B8G8R8/BGRA
(issue #398 formats 44/51/52/55/56), ASTC decode path, anisotropic/mip sampler
handling, conditional rendering, framebuffer tiling. Log decides.
