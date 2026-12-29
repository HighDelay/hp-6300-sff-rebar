# HP Compaq Pro 6300 SFF — Resizable BAR (ReBAR) Modded BIOS (`K01 v03.08`)

Stock HP Compaq Pro 6300 SFF (`K01 v03.08`, stock HP boot logo preserved) DXE firmware volume patched to enable **Above 4G Decoding** and **PCIe Resizable BAR (ReBAR)** via [xCuri0/ReBarUEFI](https://github.com/xCuri0/ReBarUEFI).

## Proof (Tested on Hardware)

Tested on an **HP Compaq Pro 6300 SFF** (`K01 v03.08`) with an **Intel Core i7-3770** and **AMD Radeon RX 580 8 GB** on Arch Linux (`amdgpu`):
- `lspci -vv`: `BAR 0: current size: 8GB, supported: 256MB 512MB 1GB 2GB 4GB 8GB`
- `dmesg`: `amdgpu 0000:01:00.0: [drm] Detected VRAM RAM=8192M, BAR=8192M`

![HP Compaq Pro 6300 SFF Resizable BAR 8GB proof](proof.jpg)

> **Verification note:** The screenshot above was captured on the identical ReBAR patch set built over a custom-logo dump. This repository ships the exact same ReBAR DXE modifications built cleanly on top of stock `K01 v03.08` (stock HP boot logo preserved), statically verified bit-for-bit across all ReBAR-modified modules against the hardware-tested build and validated with `UEFIExtract`. Sleep/resume (`S3Restore` rebased) has not yet been tested on hardware.

---

## Why DXE-Only (`0xAF0000..0xEAFFFF`)

Every ReBAR modification lives exclusively inside the **3.75 MiB DXE Firmware Volume (`0x00AF0000..0x00EAFFFF`)**. Flashing only this region onto a board running **`K01 v03.08`**:
- Keeps your original **Intel 82579LM GbE MAC address** (`0x1000..0x2FFF`), **Intel ME region** (`0x3000..0xA8FFFF`), **HP NVRAM / serial number / UUID / BIOS settings** (`0xA90000..0xAEFFFF`), and **64 KiB Boot Block** (`0xFF0000..0xFFFFFF`) completely untouched.
- Requires no MAC address patching and ships zero board-specific data.

---

## What Was Modified vs Stock `K01 v03.08`

1. **Above 4G Decoding forced ON (`NBDXE`, GUID `E4ECD0B2-E277-4F2B-BECB-E4D75C9A812E`):** HP left the `"Above 4G Decoding"` string in Setup, but no menu option hooks into it and HP hard-coded the SA policy byte to `0x00`. A 1-byte patch flips it to `0x01`, enabling HP's built-in 16 GB 64-bit PCIe MMIO window.
2. **`ReBarDxe.ffs` (v0.3 from [ReBarUEFI](https://github.com/xCuri0/ReBarUEFI)):** Inserted into `FV_MAIN_NESTED` (`AE717C2F-1A42-4F2B-8861-78B79CA07E07`).
3. **Sandy/Ivy Bridge Large-BAR Patches ([patches.txt](patches.txt) via `UEFIPatch`):**
   - `PciHostBridge`: Remove `<4GB` BAR size limit in `SubmitResources` and remove `4GB` limit in `PciRootBridgeIo.Mem`.
   - `PciBus`: Remove `<16GB` BAR size limit.
   - `Runtime`: Remove `4GB` limit in `CpuIo2`.
   - `PciBus` (`IvyUSB3.txt`): Add Intel 7-Series XHCI controller (`8086:1E31`) to the 64-bit BAR blacklist so USB 3.0 continues working in UEFI with Above 4G Decoding enabled.
   - *Omitted intentionally:* The 64 GB MMIO patch is disabled because HP's native 16 GB MMIO window already fits an 8 GB BAR without requiring any DSDT modification.
4. **`S3Restore` Rebased (`EFD652CC-0E99-40F0-96C0-E08C089070FC`):** PE32 XIP `ImageBase` and all 49 base relocations updated to its new flash offset (`0xFFCD0604`), and FFS data checksum recalculated.
5. **Stock HP Boot Logo & Clean Structure:** Built from stock `K01 v03.08` without any logo edit; `UEFIExtract` reports zero new warnings compared to stock.

---

## Files Included

| File | Size | Purpose |
|---|---|---|
| `hp_6300_sff_K01_v03.08_rebar_dxe_only.bin` | 3.75 MiB (`3,932,160` B) | Modified DXE Firmware Volume (`0xAF0000..0xEAFFFF`) for HP Compaq Pro 6300 SFF/MT running `K01 v03.08`. Contains zero board-specific data. |
| `layout.txt` | Text | Ready-to-use `flashrom` flash layout (`fd`, `gbe`, `me`, `bios`, `dxe`). |
| `patches.txt` | Text | Exact `UEFIPatch` patch set applied (for auditing/reproducibility). |
| `SHA256SUMS.txt` | Text | SHA-256 checksum for verifying the firmware binary before flashing. |
| `proof.jpg` | Image | Hardware proof screenshot (`BAR=8192M`). |

Verify integrity before flashing:
```bash
sha256sum -c SHA256SUMS.txt
```

---

## Prerequisites & Safety Warnings

- **Update to official HP BIOS `K01 v03.08` first** before flashing the DXE-only region. Verify your version in BIOS Setup (`F10`), on Linux (`cat /sys/class/dmi/id/bios_version`), or on Windows (`wmic bios get smbiosbiosversion`).
- **Target hardware:** HP Compaq Pro 6300 SFF / Microtower (Intel Q75 chipset, mainboard `657239-001`, 16 MiB SOIC-16 SPI flash, BIOS family `K01`). Do **not** flash on other HP models.
- **Have a recovery plan:** Above 4G Decoding is patched permanently ON, so clearing CMOS will **not** disable it. Always take a full 16 MiB backup of your original SPI chip and store a copy on another machine. If a boot fails, you will need an external SPI programmer (e.g. CH341A + SOIC-16 clip) to restore your backup.
- **UEFI boot required:** Boot your OS in **UEFI mode** (GPT disk) with **Legacy Support disabled** in BIOS, and ensure your GPU has a UEFI GOP-capable vBIOS (some ex-mining RX 580 vBIOS images lack UEFI GOP).

---

## Step 1: Unlock SPI Read/Write with the FDO Jumper

Stock HP Compaq Pro 6300 firmware locks internal SPI access via both the Intel Flash Descriptor (`FLMSTR1`) and BIOS SPI write-protection registers. Bridging the **FDO (Flash Descriptor Override)** header temporarily bypasses these locks so `flashrom` or Intel FPT can read and write the full chip.

1. Shut down completely and **unplug the AC power cord** (wait ~10 seconds for standby power to drain).
2. Open the case and locate the **2-pin FDO header** near the **rear USB 3.0 ports** on the motherboard (documented by [coreboot](https://doc.coreboot.org/mainboard/hp/compaq_pro_6300_series.html)).
3. Short the two **FDO** pins with a standard 2.54 mm jumper cap (or female-to-female jumper wire).
4. Reconnect AC power and boot into Linux (for `flashrom`) or Windows/DOS/UEFI Shell (for Intel FPT).
   - *Note:* A brief Intel ME notice on POST while the FDO jumper is fitted is normal — FDO disables ME while bridged.
5. **After flashing completes:** power off completely, unplug AC power, **remove the FDO jumper**, then power back on normally so Intel ME re-enables and normal protections return.

---

## Step 2A: Flashing with `flashrom` on Linux (FDO Jumper Installed)

Install `flashrom` (e.g. `sudo pacman -S flashrom` on Arch, `sudo apt install flashrom` on Debian/Ubuntu).

> **Kernel parameter note:** If `flashrom -p internal` fails with `/dev/mem` permission errors, reboot once with `iomem=relaxed` added to your Linux kernel command line.
> **Chip selection note:** If `flashrom` says `Multiple flash chip definitions match`, pass the exact chip name reported by `flashrom` via `-c <chip>` (for example `-c MX25L12805D` or `-c MT25Q128A`).

### 1. Back up your current SPI chip (mandatory)
```bash
sudo flashrom -p internal -r backup1.bin
sudo flashrom -p internal -r backup2.bin
cmp backup1.bin backup2.bin && echo "Backups match"
```
Copy `backup1.bin` to a USB drive or another computer before proceeding.

### 2. Flash only the DXE region (`0xAF0000..0xEAFFFF`)

**Option 1 (`flashrom` 1.2+, direct DXE file):**
```bash
sudo flashrom -p internal -l layout.txt -i dxe:hp_6300_sff_K01_v03.08_rebar_dxe_only.bin -N -w
```

**Option 2 (any `flashrom` version — splice DXE into your own 16 MiB backup first):**
```bash
cp backup1.bin my_6300_rebar_16mb.bin
dd if=hp_6300_sff_K01_v03.08_rebar_dxe_only.bin of=my_6300_rebar_16mb.bin bs=4096 seek=$((0xAF0)) conv=notrunc

# Write only the DXE region (recommended)
sudo flashrom -p internal -l layout.txt -i dxe -N -w my_6300_rebar_16mb.bin
```
*(If using an external CH341A programmer with the PC unplugged, write the spliced image via `sudo flashrom -p ch341a_spi -l layout.txt -i dxe -N -w my_6300_rebar_16mb.bin` or full chip `-w my_6300_rebar_16mb.bin`.)*

Wait for **`VERIFIED`**.

> **CRITICAL:** If writing or verification fails, **do NOT reboot or power off**. Immediately re-flash your backup:
> ```bash
> sudo flashrom -p internal -l layout.txt -i dxe -N -w backup1.bin
> ```

### 3. Finish
Power off (`sudo poweroff`), unplug AC power, **remove the FDO jumper**, and power on.

---

## Step 2B: Flashing with Intel FPT (FDO Jumper Installed)

The HP Compaq Pro 6300 SFF uses Intel 7-Series Q75 / ME 8 (`8.0.4.1441`), so use **Intel ME System Tools v8** (`FPTW64.exe` on 64-bit Windows, `FPTW.exe` on 32-bit Windows, `FPT.exe` on DOS, or `fpt.efi` in UEFI Shell). Newer FPT versions (v9+) reject 7-Series chipsets. Open an **Administrator** Command Prompt / PowerShell in your FPT v8 directory.

### 1. Back up your current SPI chip (mandatory)
```cmd
FPTW64.exe -d backup_full.bin
FPTW64.exe -bios -d backup_bios.bin
FPTW64.exe -gbe -d backup_gbe.bin
```
Copy `backup_full.bin` to a USB drive or another computer before proceeding.

### 2. Flash only the DXE region (`0xAF0000..0xEAFFFF`)
```cmd
FPTW64.exe -f hp_6300_sff_K01_v03.08_rebar_dxe_only.bin -A 0xAF0000 -L 0x3C0000
```
Wait for **`FPT Operation Passed`**. If FPT reports any error during write or verify, **do not reboot** — immediately restore your backup (`FPTW64.exe -f backup_full.bin`).

### 3. Finish
Shut down completely, unplug AC power, **remove the FDO jumper**, and power on.

---

## Step 3: Post-Flash Setup & Verification

1. **Disable Legacy Support in BIOS:** Enter BIOS Setup (`F10`), disable **Legacy Support** (pure UEFI boot), save and reboot. (Confirm your OS boots in UEFI/GPT mode first.)
2. **Verify on Linux (`amdgpu`):**
   Linux automatically resizes the GPU BAR on boot — `ReBarState` is **not** required on Linux.
   ```bash
   sudo lspci -vv -d 1002: | grep -iE "VGA|Region 0|Resizable|BAR 0"
   sudo dmesg | grep "Detected VRAM"
   cat /sys/class/drm/card*/device/mem_info_vram_total
   cat /sys/class/drm/card*/device/mem_info_vis_vram_total
   ```
   On an 8 GB RX 580, expect `BAR 0: current size: 8GB`, `Detected VRAM RAM=8192M, BAR=8192M`, and both sysfs values equal to `8589934592`.
3. **Verify & Enable on Windows:**
   - Open **Device Manager -> View -> Resources by type -> Large Memory** and confirm PCI Bus appears above 4 GB.
   - Download and run `ReBarState.exe` as Administrator from [xCuri0/ReBarUEFI Releases](https://github.com/xCuri0/ReBarUEFI/releases), enter `32` (for 8 GB+ cards; use `2` or smaller on unsupported 4 GB AMD GPUs per the ReBarUEFI wiki), and reboot.
   - For unsupported legacy AMD GPUs (Polaris RX 400/500), apply the registry tweak or Radeon-ID option from the [ReBarUEFI Common Issues wiki](https://github.com/xCuri0/ReBarUEFI/wiki/Common-issues-(and-fixes)) and verify in GPU-Z.

---

## Credits

- **[xCuri0/ReBarUEFI](https://github.com/xCuri0/ReBarUEFI)** — `ReBarDxe` UEFI driver, Sandy/Ivy Bridge large-BAR `UEFIPatch` signatures, Intel 7-Series `IvyUSB3` XHCI fix, `ReBarState`, and wiki documentation.
- **[LongSoft/UEFITool](https://github.com/LongSoft/UEFITool)** — `UEFIPatch`, `UEFIReplace`, and `UEFIExtract`.
- **[coreboot](https://doc.coreboot.org/mainboard/hp/compaq_pro_6300_series.html)** — HP Compaq Pro 6300 SFF/MT FDO jumper and SPI flash documentation.
