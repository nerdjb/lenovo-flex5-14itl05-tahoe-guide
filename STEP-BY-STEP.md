# macOS Tahoe 26 on Lenovo IdeaPad Flex 5 14ITL05 — Complete Build Guide

**Your hardware:** i5-1135G7 (Tiger Lake) · Intel Iris Xe 80 EU (9A49) · Intel AX201 Wi-Fi · Realtek ALC257 audio · ELAN06FA touchpad · WACOM WACF2200 touchscreen/pen

**Target macOS:** Tahoe 26.7.1 (25G241)

This guide is generated from the EFI repo built for your *exact* machine:
`nerdjb/lenovo-flex5-14itl05-tahoe` (uses the same NootedGreen acceleration stack as the XPS repo you asked about, but adapted to your Lenovo).

---

## ✅ Driver choice (why NootedGreen, not the other Iris Xe driver)

There are two Iris Xe acceleration options. **This guide uses NootedGreen** because it is the best match for your priorities:

| Factor | NootedGreen (chosen) | zep245 Metal-on-Vulkan |
|---|---|---|
| Built for your exact laptop | ✅ Yes | ❌ No (Xiaomi/Redmi only) |
| Touchscreen + pen pre-configured | ✅ WACOM WACF2200 | ❌ Not validated on Flex 5 |
| Iris Xe acceleration | ✅ Metal | ✅ Metal 3 (but must build yourself) |
| Ease of install | ✅ One install script | ❌ Requires building kexts via GitHub Actions |
| Sleep / video decode | ⚠️ Partial / extra step | ✅ Better (but risky + untested on your model) |

**For touchscreen+pen working:** the deciding factor is the EFI (VoodooI2C + SSDT-GPI0/SSDT-XOSI), *not* the GPU driver. The nerdjb EFI already has the full I2C stack for your WACOM panel configured. Verified present in the EFI:
- Ke␣xts: `VoodooI2C.kext`, `VoodooI2CHID.kext`
- ACPI: `SSDT-GPI0`, `SSDT-XOSI`, `SSDT-I2C` (your firmware declares the GPIO interrupt, so no custom SSDT needed)

---

## ✅ What you already have (no need to download)

| Item | Location |
|---|---|
| **OpenCore 1.0.8** | `C:\Users\Ahmed Momen\Downloads\OpenCore-1.0.8-RELEASE` |
| **Tahoe recovery image** | `C:\Users\Ahmed Momen\Downloads\OpenCore-1.0.8-RELEASE\Utilities\macrecovery\com.apple.recovery.boot` (BaseSystem.dmg + BaseSystem.chunklist) |
| **Flex5 Tahoe EFI** | `C:\Users\Ahmed Momen\Documents\Default Project\Flex5-Hackintosh\lenovo-flex5-14itl05-tahoe-main\EFI` |

---

## 📦 Step 1 — Prepare the USB stick

**Requirements:** A USB drive of **16 GB or larger**. **This erases the stick — back up anything on it.**

The USB must be **FAT32** and use a **GPT** partition table (macOS uses FAT32/GPT). Format it in Windows (or use Rufus). Name it **`MACINSTALL`**.

When formatted, copy these to the **root of the USB**:

```
MACINSTALL\                              <- USB root
├─ EFI\                                  <- from the repo's EFI folder
├─ com.apple.recovery.boot\              <- copy this whole folder
│  ├─ BaseSystem.dmg
│  └─ BaseSystem.chunklist
└─ post-install\                         <- from the repo's post-install folder
```

**Important:** Open the repo's `EFI\OC\config.plist` and **generate your own SMBIOS** before first boot (the repo ships it blank). Use the OpenCore tool `macserial.exe` (in `OpenCore-1.0.8-RELEASE\Utilities\macserial\`) or a plist editor (OCAT/ProperTree) to generate a `MacBookPro16,2` SMBIOS. **Never share your serial/MLB/UUID.**

---

## ⚙️ Step 2 — BIOS settings

Reboot, press **F2** at the Lenovo logo.

