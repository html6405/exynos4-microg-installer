# Exynos4 microG installer

## Choose your microG variant for a Vanilla ROM

- **[microG with the original Google Play Store](https://github.com/html6405/exynos4-microg-installer/releases/tag/v0.1.0-unified-preview3)** — flash `Exynos4-microG-Phonesky-unified.zip`. Preview 3 adds GT-N7100 on LineageOS 21. GT-N5120 on LineageOS 23.2 was first tested with [Phonesky Preview 2](https://github.com/html6405/exynos4-microg-installer/releases/tag/v0.1.0-phonesky-unified-preview2).
- **[microG Services with Companion](https://github.com/html6405/exynos4-microg-installer/releases/tag/v0.1.0-unified-preview3)** — flash `Exynos4-microG-Services-unified.zip` and install the separate Companion APK as a normal Android app. Companion is a placeholder for apps that check for the Play Store.

Both recovery ZIPs include all nine models. Choose by store preference. The installer checks the model, ROM and partition layout in TWRP.

| LineageOS | Models included in both ZIPs |
| --- | --- |
| 21 (Android 14) | GT-I9300, GT-N7100, GT-N7105 |
| 23.2 (Android 16) | GT-N5100, GT-N5110, GT-N5120, GT-N8000, GT-N8010, GT-N8020 |

Download either variant from [Unified Preview 3](https://github.com/html6405/exynos4-microg-installer/releases/tag/v0.1.0-unified-preview3). Only the GT-N7100 was retested for this preview. See the profile matrix in the matching source supplement for supported recovery versions and partition sizes. Back up your data, verify SHA256SUMS and boot Vanilla fully once before installing the add-on in TWRP. The installer does not repartition or format your device.

## GT-N7100 (Galaxy Note II 3G) on LineageOS 21

Choose one variant from [Unified Preview 3](https://github.com/html6405/exynos4-microg-installer/releases/tag/v0.1.0-unified-preview3). The tested setup used HTML6405 LineageOS 21 build `20261225.080659`, TWRP 3.6.0_9-0 and bootloader N7100XXUFNE1. GT-N7105 uses a separate device profile.

Both GT-N7100 units we checked already had a **2 GiB SYSTEM partition**. The tested LineageOS 21 ROM writes a **1.5 GiB ext4 filesystem** into that partition. No repartitioning was needed.

1. Back up your data and boot Vanilla fully once. Return to TWRP.
2. Check the physical SYSTEM partition size. If it is smaller than 2 GiB, stop. The tested profile requires exactly 2 GiB. Never flash a partition layout for another model.
3. If the filesystem is smaller than the partition, use **Wipe → Advanced Wipe → select only System → Repair or Change File System → Resize File System**. Do not swipe to wipe or format System. On the test phone we used `resize2fs` in TWRP with SYSTEM unmounted.
4. Check free space on the mounted SYSTEM filesystem. Allow at least **196 MiB** for Services with Companion or **278 MiB** for the Play Store variant, including the installer reserve. Flash the matching add-on. For the Services variant, install Companion separately in Android.

**After a LineageOS 21 ROM update (including OTA):** The tested ROM rewrites SYSTEM and restores the smaller filesystem. Plan to repeat the resize and reflash the same microG variant. Automatic preservation is unsupported on this build. Check the target ROM's compatibility first. Reinstallation with retained microG data is unverified. If the installer rejects existing packages or data, save the recovery log and stop.

## Legacy Companion r4 for LineageOS 23.2

The instructions below apply only to the older r4 package.


Optional TWRP add-on for HTML6405's Vanilla LineageOS 23.2 (Android 16, ARM32).
It installs upstream microG Services 0.3.18.252432 and Companion as privileged
apps. The optional legacy GSF Proxy is omitted. Companion is the microG store
placeholder. Runtime grants and Google registration remain user choices.

## Compatibility and installation

- Tested on GT-N8010 with TWRP 3.7.0_9-0 and the published LineageOS 23.2 build
  1795348601. The writer also recognizes GT-N8000, but this installer has not
  been tested there. GT-N8013 is covered only if Recovery reports GT-N8010
  and all layout/ROM checks pass. No physical N8013 test was performed.
- Install only alongside a matching Vanilla ROM with 2 GiB SYSTEM and an
  accessible, supported /data layout. Back up your device. The installer
  refuses existing microG/GApps packages or leftover package data. For fresh
  ROM installation, flash Vanilla, boot it once to initialize Android package
  state, then return to TWRP to install the add-on. Legacy TWRP without a crypto
  property needs readable `/data/system/packages.xml` for its safety check;
  before the first boot, a fresh/reset installation can correctly be refused.
  Do not fabricate package state or bypass the check. You can also install it
  over a compatible existing Vanilla setup that passes
  the same clean-state checks. Keep the recovery log if installation refuses.
- For the experimental [microG with the original Play Store (Phonesky r7)](https://github.com/html6405/exynos4-microg-installer/releases/tag/v0.1.0-phonesky-r7),
  use the same first-boot sequence if legacy TWRP reports
  `legacy crypto proof requires readable package state` after a clean flash or
  factory reset. A [GT-N8010 community report](https://github.com/html6405/n80xx-repartition/issues/1#issuecomment-7209853265)
  confirmed installation, Google sign-in and a Play Store app install after
  that sequence. Installing the ROM and add-on in the same TWRP session
  remains unverified for this setup.
- Download the r4 ZIP and its SHA-256 sidecar from Releases. Verify the digest
  before handing this unsigned Recovery ZIP to TWRP. The APKs inside retain
  upstream signatures. Once Android starts, open microG Settings and run
  Self-Check. An absent GSF Proxy is expected.
- The transaction keeps its rollback journal and recovery helper under
  `/data/local/tmp/exynos4-google-services-recovery/`. Preserve this directory
  and the Recovery log after an error. If Recovery reports incomplete rollback,
  stay in Recovery and recover using the verified backup or the logged helper
  for that exact transaction.

## What passed

The published ZIP matches the tested installer byte for byte. GT-N8010 passed
clean TWRP installation, an Enforcing boot, spoofing and package-signature
checks, 14 privileged permission grants, and local AVC/AAC playback. During two
consecutive TWRP installations of the same published Vanilla ROM, all add-on
file hashes, package IDs and compared permission grants survived. Recovery was
unchanged, and microG Settings opened after the second boot.

Updates to a different ROM version, app-private data contents, Google sign-in,
push delivery and Play Integrity are outside this test evidence. LineageOS 21
requires a separate installer and validation.

## Source and inputs

This repository archives the exact reviewed r4 writer template and packaging
scripts, the host fixture results, and the package manifests. The original
scripts retain their checkout-relative paths and Android SDK requirements.
The release ZIP itself includes the generated writer and exact file table.
The standalone SHA-256 file is the tested binary reference.

- [microG release and corresponding source](https://github.com/microg/GmsCore/releases/tag/v0.3.18.252432).
  Exact APK versions, original URLs, signing certificate digest and payload
  hashes are recorded in `payload-manifest.json`.
- [Pinned MindTheGapps release](https://github.com/MindTheGapps/16.0.0-arm/releases/tag/MindTheGapps-16.0.0-arm-20261023_034858)
  supplies the unmodified static ARM toybox used by the Recovery writer.
  No Google APKs from that archive are included.
  [Toybox source](https://github.com/landley/toybox).
- Upstream license texts are in `upstream/`. In-archive TEST and UNVERIFIED
  annotations predate device testing and remain part of the exact verified r4
  bytes. This README records the later results.
