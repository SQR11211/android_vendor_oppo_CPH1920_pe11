# Proprietary Vendor Blobs for OPPO AX5s (CPH1920) — PixelExperience Plus 11

Verified proprietary `/vendor` blobs extracted from OPPO AX5s (`CPH1920`, MT6765 / Helio P35, Android 8.1 Oreo VNDK 27 stock vendor) with the minimal patches required for **PixelExperience Plus 11 (Android 11)** under **SELinux Enforcing + FDE**:

- `etc/media_codecs.xml` — Re-enabled `media_codecs_mediatek_video.xml` for full MTK hardware video decode/encode (`AVC`, `HEVC`, `MPEG4`, `VP8/9`, `H263`, `MPEG2`) paired with the kernel MDP `ioctl_ex` port
- `etc/fstab.mt6765` — Stock FDE encryption (`forceencrypt=/dev/block/platform/bootdevice/by-name/metadata`, `discard`, `quota`)
- `etc/selinux/nonplat_sepolicy.cil` & `etc/selinux/nonplat_property_contexts` — Android 11 SELinux Enforcing compatibility rules (`/proc/ged` and `/proc/lk_env` `allowx`, `hal_thermal_default` `/proc/mtktz`, `radio` `persist.vendor.mtk.*` VoLTE/IMS properties, `mtk_hal_audio` FIFO, `camera_prop`)
- `lib/libshim_malloc_leak.so` & `lib64/libshim_malloc_leak.so` — Compatibility shim for vendor `libselinux.so`

## Companion Repositories
- **Device Tree**: [android_device_oppo_CPH1920_pe11](https://github.com/SQR11211/android_device_oppo_CPH1920_pe11) (`eleven`)
- **Kernel**: [android_kernel_oppo_mt6765](https://github.com/SQR11211/android_kernel_oppo_mt6765) (`eleven`)
