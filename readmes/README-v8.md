# Eden PowerVR variant 8

Fix candidate, unproven until Hades test. Keeps v1 presentation fix, EDS1 cap, v4 A8B8G8R8 alternatives, v6/v7 format unification (02275 zero in v7), diagnostic logging retagged `PowerVR diag v8`. V7 Hades smear still same. Also ruled out since: BCn Texture Patching ON in v7, smear same (log `eden_log__8__2_lr29.txt` confirms `patch_old_qcom_drivers: true`); turn it back OFF, Adreno-specific.

## Change vs v7: actually enable the EDS1 feature

Root cause of the remaining validation errors: user setting `Renderer.dyna_state: Disabled`. In `GetSuitability`, `RemoveUnsuitableExtensions` sets `extensions.extended_dynamic_state = true` from the driver feature, then the user-disabled branch clears `features.extended_dynamic_state.extendedDynamicState = false` but never clears the extension bool. Our PowerVR override forces EDS1 in the constructor switch but never re-enabled the feature. Result: renderer checks the extension bool, creates pipelines expecting dynamic state, and issues `vkCmdSetCullMode/Depth*/Stencil*/PrimitiveTopology/BindVertexBuffers2` with the feature disabled and apiVersion < 1.3 — VUID 08971 x100 in v7 log. Driver behavior then is undefined; it may ignore those commands and use pipeline defaults.

V8: in the EDS1 case, on PowerVR with the extension present, set `features.extended_dynamic_state.extendedDynamicState = true` before device creation, and log `PowerVR quirk v8: EDS1 feature re-enabled`. Extension name was never removed in the EDS1 path, feature struct is in the device-create chain, so this genuinely enables it. Expected: 08971 count goes to 0.

Why this differs from v2: v2 forced Disabled, which removed extension + feature, so pipelines baked static state — smear identical. Current v3-v7 state is a third, broken state: dynamic pipelines + commands issued but feature off. V8 is the first build where dynamic-state commands are legal and actually honored. Honest caveat: since correct static state (v2) smeared identically, dynamic-state values alone are probably not the smear cause; this fixes a real bug and eliminates a whole class, and pipeline creation differing (dynamic vs static) can still matter on a TBDR driver. If smear persists, next candidate is BC7 transcode/block-linear unswizzle compute path (`maxwell_to_vk.cpp` transcode, `vk_texture_cache.cpp` BCn handling, `block_linear_unswizzle` shaders) for the 2048x2048 BC7 art — distinct from the BCn patching toggle just ruled out.

## Install
Install `eden-powervr-test-40895a4-v8.apk` over v7. Same package `dev.eden.eden_emulator.relWithDebInfo`, settings/saves carry over. BCn Texture Patching OFF, Disable Buffer Reorder OFF.

## Test
1. Graphics debugging ON.
2. Hades same settings: title art clean/changed/identical, screenshot.
3. Play 10+ min if possible: freezes (during play vs exit), FPS, heat.
4. Close Eden, send eden_log.txt before launching another game. Check: `PowerVR diag v8`, `EDS1 feature re-enabled` line, VUID 08971 count should be 0, 02275 stays 0.
5. Battle Cats regression round after sending Hades log.
6. Second smeared ROM same scene.

No Nintendo keys, firmware, or games included. Nothing submitted upstream.