| Setting | Value |
|---|---|
| Secure Boot | **Disabled** |
| Boot Mode | **UEFI only** (CSM/Legacy off) |
| Fast Boot | **Disabled** |
| Storage / Intel VMD / Rapid Storage | **AHCI / off** (never RAID) |
| VT-d | can stay on (config already sets DisableIoMapper) |

No BIOS modding needed. Leave CFG Lock and DVMT alone — the config already handles them.

---

## 💿 Step 3 — Install macOS Tahoe

1. Plug in the USB, power on, press **F12**.
2. Choose the USB stick → **OpenCore** → boot **macOS Base System**.
3. You'll see verbose text then a slow, un-accelerated desktop. **This is normal.**
4. Connect to Wi-Fi (AirportItlwm is loaded, menu exists).
5. **Disk Utility → View → Show All Devices → select your SSD → Erase → APFS, GUID**.
6. Run **Install macOS Tahoe**. It installs ~26.0 and reboots several times — keep booting the USB, then the macOS entry each time.
7. After setup, run **System Settings → General → Software Update** and install **26.7.1 (25G241)**.

> ⚠️ Do NOT apply the acceleration stack before 26.7.1 is installed. The driver is byte-checked against that exact version.

---

## 🚀 Step 4 — Post-install: enable GPU acceleration

All of this happens **on macOS**, after 26.7.1 is running.

### 4.1 Get the acceleration stack (on macOS, in Terminal)
```sh
cd ~
git clone https://github.com/JulioNectar/Hackintosh-XPS13Plus-IrisXe-Tahoe
cd Hackintosh-XPS13Plus-IrisXe-Tahoe
zsh install.sh
```
`install.sh` installs Apple's Tiger Lake driver into `/Library/Extensions` and sets the driver to bind your 9A49 GPU.

### 4.2 Add the two kexts (from your USB)
```sh
cp -R /Volumes/MACINSTALL/post-install/NootedGreen.kext /Volumes/EFI/EFI/OC/Kexts/
cp -R /Volumes/MACINSTALL/post-install/AMFIPass.kext /Volumes/EFI/EFI/OC/Kexts/
```
Then add both to `Kernel > Add` in `config.plist` (ProperTree, Ctrl+R snapshot), **after Lilu and WhateverGreen**.

### 4.3 Set the boot arguments
Change `boot-args` in `config.plist` to:
```
keepsyms=1 debug=0x100 alcid=11 amfi_get_out_of_my_way=1 -allow3d -disablegfxfirmware ngreen-eu=80 ngreen-l3=6
```
(Removed from the installer set: `-v` and `-igfxvesa`.)

### 4.4 Reboot and verify
```
system_profiler SPDisplaysDataType
```
You should see **"Intel Iris Xe Graphics"** with **Metal: Supported**.

---

## ✅ What works / what doesn't

| Feature | Status |
|---|---|
| **Metal / GPU acceleration** | ✅ Works (the main goal) |
| **Wi-Fi / Bluetooth / AirDrop** | ✅ AirportItlwm + Intel Bluetooth |
| **Touchpad (multitouch)** | ✅ VoodooI2C (GPIO interrupts in your DSDT) |
| **Touchscreen + pen** | ✅ Expected (WACOM) — test live |
| **Vulkan** | ✅ Vulkan 1.4 via MoltenVK |
| **Camera (720p webcam)** | ⚠️ No kext needed — it's a USB UVC webcam. Works if UVC-compliant; **test live**. Ensure Lenovo privacy shutter is off (Lenovo Vantage) first |
| **Sleep / lid** | ⚠️ Partial (repo ships LaunchAgents for lid) |
| **OpenGL** | ❌ Software only (Tahoe has no Tiger Lake OpenGL driver — hard limit) |
| **Fingerprint (Goodix 27C6:55B4)** | ❌ Not supported for login/unlock. Only `sudo` via libfprint (separate setup) |

