# Eden Pixel PowerVR

Unofficial PowerVR compatibility patches for running the [Eden](https://eden-emu.dev/) Switch emulator on Google Pixel (Tensor / PowerVR) devices.

> **Disclaimer:** Not an official Eden release. `v31` is the clean, verified build containing only the four required PowerVR fixes (no diagnostic logging or `LINEAR` tiling overrides). No Nintendo keys, firmware, games, saves, game-art screenshots, or personal data are included in this repo.

---

## Status at a Glance

| Item | Status |
|---|---|
| **Device tested** | Google Pixel 11 Pro XL (`Tensor G6`, 12 GB RAM) |
| **GPU / Driver** | PowerVR C-Series `CXTP-48-1536 MC1` (`0x1010:0x70061042`), Vulkan driver `1.677.310` (`26.1@6967606`), API `1.4.344`, Android API 37 |
| **Base Eden commit** | `e6bedeeef9934bb639294124d77bb8c50a64b37e` (`v1`–`v22` used `40895a4a`) |
| **The Battle Cats Unite!** | **Working** — live swapchain speckling fixed in `v1`; cleared in `v31` |
| **Hades** | **Working** — title screen & gameplay clean in `v31` at **59.9 FPS** (`OPTIMAL` BCn tiling, zero smear; minor micro-stutter noted) |
| **Latest verified patch** | [`patches/powervr-patch-v31.diff`](patches/powervr-patch-v31.diff) (clean, 40 KB vs `e6bedee`) |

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
| `VK_IMAGE_TILING_LINEAR` on converted BCn (`vk_texture_cache.cpp`) | **Removed in `v31`** | Leftover from `v10`; reverted to `OPTIMAL` tiling (verified clean in Hades gameplay) |
| `v12`–`v27` diagnostics & experiment toggles (`bc7hash`, `v12` log spam, `v18` vertex dump, `v21` NDC viz, `v22/v27` viewport flip, `v24` quad subdivide, `v26` capture hooks) | **Removed in `v31`** | Investigative only; `bc7hash` ran synchronous byte-by-byte CPU hashing on large BC7 uploads |

---

## Caveats & Performance Tips

- **Scaling filter:** Use **Nearest Neighbor** (or Bilinear/non-Area) for now. `present_area.frag` also declares a 128-byte `PushConstants` block and hasn't been padded yet.
- **Reducing micro-stutters on-device:**
  - Enable **Asynchronous Shaders** (`use_asynchronous_shaders`) and keep disk/driver pipeline caches enabled.
  - Turn off `Miscellaneous.flush_line`, `Debugging.gpu_log_shader_dumps`, `Renderer.debug`, and set `Debugging.gpu_log_level` to off/minimal.
  - Drop `max_anisotropy` from `X16` to `Default`/`Auto` (or `X2`/`X4`), and try Handheld (720p) if heavy effects dip frames.
- **Note:** `v1` forces `VK_PRESENT_MODE_FIFO_KHR` (VSync), so any frame slightly over 16.6 ms momentarily waits a refresh.
- **Log note:** `v30`'s log recorded a `Userspace PANIC! result=0x1a80a (2010-0212)` inside `NvSwapchain::QueuePresentKHR` → `android::BpBinder::transact` → `android::IPCThreadState::getNativeHandle` → `nn::diag::detail::Abort`, likely on game exit/teardown; no crash occurred during testing.

---

## Repository Layout

```text
├── README.md                              # Overview, root cause, status
├── ITERATIONS.md                          # Full v1–v32 experiment & verdict table
├── ANTIGRAVITY_PROMPT.md                  # Historical handoff prompt (v22 era)
├── upstream-prs/                          # 4 clean toggle-free patches rebased onto 8bc56280e7
├── patches/
│   ├── powervr-patch-v32.diff             # Cumulative pure-upstream patch vs 8bc56280e7 (27 KB, pending test)
│   ├── powervr-patch-v31.diff             # Clean cumulative patch vs e6bedee (verified, 40 KB)
│   ├── powervr-patch-v30.diff             # First working proof-of-work vs e6bedee (with diagnostics)
│   ├── powervr-patch-v30-incremental.diff # Minimal v29 → v30 shader-padding diff
│   ├── powervr-patch-v29.diff             # Cumulative v29 vs e6bedee
│   ├── powervr-patch-v29-incremental.diff # v28 → v29 diff
│   └── v01-powervr-patch.diff … v22       # Historical diffs vs 40895a4a
└── readmes/
    ├── README-v32.md                      # v32 upstream-rebased build (pending phone test)
    ├── README-v31.md                      # v31 clean build, SHA-256 & verification notes
    ├── README-v30.md                      # v30 proof-of-work notes
    ├── README-v29.md                      # v29 notes (incomplete fix)
    └── README-v01.md … README-v22-diag.md # Historical per-version notes
```

## Applying & Building

```bash
# Latest clean verified build (v31 on e6bedee)
git checkout e6bedeeef9934bb639294124d77bb8c50a64b37e
git apply /path/to/eden-pixel-powervr/patches/powervr-patch-v31.diff

# Or latest upstream-rebased build (v32, toggle-free PR series on 8bc56280e7 — pending device test)
git checkout 8bc56280e7287cc887479d5a2821858e279c67d8
git am /path/to/eden-pixel-powervr/upstream-prs/000*.patch

# Build Android APK (JDK 17, Android SDK 36, NDK 30.0.16248370, CMake 3.31.6, glslang-tools)
cd src/android && ./gradlew assembleMainlineRelWithDebInfo --no-daemon
```

> APKs (~52 MB, `arm64-v8a`, package `dev.eden.eden_emulator.relWithDebInfo`) are excluded by `.gitignore`. `v31` SHA-256: `7f84f8bc74c9a7e8f1ebdd305d89e48ede125470c5b4eb2f20143be3072c75c4` · `v32` SHA-256: `36f108faa2d189eceea8987168ef2f1b631bcc18ecf223981817d36c6a7c5e70`.

## Roadmap

- **Test `v32` (`8bc56280e7`):** Run Hades + Battle Cats Unite! on Pixel 11 Pro XL (plus optional Samsung Adreno/Xclipse smoke test), then open the 4 PRs from [`upstream-prs/`](upstream-prs/UPSTREAM_PRS.md).
- **Optional:** Pad `present_area.frag` (or switch `WindowAdaptPass` to a vertex buffer) so the Area scaling filter is also immune.
- **Regression check:** Keep testing Battle Cats Unite! alongside Hades on every new build.
