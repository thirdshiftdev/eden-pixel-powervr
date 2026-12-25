# Upstream PR Series (PowerVR / Pixel Tensor)

Four clean, toggle-free patches split from `v31` and rebased onto Eden commit `8bc56280e7287cc887479d5a2821858e279c67d8` (Dec 22, 2026), generated with `git format-patch`. Verified to compile and link cleanly on Android NDK 30 / CMake 3.31.6 (`v32`).

Every patch is strictly gated on `IsPowerVR()` (`properties.properties.vendorID == 0x1010`), matching Eden's existing vendor/driver quirk pattern in `vulkan_device.cpp` (`is_nvidia`, `is_amd`, `is_intel_windows`, `is_mvk`, `is_qualcomm`, `is_turnip`). **No behavior changes on Adreno (Qualcomm/Turnip), Mali, Samsung Xclipse, or desktop GPUs.**

Apply in order (`0001` → `0004`):

```bash
git checkout 8bc56280e7287cc887479d5a2821858e279c67d8
git am /path/to/eden-pixel-powervr/upstream-prs/000*.patch
```

---

## PR 1 — `0001-vulkan_device-cap-PowerVR-at-EDS1-and-keep-extendedD.patch`

**Title:** `vulkan_device: cap PowerVR at EDS1 and keep extendedDynamicState feature legal`

**Body:**
> Adds `Device::IsPowerVR()` (`vendorID == 0x1010`) and caps Extended Dynamic State at `EDS1` on PowerVR.
>
> Also re-enables `features.extended_dynamic_state.extendedDynamicState` when `extensions.extended_dynamic_state` is kept active: in `GetSuitability`, when the user setting `dyna_state` is `Disabled` (`0`), the feature bits are cleared while the extension bool can remain set, causing `VUID-08971` when issuing `vkCmdSet*` dynamic-state commands.
>
> - Strictly scoped to PowerVR (`vendorID == 0x1010`); no effect on Adreno/Turnip/Mali/Xclipse/desktop.
> - Tested on Pixel 11 Pro XL (Tensor G6, PowerVR `CXTP-48-1536 MC1`, driver `1.677.310` / `26.1@6967606`, Vulkan `1.4.344`, Android API 37). Clears `VUID-08971`.

---

## PR 2 — `0002-renderer_vulkan-map-unsupported-A8B8G8R8-formats-to-.patch`

**Title:** `renderer_vulkan: map unsupported A8B8G8R8 formats to R8G8B8A8 on PowerVR`

**Body:**
> On PowerVR drivers, `VK_FORMAT_A8B8G8R8_*_PACK32` (format 51) lacks `STORAGE` / attachment support, triggering `VUID-02275` when wrapped images and storage views inherit storage usage (see `eden-emulator/Issue-Reports#398`).
>
> Since `R8G8B8A8_*` has identical texel layout and component semantics, this patch adds PowerVR-gated format alternatives in `vulkan_device.cpp` and maps `A8B8G8R8_*_PACK32` → `R8G8B8A8_*` across `MaxwellToVK::SurfaceFormat`, `present/layer.cpp`, `present/util.cpp`, `renderer_vulkan.cpp`, and `vk_texture_cache.cpp`.
>
> - Depends on PR 1 (`Device::IsPowerVR()`).
> - Strictly scoped to PowerVR (`vendorID == 0x1010`); no effect on other GPUs.
> - Verified on Pixel 11 Pro XL (`CXTP-48-1536 MC1`, driver `1.677.310`): clears `VUID-02275`, tested with *The Battle Cats Unite!* and *Hades* (59.9 FPS gameplay, `OPTIMAL` BCn tiling).

---

## PR 3 — `0003-vk_swapchain-avoid-mutable-format-swapchain-corrupti.patch`

**Title:** `vk_swapchain: avoid mutable-format swapchain corruption on PowerVR`

**Body:**
> On stock Pixel PowerVR drivers, presenting a `B8G8R8A8_UNORM` swapchain with a `R8G8B8A8_UNORM` view via `VK_KHR_swapchain_mutable_format` corrupts live presentation (black/speckled screen with working audio and clean pause snapshots — see `eden-emulator/Issue-Reports#561`).
>
> On PowerVR only (`Device::IsPowerVR()`):
> - Disables `VK_KHR_swapchain_mutable_format`
> - Prefers `VK_FORMAT_R8G8B8A8_UNORM` for the swapchain surface and matches `image_view_format` to `surface_format.format`
> - Forces `VK_PRESENT_MODE_FIFO_KHR`
>
> - Depends on PR 1 (`Device::IsPowerVR()`).
> - Strictly scoped to PowerVR (`vendorID == 0x1010`); no effect on other GPUs.
> - Verified on Pixel 11 Pro XL (`CXTP-48-1536 MC1`, driver `1.677.310`): fixes live presentation completely (*The Battle Cats Unite!* playable round cleared; *Hades* title & gameplay clean).

---

## PR 4 — `0004-present-pad-WindowAdaptPass-push-constants-to-144-by.patch`

**Title:** `present: pad WindowAdaptPass push constants to 144 bytes on PowerVR`

**Body:**
> Under Eden's 37-extension/feature Vulkan device bundle on PowerVR `CXTP-48-1536 MC1` (`1.677.310`), the driver drops the last float (`vertices[3].tex_coord.y`, byte offset `124`) of the 128-byte `PresentPushConstants` block in `vulkan_present.vert`. In the presentation composite pass, this collapses triangle 2's UVs so every pixel below the BL→TR diagonal samples row `0` (diagonal/vertical smear on *Hades*).
>
> Minimal standalone repro proof matrix:
> - Default Vulkan device + exact composite (128 B strip): clean
> - Eden 37-ext device bundle + exact composite (128 B strip): **exact diagonal smear**
> - Eden bundle + triangle list (128 B): still smeared
> - Eden bundle + vertex buffer (64 B): clean
> - Eden bundle + `vec4 pad;` in SPIR-V `PushConstants` (144 B): **clean**
>
> This patch adds `vulkan_present_padded.vert` (`vec4 pad;` appended inside the SPIR-V `PushConstants` block, offset `128`, total `144` bytes) and pads the push range and payload to 144 bytes on PowerVR when `maxPushConstantsSize >= 144`.
>
> *(Note: switching `WindowAdaptPass` to a vertex buffer also fixed the repro — happy to rework this PR to use a vertex buffer instead if maintainers prefer avoiding a second vertex shader. Also note `present_area.frag` still declares a 128-byte `PushConstants` block.)*
>
> - Depends on PR 1 (`Device::IsPowerVR()`).
> - Strictly scoped to PowerVR (`vendorID == 0x1010`); no effect on other GPUs.
> - Verified on Pixel 11 Pro XL (`CXTP-48-1536 MC1`, driver `1.677.310`): *Hades* title & gameplay clean at 59.9 FPS with `OPTIMAL` BCn tiling; *The Battle Cats Unite!* cleared.
