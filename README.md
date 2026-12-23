# Eden Pixel PowerVR

Unofficial PowerVR compatibility patches for running the [Eden](https://eden-emu.dev/) Switch emulator on Google Pixel (Tensor / PowerVR) devices.

> **Disclaimer:** Not an official Eden release. Patch `v30` still carries diagnostic code from earlier debugging iterations (`v12`–`v27`) and a leftover `v10` workaround — see [What's needed vs. redundant](#whats-needed-vs-redundant) below. No Nintendo keys, firmware, games, saves, game-art screenshots, or personal data are included in this repo.

---

## Status at a Glance

| Item | Status |
|---|---|
| **Device tested** | Google Pixel 11 Pro XL (`Tensor G6`, 12 GB RAM) |
| **GPU / Driver** | PowerVR C-Series `CXTP-48-1536 MC1` (`0x1010:0x70061042`), Vulkan driver `1.677.310` (`26.1@6967606`), API `1.4.344`, Android API 37 |
| **Base Eden commit** | `e6bedeeef9934bb639294124d77bb8c50a64b37e` (`v1`–`v22` used `40895a4a`) |
| **The Battle Cats Unite!** | **Working** — live swapchain speckling fixed in `v1`; clean in `v30` |
| **Hades** | **Title screen smear FIXED in `v30`** — crisp art, logo & menu at **59.7 FPS**, no crash reported |
| **Latest tested patch** | [`patches/powervr-patch-v30.diff`](patches/powervr-patch-v30.diff) (incremental `v29 → v30`: [`patches/powervr-patch-v30-incremental.diff`](patches/powervr-patch-v30-incremental.diff)) |

---

## What Was Broken (and How It Was Fixed)

### 1. Live Presentation Speckling (`v1` — Battle Cats Unite!)
On stock PowerVR drivers, Eden's default `B8G8R8A8` swapchain surface with a `R8G8B8A8` view via `VK_KHR_swapchain_mutable_format` corrupted live presentation (black screen with colored speckles, even though audio and pause snapshots were fine).
- **Fix (PowerVR `vendorID == 0x1010` only):** disable `VK_KHR_swapchain_mutable_format`, prefer `R8G8B8A8_UNORM` with matching `image_view_format`, and force `VK_PRESENT_MODE_FIFO_KHR`.

### 2. Diagonal / Vertical Smear (`v30` — Hades)
Initially suspected to be a guest BC7/viewport/interpolation bug, frame capture and minimal Vulkan repro proved that both the **guest art texture** and the **guest framebuffer** were completely clean. The smear was introduced by Eden's own **host presentation composite draw** (`vulkan_present.vert`).

- **Root cause:** Under Eden's 37-extension/feature Vulkan device bundle on PowerVR, the driver drops the **last float** (`vertices[3].tex_coord.y`, offset `124`) of the **128-byte** `PushConstants` block in `vulkan_present.vert`. That collapses triangle 2's UVs so every pixel below the BL→TR diagonal samples row `0`.
- **Minimal repro proof matrix:**

  | Repro config | Push block | Result |
  |---|---|---|
  | Default Vulkan device + exact composite | 128 B (triangle strip) | Clean |
  | Eden 37-ext device bundle + exact composite | 128 B (triangle strip) | **Exact diagonal smear** |
  | Eden bundle + triangle list | 128 B (triangle list) | Still smeared |
  | Eden bundle + vertex buffer | 64 B | **Clean** |
  | Eden bundle + `comp_pad16.vert` (`vec4 pad;`) | **144 B** | **Clean** |

- **Why `v29` failed and `v30` worked:** `v29` padded only the Vulkan pipeline layout range and `vkCmdPushConstants` call to 144 bytes, leaving `vulkan_present.vert` at 128 bytes. `v30` adds `src/video_core/host_shaders/vulkan_present_padded.vert` with `vec4 pad;` inside the **SPIR-V** `PushConstants` block (offset `128`, total `144` bytes) and binds it whenever `UsePowerVRSwapchainFix() && maxPushConstantsSize >= 144`.

### 3. Validation / Spec Fixes (`v4`–`v8`)
- **Format 51 canonicalization:** PowerVR lacks `STORAGE`/attachment support on `VK_FORMAT_A8B8G8R8_*_PACK32` (format 51). Remapping to layout-identical `VK_FORMAT_R8G8B8A8_*` in `MaxwellToVK::SurfaceFormat`, present layers, capture images, and texture-cache views cleared `VUID-02275`.
- **EDS1 feature mismatch:** When Extended Dynamic State was set to `Disabled`, Eden cleared the `extendedDynamicState` feature bit while leaving the extension enabled (`VUID-08971`). Capping at EDS1 and re-enabling the feature bit on PowerVR keeps dynamic state legal.

---

## What's Needed vs. Redundant

Only four fixes are actually required going forward. The rest in `v30` is diagnostic scaffolding and one superseded experiment:

| Component | Verdict | Notes |
|---|---|---|
| `v1` swapchain fix (`vk_swapchain.cpp`, `vulkan_device.h`) | **Keep** | Fixes live presentation speckling |
| `R8G8B8A8` format canonicalization (`maxwell_to_vk.cpp`, `layer.cpp`, `renderer_vulkan.cpp`, `vk_texture_cache.cpp`) | **Keep** | Fixes unsupported `A8B8G8R8` storage/attachment usage |
| EDS1 cap + feature re-enable (`vulkan_device.cpp`) | **Keep** | Fixes `VUID-08971` extension/feature mismatch |
| `v30` padded present shader (`vulkan_present_padded.vert`, `window_adapt_pass.cpp`) | **Keep** | Fixes the diagonal/vertical presentation smear |
| `VK_IMAGE_TILING_LINEAR` on converted BCn (`vk_texture_cache.cpp`) | **Redundant** | Leftover from `v10`; hurts TBDR texture cache locality/bandwidth (planned revert in `v31`) |
| `v12`–`v27` diagnostics & experiment toggles (`bc7hash`, `v12` log spam, `v18` vertex dump, `v21` NDC viz, `v22/v27` viewport flip, `v24` quad subdivide, `v26` capture hooks) | **Redundant** | Investigative only; `bc7hash` runs synchronous byte-by-byte CPU hashing on up to 50 large BC7 uploads |

---

## Caveats & Performance Tips

- **Scaling filter:** Use **Nearest Neighbor** (or Bilinear/non-Area) for now. `present_area.frag` also declares a 128-byte `PushConstants` block and hasn't been padded yet.
- **Reducing stutters on-device:** Turn off `Miscellaneous.flush_line`, `Debugging.gpu_log_shader_dumps`, `Renderer.debug`, and set `Debugging.gpu_log_level` to off/minimal once you're done collecting logs. Shader compilation stutters settle as shaders cache.
- **Log note:** `v30`'s log recorded a `Userspace PANIC! result=0x1a80a (2010-0212)` inside `NvSwapchain::QueuePresentKHR` → `android::BpBinder::transact` → `android::IPCThreadState::getNativeHandle` → `nn::diag::detail::Abort`, likely on game exit/teardown; no crash occurred during testing.

---

## Repository Layout

```text
├── README.md                              # Overview, root cause, status
├── ITERATIONS.md                          # Full v1–v30 experiment & verdict table
├── ANTIGRAVITY_PROMPT.md                  # Historical handoff prompt (v22 era)
├── patches/
│   ├── powervr-patch-v30.diff             # Cumulative patch vs e6bedee (tested)
│   ├── powervr-patch-v30-incremental.diff # Minimal v29 → v30 shader-padding diff
│   ├── powervr-patch-v29.diff             # Cumulative v29 vs e6bedee
│   ├── powervr-patch-v29-incremental.diff # v28 → v29 diff
│   └── v01-powervr-patch.diff … v22       # Historical diffs vs 40895a4a
└── readmes/
    ├── README-v30.md                      # v30 build, SHA-256 & verification notes
    ├── README-v29.md                      # v29 notes (incomplete fix)
    └── README-v01.md … README-v22-diag.md # Historical per-version notes
```

## Applying & Building

```bash
# Check out Eden at the matching base commit
git checkout e6bedeeef9934bb639294124d77bb8c50a64b37e

# Apply the tested v30 cumulative patch
git apply /path/to/eden-pixel-powervr/patches/powervr-patch-v30.diff

# Build Android APK (JDK 17, Android SDK 36, NDK 30.0.16248370, CMake 3.31.6, glslang-tools)
cd src/android && ./gradlew assembleMainlineRelWithDebInfo --no-daemon
```

> APKs (~52 MB, `arm64-v8a`, package `dev.eden.eden_emulator.relWithDebInfo`) are excluded by `.gitignore`. `v30` APK SHA-256: `e19a98433fbce029f79407a5a84b79c88bf6428f795860f2ad3a58dfa88bbdc6`.

## Roadmap

- **`v31` (clean build — built, pending phone test):** Stripped `v12`–`v27` diagnostic logging, `bc7hash` CPU hashing, 5 dead UI toggles, and reverted `VK_IMAGE_TILING_LINEAR` + mutable-format skip back to `OPTIMAL` on converted BCn textures (`98 KB → 40 KB`). See [`patches/powervr-patch-v31.diff`](patches/powervr-patch-v31.diff) and [`readmes/README-v31.md`](readmes/README-v31.md).
- **Optional:** Pad `present_area.frag` (or switch `WindowAdaptPass` to a vertex buffer) so the Area scaling filter is also immune.
- **Regression check:** Keep testing Battle Cats Unite! alongside Hades on every new build.
