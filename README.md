# Proprietary Vendor Blobs for OPPO AX5s (CPH1920) — PixelExperience Plus 11

Verified proprietary `/vendor` blobs extracted from OPPO AX5s (`CPH1920`, MT6765 / Helio P35, Android 8.1 Oreo VNDK 27 stock vendor) with the minimal patches required for **PixelExperience Plus 11 (Android 11)** under **SELinux Enforcing + FDE**:

- `etc/media_codecs.xml` — Re-enabled `media_codecs_mediatek_video.xml` for full MTK hardware video decode/encode (`AVC`, `HEVC`, `MPEG4`, `VP8/9`, `H263`, `MPEG2`) paired with the kernel MDP `ioctl_ex` port
- `etc/fstab.mt6765` — Stock FDE encryption (`forceencrypt=/dev/block/platform/bootdevice/by-name/metadata`, `discard`, `quota`)
- `etc/selinux/nonplat_sepolicy.cil` & `etc/selinux/nonplat_property_contexts` — Android 11 SELinux Enforcing compatibility rules (`/proc/ged` and `/proc/lk_env` `allowx`, `hal_thermal_default` `/proc/mtktz`, `radio` `persist.vendor.mtk.*` VoLTE/IMS properties, `mtk_hal_audio` FIFO, `camera_prop`)
- `lib/libshim_malloc_leak.so` & `lib64/libshim_malloc_leak.so` — Compatibility shim for vendor `libselinux.so`

## Companion Repositories
- **Device Tree**: [android_device_oppo_CPH1920_pe11](https://github.com/SQR11211/android_device_oppo_CPH1920_pe11) (`eleven`)
- **Kernel**: [android_kernel_oppo_mt6765](https://github.com/SQR11211/android_kernel_oppo_mt6765) (`eleven`)

## PE11 performance changes

- Vendor fstab enables 768 MiB of RAM-only zram with the kernel default LZO compressor. Init uses swapon_all and page-cluster 0. The missing swap_enable.sh service and unsupported zstd request are removed. The userdata encryption entry stays unchanged.
- Set schedtune.prefer_idle to 1 for top-app after boot. Other groups keep their previous values. This can increase CPU wakeups.
- In lib64/libmtk-ril.so, the shared-buffer busy path in RmcVtReqHandler::handleEventVtReceiveMsg waits 2000 microseconds per retry. The original value was 200. Only the immediate in the AArch64 MOV W22 instruction at file offset 0xdcf98 changes. The 32-bit library stays unchanged.

On one CPH1920 with SIM 1 and USB attached, the busiest RfxSender_11 thread went from about 3153 to 474 scheduled runs per second across separate screen-off samples. SIM 1 voice and VoLTE were tested. Carrier video calling and a second SIM remain unverified. The increased retry interval could delay carrier video messages. No battery-life gain was measured.

Original 64-bit library SHA-256: `4b124c21aa91f72cfaa134caa381869ab74d7602a6c3025f42eafc4d814cdc08`
Tested 64-bit library SHA-256: `ff65fcb5878009b6155e9f6a43e572ca78f0003a10b5d46121bc02886a464d77`
