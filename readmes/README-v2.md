# Eden PowerVR test build v2 (Pixel 11 Pro XL)

Unofficial test build, Eden commit 40895a4a1eb4e494d1cf258e23b6272265e99cde.
APK: eden-powervr-test-40895a4-v2.apk (50 MB, arm64-v8a, debug-signed,
package dev.eden.eden_emulator.relWithDebInfo — installs over v1,
settings/keys/saves in that package carry over; nightly untouched).
No Nintendo keys, firmware, or games included. Fix unproven until tested.

## v1 result / why v2 exists

v1 (FIFO present, RGBA swapchain surface + matching view, no
mutable-format, EDS capped at EDS1, no VertexInputDynamicState,
PowerVR vendor 0x1010 only) fixed The Battle Cats Unite! — the tester
comfortably completed a round. Hades then showed 59.9 FPS with
diagonal smearing / vertical streak columns on the right-side art,
playable but freezing, confirmed with 2 ROMs.

## v2 change (only difference from v1)

Disable ALL ExtendedDynamicState for PowerVR (EDS1+EDS2+EDS3 off),
instead of capping at EDS1. Everything else identical to v1.
Reasoning: present/blit pass uses no dynamic state, so smearing is
likely in game rendering where EDS1 dynamic viewport/scissor/etc.
are used; the issue #398 bisect pointed at the EDS refactor.
ClearAttachments workaround was NOT added — present-pass clear only
clears background before the quad, evidence did not point there, and
changing two things would confound the test.

## Test checklist

Same settings first (Vulkan, NCE, 1x, handheld):
1. Hades: title screen — is Zagreus art clean, no diagonal smear /
   vertical streaks? Screenshot either way.
2. Hades gameplay 10+ min: freezes? FPS/audio? Heat?
3. Battle Cats Unite regression: still correct live picture,
   complete a round?
4. Second ROM that smeared in v1: retest same scene.
5. If still broken: send screenshot + eden_log.txt from
   Android/data/dev.eden.eden_emulator.relWithDebInfo/files/
   plus exact settings, and whether pause snapshot is clean.

## Known limits

PowerVR closed driver, no Turnip. Light/medium games realistic.
Disabling EDS may cost some performance (more pipeline rebuilds).
Debug-signed RelWithDebInfo, arm64 only, not official Eden.
