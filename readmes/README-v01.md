# Eden PowerVR test build (Pixel 11 Pro XL)

Unofficial test build of Eden for the tester's Pixel 11 Pro XL (Tensor G6,
PowerVR C-Series CXTP-48-1536 MC1). Built from Eden commit
40895a4a1eb4e494d1cf258e23b6272265e99cde with a small PowerVR-only
Vulkan quirk patch (see powervr-patch.diff). This is NOT an official
Eden release and the fix is unproven until tested on the phone.

## What the patch changes (PowerVR GPUs only, vendor 0x1010)

- Forces FIFO present mode for the swapchain.
- Prefers an R8G8B8A8_UNORM swapchain surface and matches the image
  view format to the surface format, instead of the usual
  B8G8R8A8 surface with an RGBA view through a mutable-format swapchain.
- Disables VK_KHR_swapchain_mutable_format.
- Caps ExtendedDynamicState at EDS1 (disables EDS2/EDS3) and disables
  VertexInputDynamicState. Eden issue #398 bisected a similar Pixel 10
  PowerVR breakage to the commit that enabled those features.

Community patches named in issue #398 were not applied; this is a
smallest-quirk patch written from the evidence in that issue plus the
observed symptom: 30 FPS with audio, live framebuffer black with
colored speckles, correct snapshot after pausing in
The Battle Cats Unite! on Eden Nightly 34de325f73-master.

## Install

1. Download the APK to the Pixel 11 Pro XL.
2. Open it and allow installing from that app/source if Android asks.
3. It installs alongside the existing Eden Nightly (different package:
   dev.eden.eden_emulator.relWithDebInfo), so your current install,
   settings, keys, firmware, and saves in the nightly are untouched.
   You will need to point this build at your game folder and set up
   your own dumped keys/firmware in this build the same way as before.
   No Nintendo keys, firmware, or games are included.

## Test checklist: The Battle Cats Unite!

Use the same settings as the nightly test first (Vulkan, NCE, 1x
resolution, handheld), then check:

1. Launch the game. Is the live picture correct now, or still black
   with speckles?
2. Pause: does the snapshot still look correct?
3. FPS and audio: still around 30 FPS with working audio?
4. Play 5-10 minutes: any flicker, smearing, freezing, crash, or
   unusual heat?
5. Take a screenshot or short video of the result either way.

## If it still fails

Send back:
- The screenshot/video and exactly what happened.
- eden_log.txt from:
  Android/data/dev.eden.eden_emulator.relWithDebInfo/files/
  (use a file manager; if Android blocks that folder, use Eden's own
  log/share option if present, or connect by USB and copy it).
- The exact graphics settings used.

Next variants if needed: disable all ExtendedDynamicState, or test an
older Eden build (v0.0.4 worked on Pixel 10 per issue #398).

## Known limits

- PowerVR has no Turnip driver; the closed Imagination driver is the
  bottleneck. Light/medium games are the realistic target; heavy games
  may still fail or run poorly regardless of this patch.
- Debug-signed test build (RelWithDebInfo), arm64-v8a only.
- Built locally from source; not affiliated with the Eden project.
