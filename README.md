# android_vendor_jancar_8227l_demo

*English: [README.en.md](README.en.md)*

Fichiers propriétaires côté `/system` pour **LineageOS 15.1 / 16.0** sur l'autoradio Jancar **JCAC10003** (Autochips
AC8227L), à placer dans `vendor/jancar/8227l_demo`. Arbre : [android_device_alps_8227l_demo](https://github.com/LibreHU/android_device_alps_8227l_demo),
branches `lineage-15.1` et `lineage-16.0`. Makefiles écrits par `setup-makefiles.sh` de l'arbre (`extract_utils.sh` de
LineageOS).

La partition **vendor** reste celle du stock, sur l'unité : elle n'est ni reconstruite ni dans ce dépôt. Ce dépôt ne
contient que les bibliothèques du `/system` stock que ce vendor charge (vendor « VNDK-lite » d'Android 8.1 : ses
bibliothèques lisent `/system/lib`) et que LineageOS ne construit pas.

## Contenu

Source : `/system` d'une unité **JCAC10003** en firmware **V1.1.21R7** (07/05/2024). Autre firmware : refaire depuis
votre unité avec `extract-files.sh` de l'arbre (les versions peuvent différer).

| Fichier | Rôle | SHA-1 (début) |
|---|---|---|
| `proprietary/lib/libGdmaScalerPipe.so` | JPEG (dépendance de `libJpgDecPipe.so`) | `b1fd710ea087` |
| `proprietary/lib/libJpgDecPipe.so` | décodage JPEG matériel (`libmhalImageCodec.so`) | `8567961227f8` |
| `proprietary/lib/libJpgEncPipe.so` | encodage JPEG matériel (caméra : `libcam.*`, `libfeatureio.so`) | `9f458d01af7f` |
| `proprietary/lib/libMFICoprocessor.so` | puce MFi d'Apple (`libcoprocessor.so`, `libiapimpl.so`) | `c42106f5a596` |
| `proprietary/lib/libSwJpgCodec.so` | JPEG logiciel (dépendance de `libJpgDecPipe.so`) | `5f28fa8731fa` |
| `proprietary/lib/libaed.so` | rapports de plantage MediaTek (bibliothèques caméra `libcamdrv`, `libfeatureio`, `libimageio`, `libudf`) | `b3aa170a98d7` |
| `proprietary/lib/libaudiocustparam.so` | HAL audio USB (`audio.usb.ac8227l.so`) : paramètres audio en NVRAM | `299db39a2d72` |
| `proprietary/lib/libaudioprimarydevicehalifclient.so` | client du HAL audio (`mtk-rilproxy.so`) | `3944733f008c` |
| `proprietary/lib/libaudiotoolkit.so` | HAL audio principal et mode ingénieur audio | `096222cddc58` |
| `proprietary/lib/libblisrc.so` | rééchantillonneur du HAL audio principal | `7b1b124a1646` |
| `proprietary/lib/libcustom_nvram_mtk.so` | NVRAM (dépendance de `libaudiocustparam.so`) | `ea2a4c4718f6` |
| `proprietary/lib/libdecrypt_vendor.so` | CarPlay / iAP2 (service `vendor.autochips.hardware.iap@1.0`, `libiapimpl.so`) | `58ed3e64fbc8` |
| `proprietary/lib/libmhalImageCodec.so` | décodeur vidéo OMX (`libMtkOmxVdecEx.so`) | `43410a3db2dd` |
| `proprietary/lib/libmrdump.so` | dépendance de `libaed.so` | `a2ca441171d0` |
| `proprietary/lib/libmtk_drvb_sys.so` | dépendance de `libblisrc.so` | `96e85a55ee33` |
| `proprietary/lib/libnvram_mtk.so` | NVRAM | `c1116088d6de` |
| `proprietary/lib/libnvram_platform_mtk.so` | NVRAM | `c02e7c0a8e0a` |
| `proprietary/lib/libnvram_sec_mtk.so` | NVRAM | `17f0750d0b2b` |
| `proprietary/lib/libuniversal_utils.so` | CarPlay / iAP2 (service iap, `libcoprocessor.so`, `libiapimpl.so`) | `ab404bc487ca` |
| `proprietary/lib/vendor.autochips.hardware.audio@1.0.so` | interface HIDL du service audio Autochips | `1a8d21ad75c8` |
| `proprietary/lib/vendor.autochips.hardware.dvr@1.0.so` | interface HIDL du service DVR (enregistrement caméra) | `78a6cba471aa` |
| `proprietary/lib/vendor.autochips.hardware.iap@1.0.so` | interface HIDL du service iAP2 / CarPlay | `a58e763fc9cb` |
| `proprietary/lib/vendor.autochips.hardware.metalogo@1.0.so` | interface HIDL du service metalogo (MetaZone, logo ; utilisée par `libMFICoprocessor.so`) | `2bd337e97b6f` |
| `proprietary/lib/vendor.autochips.hardware.usb@1.1.so` | interface HIDL du service USB Autochips | `2b7607425594` |
| `proprietary/lib/vendor.mediatek.hardware.dfps@1.0.so` | interface HIDL dfps (`libperfservice.so`) | `650fa705e0ae` |
| `proprietary/lib/vendor.mediatek.hardware.keymaster_attestation@1.0.so` | interface HIDL de l'attestation keymaster | `d7e460a9f84b` |

Liste trouvée avec `readelf` sur chaque ELF du vendor stock : bibliothèques `NEEDED` absentes du vendor et
d'AOSP, puis leurs propres `NEEDED`.

## Refaire depuis votre unité

Depuis la racine des sources LineageOS, unité branchée en adb root (ou un dossier contenant `system/`) :

```bash
device/alps/8227l_demo/extract-files.sh
```
