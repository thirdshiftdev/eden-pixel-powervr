Read HANDOFF.md and ITERATIONS.md in this packet first, in full, before writing any code.

Context: Eden (Switch emulator) on Google Pixel 11 Pro XL, PowerVR GPU. Base commit 40895a4a1eb4e494d1cf258e23b6272265e99cde. v1 patch fixed The Battle Cats Unite (protect that regression). Hades title art still smears diagonally; v21 NDC-as-color proved generic varying interpolation breaks on the bottom-right triangle, not UV/texture. v22 tests negative-height viewport; screenshot verdict may still be pending, do not assume it.

Rules:
1. Do not repeat anything in the ruled-out ledger without new evidence. 22 variants already tested on real hardware.
2. First reply: diagnosis plan only, no patch. Rank hypotheses against the v21/v22 evidence, name the one decisive test for each, and say what result would kill each hypothesis.
3. One variable at a time. Any shader/SPIR-V change requires the owner to clear Hades shader cache before testing, or the result is invalid.
4. You have no Pixel PowerVR device. The owner tests APKs and returns screenshots + eden_log.txt. Every build you propose must ship with: what changed, exact test steps, what clean vs unchanged looks like, and Battle Cats regression check.
5. No Nintendo keys, firmware, ROMs, or saves in any repo or build. Do not add any.
6. Split clean fixes (v1 PowerVR quirk, format51 fixes, EDS feature fix) from diagnostics. Diagnostic visualization/logging must never merge upstream.
7. Do not claim Hades fixed from a title screenshot alone. Require gameplay plus Battle Cats regression.

Start by cloning Eden upstream at the base commit, applying patches/powervr-patch-v22-diag.diff, and confirming you can build assembleMainlineRelWithDebInfo. Then give me the diagnosis plan.