**Do NOT copy the XPS boot-args verbatim.** Raptor Lake values like `ngreenpm=22`, `ngreen-dmc=adlp`, `-ngreentglwithgfx` are wrong/meaningless on your native Tiger Lake.

---

## 🎮 Best for OpenGL-style 3D apps: Vulkan via MoltenVK

You **can't get hardware OpenGL** on your GPU in Tahoe — but you **don't need it**. Games and 3D apps run accelerated through **Vulkan** (Metal underneath). This is how you get the "OpenGL work" done on the GPU.

**Install the official Vulkan SDK for macOS** (from LunarG, notarized). The core component is enough and it can live in your home folder (no sudo). Then:

```sh
source ~/VulkanSDK/<version>/setup-env.sh
export VK_DRIVER_FILES=$VULKAN_SDK/share/vulkan/icd.d/MoltenVK_icd.json   # skip the arm64-only KosmicKrisp ICD
vulkaninfo --summary            # GPU0: Intel(R) TGL, 0x9a49, driverName MoltenVK, Vulkan 1.4
open ~/VulkanSDK/<version>/Applications/vkcube.app
```

- Apps and games that bundle MoltenVK need nothing else.
- No geometry shaders and no 64-bit float in shaders (Metal has neither).

**Download:** https://vulkan.lunarg.com/sdk/home#mac

---

## 🎬 Best for video: hardware H.264/HEVC decode (optional)

Adds GPU video decode for VideoToolbox apps (QuickTime, Photos, video editors). From the acceleration stack repo, **after `install.sh`**:

```sh
zsh macos/vadriver/build-vadriver.sh ~/NootedGreen/sle_Internal/sle
sudo rm -rf /Library/GPUBundles/AppleIntelTGLGraphicsVADriver.bundle
sudo ditto macos/out/AppleIntelTGLGraphicsVADriver.bundle /Library/GPUBundles/AppleIntelTGLGraphicsVADriver.bundle
killall VTDecoderXPCService
```

Then add **`-ngreengva`** to `boot-args` and reboot.
> ⚠️ With `-ngreengva`, FairPlay content (Apple Music, likely Apple TV+) won't play. Remove the boot-arg if you need it.

---

## 🖐️ Best for your touchscreen + pen: xe-toque (optional extras)

After acceleration works, build the touchscreen gestures tool to add one-finger scroll, pen mode, right-click-hold, and more:

```sh
zsh tools/build-xe-toque.sh
open tools/xe-toque.app
```
Allow it in **Privacy & Security › Input Monitoring** and **Accessibility** when asked. It gives you the same pen/touchscreen niceties as the XPS build.

---

## 🛠️ Troubleshooting quick-reference

| Symptom | Fix |
|---|---|
| Stops at `apfs_module_start` | Storage in RAID/VMD — set AHCI in BIOS |
| Black screen at `IOConsoleUsers`, backlight on | GPU stack mismatch — boot with `-igfxvesa` again, re-check NootedGreen |
| Garbled pixels / artifacts | Missing `ngreen-eu=80 ngreen-l3=6` |
| No Wi-Fi in installer | AirportItlwm not loading — check Kernel > Add |
| No audio | Try layout 18, 96, 97, 99, 100, 101 instead of 11 |
| Touchpad dead | Add `-vi2c-force-polling` to boot-args |
| Random panic under load | Thermal, or AMFI patch — confirm `amfi_get_out_of_my_way=1` is present |
| Boots but no acceleration | `install.sh` not run, or TGL kexts not in `/Library/Extensions` |

---

## ⚠️ Final warnings

- **Windows is gone** from the internal disk once you erase it. The USB is your rescue disk — keep it.
- **Always back up `config.plist` to `config.working.plist`** before risky edits.
- To return to Windows later, you need a Windows ISO on a second USB. Nothing on this setup helps.
- This is **experimental** (Tiger Lake + Tahoe). Expect possible instability. Back up important data first.

**Source:** [nerdjb/lenovo-flex5-14itl05-tahoe](https://github.com/nerdjb/lenovo-flex5-14itl05-tahoe)
