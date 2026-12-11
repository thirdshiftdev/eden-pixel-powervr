# Eden PowerVR variant 6

Fix candidate, unproven until Hades test. Keeps v1 presentation fix, EDS1 cap, v4 A8B8G8R8 alternatives, v5 diagnostic logging (tag now `PowerVR diag v6`).

## Change vs v5
PowerVR format spelling unified: A8B8G8R8_*_PACK32 maps to R8G8B8A8_* in MaxwellToVK::SurfaceFormat for every usage, plus ASTC storage view, storage image view, view-format list and null view. Previously mapping only happened in GetSupportedFormat when usage included storage+attachment, so BC7-transcoded art images/views stayed format 51 (A8B8G8R8_UNORM_PACK32, no storage feature on PowerVR) while framebuffer images were format 37 and storage views were created as 51 against 37 images. Validation flagged storage image view format 51 missing VK_FORMAT_FEATURE_STORAGE_IMAGE_BIT.

## Install
Install `eden-powervr-test-40895a4-v6.apk` over v5. Same package, settings/saves carry over.

## Test
1. Graphics debugging can stay ON for first run so validation comparison is direct, or OFF for normal speed; note which.
2. Hades same settings: title art clean/changed/identical, screenshot.
3. Play 10+ min if possible: freezes (during play vs exit), FPS, heat.
4. Close Eden, send eden_log.txt before launching another game. Check: diag v6 view host_format should now be 37 not 51 for BC7 art; storage-view VUID should be gone.
5. Battle Cats regression round after sending Hades log.
6. Second smeared ROM same scene.

## Known separate issue in v5 log
EDS validation errors (vkCmdSetCullMode etc, feature not enabled): user dyna_state=Disabled clears extendedDynamicState feature in GetSuitability, PowerVR EDS1 override in constructor does not re-enable it, extension bool stays true so renderer issues EDS commands. Patch-induced inconsistency, but v2 all-EDS-off static mode smeared identically, so not ranked as smear cause. Fix next if v6 fails or as cleanup.
