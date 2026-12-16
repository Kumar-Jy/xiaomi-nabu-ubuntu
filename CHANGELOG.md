# Changelog

All notable changes to **Ubuntu Linux for Xiaomi Pad 5 (nabu)** are documented here.

---

## [Build 2026-12-16] - Kernel 7.3.9-0 & Iris 4K VP9 / Firefox .deb

### ⚙️ Kernel & Platform
- Updated kernel tracking to **Linux 7.3.9-0**:
  - **Packaging:** Synchronized `linux-image-*` and `linux-headers-*` 7.3.9-0 packages from `[nabu-pkgs]` (with Iris VP9 11-DPB & close UAF fixes and legacy netfilter tables for Waydroid).
  - **Fallback:** Updated fallback kernel version to `7.3.9`.
- **Iris VA-API & Firefox 4K VP9:**
  - Pre-configured Mozilla's native `.deb` APT repository (`mozilla.sources`, `Pin-Priority: 1000`) so `firefox` installs as a native `.deb` instead of the Ubuntu Snap, enabling `iris-vaapi` (`0.2.0-6`) hardware VP9 decode out of the box.
- **UKI & DKMS Safety:**
  - Installed `v4l2loopback-dkms` explicitly before `camera-bridge` in `build-rootfs.yml` so APT cannot pull in an unbootable `linux-image-*-nvidia` kernel.
  - Updated `zz-update-uki` to skip kernels without `sm8150-xiaomi-nabu.dtb`.

---

## [Build 2026-12-02] - Kernel 7.3.7-0

### ⚙️ Kernel & Platform
- Updated kernel tracking to **Linux 7.3.7-0**:
  - **Packaging:** Synchronized `linux-image-*` and `linux-headers-*` 7.3.7-0 packages from the `[nabu-pkgs]` APT repository.
  - **Fallback:** Updated fallback kernel version to 7.3.7.

---

## [Build 2026-11-28] - Kernel 7.3.6-1

### ⚙️ Kernel & Platform
- Updated kernel tracking to **Linux 7.3.6-1**:
  - **Packaging:** Synchronized `linux-image-*` and `linux-headers-*` 7.3.6-1 packages from the `[nabu-pkgs]` APT repository.
  - **Fallback:** Updated fallback kernel version to 7.3.6.

### 🧩 Installer
- Replaced `SM8150_EFI.fd` and moved the UEFI boot image to `DBKP/uefi.img`.
- Secure Boot temporarily flashes `uefi.img`; WinPE keeps stock boot as failure fallback, then flashes patched boot after setup.
- Normalized `efi` and boot-image staging through single source directories.

---

## [Build 2026-11-22] - Kernel 7.3.5-4 & Iris VP9 Hardware Decode

### ⚙️ Kernel & Platform
- Upgraded kernel tracking to **Linux 7.3.5-4**:
  - **Iris VPU Hardware Video Decode:** Guarded against NULL extradata in `iris_vpu_buf_done` to enable hardware VP9 video decoding (YouTube, local 1080p/2K/4K) up to 135 fps without driver or firmware crashes.
  - **Power & Charging:** BMS evaluate direct charge before status update and gate 5s CC sticky window on active direct charge delivery (>500mA) so charger disconnect immediately reflects in sysfs and desktop status bars.
  - **Audio & S2Idle:** Consolidated suspend-to-idle state machine, preserving low power draw during screen-off sleep.
  - **Packaging:** Synchronized `linux-image-*` and `linux-headers-*` 7.3.5-4 packages from the `[nabu-pkgs]` APT repository.

---

## [Build 2026-11-18] - Kernel 7.3.5-0 & Platform Stability

### ⚙️ Kernel & Platform
- Upgraded kernel tracking to **Linux 7.3.5-0**:
  - Saved and restored `TPIDR2_EL0` across CPU suspend to stabilize PSCI s2idle deep sleep and idle.
  - Aligned Qualcomm WCN3990 NVM baud rate offset and restored legacy BLE advertising upon resume.
  - Guarded DSP `q6apm`/`q6prm` callbacks during early probe to prevent audio boot races.
  - Hardened F2FS atomic writeback and checkpoint SIT/NAT bounds.
- Fallback kernel detection updated to 7.3.5.

---

## [Build 2026-11-14] - Release Integrity

### 🔐 Download Integrity
- Ubuntu base tarball is verified against the release's published `SHA256SUMS`; the dead beta fallback was removed.
- WinPE image is pinned and verified against its upstream SHA-256.

### 🩺 Sensors
- Added `nabu-sensors.pref` so a future Ubuntu `iio-sensor-proxy`/`libssc` upload cannot silently replace the patched SSC fork.

---

## [Build 2026-10-22] - All-in-One Installer & Kernel Fixes

