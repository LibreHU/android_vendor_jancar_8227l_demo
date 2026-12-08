# android_vendor_jancar_8227l_demo

*Français : [README.md](README.md)*

`/system`-side proprietary files for **LineageOS 15.1 / 16.0** on the Jancar **JCAC10003** head unit (Autochips
AC8227L), to put in `vendor/jancar/8227l_demo`. Tree: [android_device_alps_8227l_demo](https://github.com/LibreHU/android_device_alps_8227l_demo),
branches `lineage-15.1` and `lineage-16.0`. Makefiles written by the tree's `setup-makefiles.sh` (LineageOS
`extract_utils.sh`).

The **vendor** partition stays the stock one, on the unit: it is neither rebuilt nor in this repository. This
repository only holds the stock `/system` libraries that this vendor loads (Android 8.1 "VNDK-lite" vendor: its
libraries read `/system/lib`) and that LineageOS does not build.

## Content

Source of this first set: `/system` of the Jancar **JCAC10S08 V1.0.05R5** firmware (AC8227L, April 2020), same
`ac8227l` platform. Redo it from your unit's `/system` (JCAC10003) with the tree's `extract-files.sh`: versions may
differ.

| File | Purpose | SHA-1 (start) |
|---|---|---|
| `proprietary/lib/libGdmaScalerPipe.so` | JPEG (needed by `libJpgDecPipe.so`) | `b1fd710ea087` |
| `proprietary/lib/libJpgDecPipe.so` | hardware JPEG decoding (`libmhalImageCodec.so`) | `8567961227f8` |
| `proprietary/lib/libJpgEncPipe.so` | hardware JPEG encoding (camera: `libcam.*`, `libfeatureio.so`) | `9f458d01af7f` |
| `proprietary/lib/libSwJpgCodec.so` | software JPEG (needed by `libJpgDecPipe.so`) | `5f28fa8731fa` |
| `proprietary/lib/libaudiocustparam.so` | USB audio HAL (`audio.usb.ac8227l.so`): audio parameters in NVRAM | `060f52f1376b` |
| `proprietary/lib/libaudioprimarydevicehalifclient.so` | audio HAL client (`mtk-rilproxy.so`) | `3944733f008c` |
| `proprietary/lib/libaudiotoolkit.so` | primary audio HAL and audio engineering mode | `096222cddc58` |
| `proprietary/lib/libblisrc.so` | resampler of the primary audio HAL | `7b1b124a1646` |
| `proprietary/lib/libcustom_nvram_mtk.so` | NVRAM (needed by `libaudiocustparam.so`) | `04e0e0df5d8f` |
| `proprietary/lib/libmhalImageCodec.so` | OMX video decoder (`libMtkOmxVdecEx.so`) | `43410a3db2dd` |
| `proprietary/lib/libmtk_drvb_sys.so` | needed by `libblisrc.so` | `96e85a55ee33` |
| `proprietary/lib/libnvram_mtk.so` | NVRAM | `c1116088d6de` |
| `proprietary/lib/libnvram_platform_mtk.so` | NVRAM | `c02e7c0a8e0a` |
| `proprietary/lib/libnvram_sec_mtk.so` | NVRAM | `17f0750d0b2b` |
| `proprietary/lib/vendor.autochips.hardware.audio@1.0.so` | HIDL interface of the Autochips audio service | `d2473a90c8e2` |
| `proprietary/lib/vendor.autochips.hardware.dvr@1.0.so` | HIDL interface of the DVR service (camera recording) | `b6353f0a3cbf` |
| `proprietary/lib/vendor.autochips.hardware.usb@1.1.so` | HIDL interface of the Autochips USB service | `47fac07a7804` |
| `proprietary/lib/vendor.mediatek.hardware.dfps@1.0.so` | dfps HIDL interface (`libperfservice.so`) | `10cccd7225e6` |
| `proprietary/lib/vendor.mediatek.hardware.keymaster_attestation@1.0.so` | keymaster attestation HIDL interface | `84cfaceaff47` |

List found with `readelf` on every ELF of the stock vendor: `NEEDED` libraries missing from the vendor and from AOSP,
then their own `NEEDED`.

## Redo from your unit

From the top of the LineageOS sources, unit connected with adb root (or a folder holding `system/`):

```bash
device/alps/8227l_demo/extract-files.sh
```
