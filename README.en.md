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

Source: `/system` of a **JCAC10003** unit on firmware **V1.1.21R7** (2024-05-07). Other firmware: redo it from your
unit with the tree's `extract-files.sh` (versions may differ).

| File | Purpose | SHA-1 (start) |
|---|---|---|
| `proprietary/lib/libGdmaScalerPipe.so` | JPEG (needed by `libJpgDecPipe.so`) | `b1fd710ea087` |
| `proprietary/lib/libJpgDecPipe.so` | hardware JPEG decoding (`libmhalImageCodec.so`) | `8567961227f8` |
| `proprietary/lib/libJpgEncPipe.so` | hardware JPEG encoding (camera: `libcam.*`, `libfeatureio.so`) | `9f458d01af7f` |
| `proprietary/lib/libMFICoprocessor.so` | Apple MFi chip (`libcoprocessor.so`, `libiapimpl.so`) | `c42106f5a596` |
| `proprietary/lib/libSwJpgCodec.so` | software JPEG (needed by `libJpgDecPipe.so`) | `5f28fa8731fa` |
| `proprietary/lib/libaed.so` | MediaTek crash reports (camera libraries `libcamdrv`, `libfeatureio`, `libimageio`, `libudf`) | `b3aa170a98d7` |
| `proprietary/lib/libaudiocustparam.so` | USB audio HAL (`audio.usb.ac8227l.so`): audio parameters in NVRAM | `299db39a2d72` |
| `proprietary/lib/libaudioprimarydevicehalifclient.so` | audio HAL client (`mtk-rilproxy.so`) | `3944733f008c` |
| `proprietary/lib/libaudiotoolkit.so` | primary audio HAL and audio engineering mode | `096222cddc58` |
| `proprietary/lib/libblisrc.so` | resampler of the primary audio HAL | `7b1b124a1646` |
| `proprietary/lib/libcustom_nvram_mtk.so` | NVRAM (needed by `libaudiocustparam.so`) | `ea2a4c4718f6` |
| `proprietary/lib/libdecrypt_vendor.so` | CarPlay / iAP2 (`vendor.autochips.hardware.iap@1.0` service, `libiapimpl.so`) | `58ed3e64fbc8` |
| `proprietary/lib/libmhalImageCodec.so` | OMX video decoder (`libMtkOmxVdecEx.so`) | `43410a3db2dd` |
| `proprietary/lib/libmrdump.so` | needed by `libaed.so` | `a2ca441171d0` |
| `proprietary/lib/libmtk_drvb_sys.so` | needed by `libblisrc.so` | `96e85a55ee33` |
| `proprietary/lib/libnvram_mtk.so` | NVRAM | `c1116088d6de` |
| `proprietary/lib/libnvram_platform_mtk.so` | NVRAM | `c02e7c0a8e0a` |
| `proprietary/lib/libnvram_sec_mtk.so` | NVRAM | `17f0750d0b2b` |
| `proprietary/lib/libuniversal_utils.so` | CarPlay / iAP2 (iap service, `libcoprocessor.so`, `libiapimpl.so`) | `ab404bc487ca` |
| `proprietary/lib/vendor.autochips.hardware.audio@1.0.so` | HIDL interface of the Autochips audio service | `1a8d21ad75c8` |
| `proprietary/lib/vendor.autochips.hardware.dvr@1.0.so` | HIDL interface of the DVR service (camera recording) | `78a6cba471aa` |
| `proprietary/lib/vendor.autochips.hardware.iap@1.0.so` | HIDL interface of the iAP2 / CarPlay service | `a58e763fc9cb` |
| `proprietary/lib/vendor.autochips.hardware.metalogo@1.0.so` | HIDL interface of the metalogo service (MetaZone, logo; used by `libMFICoprocessor.so`) | `2bd337e97b6f` |
| `proprietary/lib/vendor.autochips.hardware.usb@1.1.so` | HIDL interface of the Autochips USB service | `2b7607425594` |
| `proprietary/lib/vendor.mediatek.hardware.dfps@1.0.so` | dfps HIDL interface (`libperfservice.so`) | `650fa705e0ae` |
| `proprietary/lib/vendor.mediatek.hardware.keymaster_attestation@1.0.so` | keymaster attestation HIDL interface | `d7e460a9f84b` |

List found with `readelf` on every ELF of the stock vendor: `NEEDED` libraries missing from the vendor and from AOSP,
then their own `NEEDED`.

## Redo from your unit

From the top of the LineageOS sources, unit connected with adb root (or a folder holding `system/`):

```bash
device/alps/8227l_demo/extract-files.sh
```