### 🚀 Installer & Flashing
- **All-in-One Flashable Installer:** Converted rootfs build into a unified installer zip package:
  - **Recovery Flashing:** Flash directly in TWRP or OrangeFox recovery via **Install Zip**.
  - **Fastboot Flashing:** Supports one-click desktop flashing from PC using `flash-linux.bat` (Windows) or `flash-linux.sh` (Linux/macOS).
- **Integrated DBKP UEFI Patching:** Automatically patches the Android `boot` partition with DualBootKernelPatcher and `SM8150_EFI.fd` payload so UEFI and rEFInd boot directly without extra sideload steps.
- **Embedded ESP Image (`images/esp.img`):** FAT32 `ESPNABU` partition preloaded with rEFInd bootloader, GopRotate driver, AndroidBootPkg, and pre-compiled Ubuntu UKIs.
- **Windows Dual-Boot Support:** Includes WinPE recovery image (`pe.img`) and `install.bat` / `sta.exe` helpers for seamless triple-boot (Android + Windows + Ubuntu).
- **Filesystem Optimization:** Rootfs image is automatically minimized using `resize2fs -M`, significantly speeding up download, flashing, and extraction times.

### ⚙️ Kernel & RootFS Fixes
- **Hardware Video Acceleration Out-of-the-Box:**
  - Added `/etc/modprobe.d/qcom-iris.conf` (`options qcom_iris allow_fw_boot=1`) to automatically unlock Qualcomm Iris HW decoding (`H.264`, `HEVC`, `VP9`) and encoding without manual intervention.
- **Sensors, Auto-Rotation & Auto-Brightness Out-of-the-Box:**
  - Integrated `hexagonrpcd` service, `libssc`, and patched `iio-sensor-proxy` with Snapdragon Sensor Core (SSC) support.
  - Added `/etc/dracut.conf.d/nabu-dsp.conf` to bundle Hexagon SLPI DSP firmware in early initramfs, preventing DSP probe errors on boot.
  - Added `/etc/udev/rules.d/80-iio-sensor-proxy.rules` with `ssc-accel` tag for immediate D-Bus detection by Mutter and KWin.
  - Enabled `qrtr-ns.service`, `hexagonrpcd.service`, `nabu-tablet-mode.service`, and `nabu-autobrightness.service`.
- **Camera Support:**
  - Pre-installed `libcamera-tools`, `gstreamer1.0-libcamera`, and `v4l-utils` for seamless front (8MP `ov8856`) and rear (13MP `ov13b10`) camera operation.
- **Fixed `kdump-tools` / `initramfs-tools` Crash:**
  - Added APT preferences pinning (`no-kdump.pref`) with `Pin-Priority: -1` to permanently prevent `kdump-tools`, `makedumpfile`, and `crash` from being pulled in by `ubuntu-desktop`.
  - Added automated post-install purge to eliminate conflicting maintainer scripts.
- **Fixed Missing `/dev/root` Bug:**
  - Added persistent UDEV rule (`61-dev-root.rules`) mapping `PARTNAME="linux"` to `/dev/root`. Resolves failures in `initramfs-tools`, `mkinitramfs`, and userspace disk utilities on mainline boots.
- **Automatic UKI Generator Hook (`zz-update-uki`):**
  - Added system kernel hook (`/etc/kernel/postinst.d/zz-update-uki`).
  - Installing ANY kernel package (upstream kernels via `dpkg -i *.deb` or updates via `apt upgrade`) automatically builds the Unified Kernel Image with `ukify` (kernel + initrd + DTB + cmdline) and copies it to ESP (`EFI/Ubuntu/`).
  - Added matching cleanup hook (`/etc/kernel/postrm.d/zz-remove-uki`) to clean up old EFI binaries when kernels are removed.
- **Comprehensive Troubleshooting Guide:**
  - Created [`TROUBLESHOOTING.md`](TROUBLESHOOTING.md) detailing tested solutions for existing users regarding kernel upgrades, UKI creation, sensors, cameras, audio, and hardware video decoding.

---

## [Ubuntu 26.04 Resolute Raccoon Baseline]

### 🖥️ Desktop & System Features
- **Ubuntu 26.04 LTS (Resolute Raccoon)** ARM64 base with standard Ubuntu GNOME desktop.
- **Wayland Hardware Acceleration:** Mesa Turnip (Vulkan) + Freedreno (OpenGL) for Adreno 640 GPU.
- **Audio Support:** Full quad-speaker and headphone support via Cirrus Logic CS35L41 and ALSA UCM (`xiaomi-nabu-alsa`).
- **Modem & Sensors:** SLPI, sensor mapping, and peripheral services (`rmtfs`, `tqftpserv`, `pd-mapper`).
- **Display & Rotation:** 120Hz display configuration with `monitors.xml` and console font scaling.
- **ZRAM Swapping:** Pre-configured 10 GiB compressed zram swap for multitasking responsiveness.
- **Dual Kernel Support:** Ships with both `xiaomi-nabu-linux-6.14` and `xiaomi-nabu-linux-6.17` (with UFS slowdown patch).
