# AGENTS.md

## Project goal

Bring the Motorola Moto G23 **XT2333-3** (`penangf`, MediaTek MT6768) to
a clean, Google-free Android system, preferably a device-compatible
LineageOS-based build or GSI, with **no Google Apps, Google Play
Services, Google Services Framework, Play Store, or Google account
dependency**.

Preserve Motorola/MediaTek vendor support and the phone's hardware
functionality. Prefer a ROM that already includes sensible AOSP defaults
(browser, WebView, keyboard, dialer, contacts, messaging, clock, etc.)
rather than a bare image that requires extensive manual app replacement.

This is a cautious device-maintenance and ROM research project. Do not
trade a recoverable working phone for a speculative flash.

## Working rules

1.  **No destructive operation without explicit review.** Do not unlock,
    erase, format, flash, repartition, or run vendor flashing scripts
    until the exact operation, target partition, compatibility, and
    recovery path have been reviewed.
2.  **Preserve stock firmware and device-unique data first.** A
    downloadable firmware archive is not a substitute for backups of
    device-specific partitions.
3.  Never assume a generic MediaTek procedure applies to this device.
    Establish the exact supported mode, tool, DA/auth requirements, and
    readback method before attempting partition backups.
4.  Never flash a preloader, bootloader, `vbmeta`, modem, `super`, or
    other partition merely because a similarly named image exists in an
    archive.
5.  Do not assume the current slot, inactive slot, dynamic-partition
    layout, or A/B image compatibility. Confirm actual device state and
    package behavior.
6.  Treat third-party firmware mirrors and community ROMs as untrusted
    until provenance, checksums/signatures, device variant, build, and
    installation instructions are verified.
7.  Do not publish device-specific secrets or identifiers unnecessarily.
    Keep full SoC ID, generated unlock key, IMEI, serial number, and
    calibration data local.
8.  Use read-only diagnostics first. Record command output and date.
    Redact serial numbers and sensitive identifiers before sharing.
9.  Distinguish confirmed observations from hypotheses, community
    claims, and unverified prior advice.
10. Do not indiscriminately remove all `com.google.*` packages from
    stock Android. Many are Android platform modules, overlays,
    carrier/emergency/network components, or essential providers.

## Confirmed device baseline

-   Manufacturer/model: Motorola moto g23, **XT2333-3**
-   Device codename: `penangf`
-   Product: `penangf_gpn`
-   Hardware: MediaTek **MT6768**
-   Hardware revision: `PVT`
-   Android: 13
-   Build/display ID: `THA33.31-32`
-   Incremental: `91`
-   Fingerprint:
    `motorola/penangf_gpn/penangf:13/THA33.31-32/91:user/release-keys`
-   Carrier/channel properties: `ro.carrier=teleu`, `ro.oem.key1=teleu`
-   Current slot observed in Android and Fastboot: **B** (`_b`)
-   Bootloader: **locked** (`fastboot getvar unlocked` -\> `no`)
-   Fastboot mode: bootloader Fastboot (`is-userspace=no`), not
    FastbootD
-   A/B updates: enabled
-   Virtual A/B: enabled
-   Dynamic partitions: enabled
-   `fastboot getvar product` -\> `penangf`
-   `fastboot oem get_key` responds successfully and prints a
    device-specific value. Keep the full value private.

The OEM unlocking toggle being available in Developer Options is not
proof that the bootloader is unlocked or that Motorola officially
supports unlocking.

## User/data status

The phone was gifted by a family member. The previous owner was asked to
save their data, sign out of Google, and factory-reset it. It was then
initially set up only enough to enable ADB and collect diagnostics. The
user reports no personal data remains and does not need personal-data
preservation.

**Firmware and device-unique data have not been backed up.** This is the
current critical blocker before unlocking or flashing.

## Stock firmware candidate downloaded

Local filename: `penangf-stock.zip`

Original archive name:
`penangf_g_user_13_THAS33.31-32-1_release-keys.zip`

Source directory:
`https://mirrors.lolinet.com/firmware/lenomola/2023/penangf/official/TELEU/`

Observed SHA-256:
`2a8bbace44655eca4409b4947920850df619e2824308f358c73d79a320394478`

Archive size: approximately 3.2 GiB downloaded; ZIP listing reports
6,935,442,661 bytes uncompressed across 44 entries.

`unzip -t` completed with:
`No errors detected in compressed data of penangf-stock.zip.`

This proves ZIP structural/CRC integrity only. It does **not**
authenticate the archive or prove that it matches the installed
firmware.

### Firmware match caveat

Installed build is `THA33.31-32`; candidate archive name is
`THAS33.31-32-1`. Device/channel family appears promising (`penangf`,
`TELEU`, `XT2333-3`), but exact compatibility is **not yet
established**. Do not call this an exact stock backup or verified
restore package until package metadata, provenance, target variant, and
version relationship are checked.

### Archive contents observed

Notable files include: - `boot.img`, `dtbo.img`, `super.img`,
`vendor.img` - `vbmeta.img`, `vbmeta_system.img`, `vbmeta_vendor.img` -
`md1img.img`, `spmfw.img`, `scp.img`, `sspm.img`, `gz.img`, `lk.img`,
`tee.img` - several preloader variants (`preloader_penangf.bin`,
`preloader.img`, `preloader_emmc.img`, `preloader_raw.img`,
`preloader_ufs.img`) - `logo.bin`, `userdata.img`, `super_empty.img`,
`system_other.img` - MediaTek scatter files and APDB files -
`download_V1.0.1-PN4G.bat` - `APNV_Unlock/unlock_elable.img` and an APNV
scatter file - `Checksum.ini`, checksum utility binaries/libraries

The archive's Windows batch script issues Fastboot writes to `_a`
partitions, flashes `super`, erases `userdata`, and optionally flashes
`userdata.img`; it then reboots. It does not constitute a safe generic
restore procedure for this phone's currently active slot B. **Never run
it as-is.** It also contains a preloader flash command, which is
especially high risk.

The scatter header declares platform `MT6768`, project `penangf`,
storage `EMMC`. Its partition map includes device-specific areas such as
`nvdata`, `nvcfg`, `persist`, `proinfo`, `nvram`, `rfcal`, `cid`, and
other partitions. The scatter map must not be assumed to match the
actual handset layout without independent comparison. The archive
contains no raw backup of this handset's unique partition contents.

The scatter text includes A/B partition names and a `super` entry. The
provided batch script targets many `_a` partitions only. Do not infer
that the script restores both slots or that it is compatible with
Virtual A/B/dynamic partition state.

## Google software inventory findings

A prior inventory found 231 packages total and 87 entries in a
Google-related package list. Those 87 are not all proprietary Google
applications: the list includes Android platform modules, overlays,
providers, and carrier/emergency/network components.

Examples of Google consumer apps present included: - Files by Google,
Calendar, Contacts, Wellbeing, Assistant, Gmail, Meet - Google Clock,
Calculator, Wallpapers, YouTube Music, YouTube, Maps, Drive/Docs,
Photos - Android Auto, Google Messages, Google TTS, Google Search app,
Gboard, Google Dialer - Other candidates requiring individual review:
Pixel customization, carrier Wi-Fi, Turbo, TalkBack, AR Core,
print-service recommendation

Google framework/infrastructure packages observed included: -
`com.google.android.gms` (Google Play Services) -
`com.google.android.gsf` (Google Services Framework) -
`com.android.vending` (Play Store) -
`com.google.android.onetimeinitializer` -
`com.google.android.partnersetup` -
`com.google.android.gmsintegration` -
`com.google.android.gms.location.history` -
`com.google.android.gms.supervision` - `com.google.android.feedback` -
`com.google.android.configupdater` - `com.google.mainline.telemetry` -
`com.google.mainline.adservices` - `com.google.android.adservices.api` -
`com.google.android.ondevicepersonalization.services` -
`com.google.android.as`, `com.google.android.as.oss` -
`com.google.android.sdksandbox`

Do not remove these as a blanket set on stock. Classify each package by
role and dependencies. Retain Android platform essentials such as
Permission Controller, MediaProvider, DocumentsUI, Package Installer,
Ext Services/Shared, NetworkStack, captive portal, Wi-Fi/connectivity
resources, Cell Broadcast, IMS/carrier components, Setup Wizard, Module
Metadata, and required overlays. The currently installed WebView
provider is `com.google.android.webview` version `104.0.5112.97`; do not
remove it until a working replacement is installed and selected.

Motorola and MediaTek packages also need a separate audit. Do not remove
vendor/system components casually.

## Roadmap

### Stage 1 --- Device and firmware identification

**Status: complete for initial read-only identification.** - Record
model, codename, SoC, build, channel, slot, bootloader state. -
Inventory packages and WebView. - Obtain Fastboot diagnostics.

### Stage 2 --- Stock firmware and device-specific backup

**Status: in progress; current stage.** - Validate the downloaded
archive's provenance and exact XT2333-3 / TELEU / build compatibility. -
Inspect package metadata, scatter, checksums, and flashing scripts
without executing them. - Determine a safe, supported way to back up
device-unique partitions while bootloader remains locked, if possible. -
Prioritize `nvram`, `nvdata`, `nvcfg`, `persist`, `proinfo`, `rfcal`,
`cid`, and any other device-specific calibration/identity partitions.
Confirm exact names and readback support rather than blindly using the
archive scatter. - Preserve the original downloaded archive and record
its hash separately from any trusted vendor checksum. - Establish a
credible stock recovery path before unlocking.

### Stage 3 --- Unlock feasibility

**Not started.** - Verify the community-documented `penangf` unlock
method against primary source material and exact variant/build. - Treat
the observed `fastboot oem get_key` response as evidence the command
exists, not proof that the entire unlock method is safe or applicable. -
Any claimed SoC-ID-to-key algorithm must be independently verified from
the original research/source code. Do not rely solely on prior chat
assertions. - Confirm the exact unlock command and its wipe behavior. Do
not execute until Stage 2 is satisfactory.

### Stage 4 --- ROM research

**Research direction selected; verification in progress.** Primary target: the unofficial device-specific LineageOS 21 build announced for `penangf` in the Moto G23 / XT2333-3 4PDA discussion (post #342, attributed to HollowAOSP; build dated 2025-10-12). GSI is fallback only. This is not official LineageOS, and the actual package and installation procedure have not yet been verified. - Find device-specific LineageOS builds and GSIs;
verify maintainer, source, release, checksums, installation
instructions, required firmware/vendor base, kernel/boot image, vbmeta
handling, and recovery method. - Distinguish official device-specific
LineageOS from unofficial community builds and generic GSIs. - Verify
support for `penangf` / XT2333-3 / TELEU and Android 13 vendor
firmware. - Check A/B, Virtual A/B, dynamic partition, AVB, encryption,
and fastbootd requirements. - Prefer a no-GApps image with usable AOSP
defaults and an included supported WebView. - Do not assume all hardware
works merely because a GSI boots.

### Stage 5 --- Installation planning and execution

**Not started.** - Produce an exact, reviewed, reversible command plan
for this device and selected ROM. - Confirm backup/recovery media and
host-side files. - Unlock only after explicit user approval and
acceptance of the data wipe. - Flash only documented partitions and
exact images; avoid generic scripts and unnecessary preloader/modem
writes.

### Stage 6 --- Post-install validation

**Not started.** Test calls, SMS, mobile data, Wi-Fi, Bluetooth,
cameras, GPS, fingerprint, NFC (if present), audio, sensors, USB,
encryption, updates, battery behavior, and any essential apps. Verify
absence of GApps/GMS/GSF/Play Store and verify
WebView/browser/keyboard/default app availability.

## Current stage and immediate next actions

**Current stage: Stage 2 — stock firmware candidate inspection and recovery planning, with Stage 4 ROM research now prioritized around unofficial LineageOS 21. No unlock or flash has occurred.**

The user has supplied the archive's batch script, checksum config,
scatter header, and partition map. The batch script targets `_a` images,
flashes `super`, erases userdata, and flashes a preloader; it is not safe
to run as-is. The scatter identifies
MT6768 / `penangf` / EMMC. Selected partition sizes have now been compared
with live handset symlink targets and match structurally. ADB shell cannot
read the sensitive raw partitions. Archive integrity passed, but authenticity
and exact build compatibility remain open.

Historical next-work list: the host-side image signature/size inspection
and LP metadata inspection have since been completed. Current priorities are
listed in the revised findings at the end of this file: verify the unofficial
LineageOS 21 package and LOSR procedure, verify the community unlock method
from primary sources, and continue resolving a trustworthy stock restore
path and device-unique backup strategy. Do not improvise SP Flash Tool /
MTKClient operations or bypass authentication.

## Safety / prohibited shortcuts

-   Do not run `download_V1.0.1-PN4G.bat`.
-   Do not flash `APNV_Unlock/unlock_elable.img`.
-   Do not flash any preloader variant.
-   Do not issue `fastboot flashing unlock`, `fastboot oem key`, erase,
    format, or partition writes yet.
-   Do not assume the archive's `_a` flashing commands are suitable for
    current slot B.
-   Do not use `pm uninstall` against all `com.google.*` packages.
-   Do not treat a successful ZIP test or locally computed SHA-256 as
    proof of vendor authenticity.

## New findings recorded 2026-12-18

### Live block-node access and permissions

The handset's live `/dev/block/by-name` symlinks were enumerated over ADB.
Selected actual mappings include:

- `boot_a` -> `/dev/block/mmcblk0p28`; `boot_b` -> `/dev/block/mmcblk0p57`
- `vbmeta_a/b` -> `mmcblk0p8` / `mmcblk0p11`
- `vbmeta_system_a/b` -> `mmcblk0p9` / `mmcblk0p12`
- `vbmeta_vendor_a/b` -> `mmcblk0p10` / `mmcblk0p13`
- `nvcfg` -> `mmcblk0p16`; `nvdata` -> `mmcblk0p17`
- `persist` -> `mmcblk0p18`; `proinfo` -> `mmcblk0p33`
- `nvram` -> `mmcblk0p35`; `rfcal` -> `mmcblk0p36`; `cid` -> `mmcblk0p37`
- `super` -> `mmcblk0p62`; `userdata` -> `mmcblk0p63`
- `preloader_a` -> `/dev/block/mmcblk0boot0`; `preloader_b` ->
  `/dev/block/mmcblk0boot1`
- Separate `preloader_raw_a/b` aliases point to `/dev/block/mapper/pl_a`
  and `/dev/block/mapper/pl_b` respectively.

This list is a subset; consult the conversation's captured full listing if
additional entries are needed. The `preloader_*` names refer to distinct
eMMC boot-region and mapper representations; do not read/write them casually
or treat them as interchangeable.

ADB diagnostics show `uid=2000(shell)`, SELinux context `u:r:shell:s0`, and
no accessible `su` command. Sensitive block nodes are inaccessible to this
user: `cid`, `nvcfg`, `nvdata`, `persist`, `rfcal`, and `super` appeared as
`root:root` mode `0600`; `nvram` and `proinfo` appeared as `root:system`
mode `0660`. `blockdev --getsize64` returned `Permission denied` for the
selected partitions; `/proc/partitions` was also denied. Do not attempt
permission changes or privilege bypass. No partition sizes were obtained
from the running handset and no raw partition data was read.

### Scatter/live-map comparison

The supplied `MT6768_Android_scatter.txt` header declares platform `MT6768`,
project `penangf`, storage `EMMC`. Selected partition sizes agree with the
scatter and live symlink map:

| Partition | Scatter size | Live block node |
|---|---:|---|
| `nvcfg` | 32 MiB | `mmcblk0p16` |
| `nvdata` | 64 MiB | `mmcblk0p17` |
| `persist` | 48 MiB | `mmcblk0p18` |
| `proinfo` | 3 MiB | `mmcblk0p33` |
| `nvram` | 64 MiB | `mmcblk0p35` |
| `rfcal` | 3 MiB | `mmcblk0p36` |
| `cid` | 128 KiB | `mmcblk0p37` |
| `super` | 8 GiB | `mmcblk0p62` |

This is a strong structural match, not proof of exact carrier/build match,
firmware authenticity, or image flashability. The live output gives symlink
targets only; it did not verify raw partition sizes/content.

The scatter has A/B partition entries. The candidate archive supplies
images for many A-side entries, while corresponding B-side entries are
`file_name: NONE` / `is_download: false`. `vendor_boot_a` and
`vendor_boot_b` are listed without supplied images. The included batch file
writes A-side partitions and `super`; the handset's active slot is B. Never
assume this script restores both slots or safely handles the handset's
Virtual A/B/dynamic-partition state.

### Checksum tool and vendor contents

`Checksum.ini`: `VERSION=V1`, `TOOL=v5.2228.00`,
`Change_ID=1697040440`, `CHECKSUM_SWITCH=1`; entries are short hexadecimal
values associated with the batch's image list. Treat these as vendor-tool
checksums, not cryptographic authentication. `CheckSum_Gen` was extracted
to `/tmp/penangf-CheckSum_Gen` and identified as a dynamically linked
x86-64 ELF (BuildID
`ce498b61853543a266c1452a13d1562126ea22c4`). Its strings reference
`libflashtool.so` and MediaTek scatter/Download Agent functions. It has not
been executed; algorithm is unknown.

The vendor installed-files listing includes Mali GLES libraries, MediaTek
radio/RIL components, camera HAL and sensor tuning, neural-network libraries,
Wi-Fi driver modules, and Widevine DRM. Preserve the matching vendor stack
when evaluating a system-only ROM/GSI approach; do not infer compatibility
from inventory alone.

### Historical next step (completed)

This was the next task before the image-format inspection. It has since been
completed: signatures and sizes were recorded, the required tools were found,
`super.img` was expanded for LP metadata inspection, and the separate
`vendor.img` / `system_other.img` files were compared byte-for-byte with
their corresponding logical extents. No unlock, flash, erase, format, or raw
partition read has occurred.

### Boot image / AVB / sparse-image findings (2026-12-18)

The user inspected archive image signatures and AVB metadata on NixOS.
Available tools: `file`, `simg2img`, `lpdump`, `unpack_bootimg`, `avbtool`.

Image signatures: `boot.img` = Android `ANDR`; `dtbo.img` = DTBO magic;
`super.img`, `vendor.img`, `system_other.img` = Android sparse magic;
all three vbmeta images = `AVB0`.

Sparse headers use 4096-byte blocks:
- `super.img`: 2,097,152 blocks = 8 GiB expanded; 8,174 chunks.
- `vendor.img`: 203,343 blocks = 832,892,928 bytes expanded; 21 chunks.
- `system_other.img`: 35,548 blocks = 145,604,608 bytes expanded; 9 chunks.
The expanded `super.img` size matches the scatter's 8 GiB `super` partition.

Boot image: header v2, page size 2048, kernel 11,348,094 bytes, ramdisk
12,002,863 bytes, DTB 116,032 bytes, header OS version 12.0.0, patch
2023-10, cmdline `bootopt=64S3,32N2,64N2 buildvariant=user`. Do not infer
system Android version from the boot-header OS-version field.

AVB: three vbmeta images use `SHA256_RSA2048`, minimum libavb 1.0,
rollback index 10, flags 0, release `avbtool 1.2.0`. Top-level vbmeta
chains `boot`, `vbmeta_system`, `vbmeta_vendor` and has a `dtbo` hash
descriptor. System vbmeta properties declare Android 13, fingerprint
`motorola/penangf_g/penangf:13/THAS33.31-32-1/130:user/release-keys`,
patch `2023-10-05`; hashtrees cover logical `product` and `system`.
Vendor vbmeta properties declare vendor OS 12, fingerprint
`motorola/vnd_penangf/penangf:12/THAS33.31-32-1/130:user/release-keys`,
patch `2023-10-05`; hashtree covers logical `vendor`. Preserve public-key
SHA-1 values in README if needed; no private keys are present/identified.

Important mismatch: handset build is `THA33.31-32`, incremental `91`,
fingerprint `motorola/penangf_gpn/penangf:13/THA33.31-32/91:user/release-keys`;
archive AVB system/product fingerprint is `motorola/penangf_g/penangf:13/THAS33.31-32-1/130:user/release-keys`, and vendor fingerprint uses
`motorola/vnd_penangf/.../130`. This does not conclusively prove
incompatibility, but exact carrier/build compatibility is unresolved.
Do not call the archive an exact build match or flash it as recovery until
this discrepancy is resolved.

Scatter has `vendor_boot_a/b` entries but no separate physical `vendor`
partition entry; `super` is the physical dynamic-partition container.
`vbmeta_vendor` authenticates logical partition `vendor`. A separate
sparse `vendor.img` exists in the ZIP, but the included batch script does
not flash it separately. Inspect LP metadata in `super.img` before
interpreting or using `vendor.img`; never flash it independently by
filename assumption.

Next: inspect LP metadata in `super.img` using installed tools, checking
free disk space first and avoiding a full 8 GiB conversion unless needed.
No unlock, flash, erase, format, or raw partition read has occurred.


## Follow-up findings and revised direction (2026-12-18 to 2026-12-20)

### Sparse-image conversion and logical-partition metadata

The user checked disk space before conversion. `df -h .` and `df -h /tmp` both showed `/dev/sda3`, with approximately 247 GiB available; `/tmp` is disk-backed, not RAM-backed.

`lpdump super.img` could not parse the Android sparse image directly and reported `Logical partition metadata has invalid geometry magic signature`. `simg2img super.img super.raw.img` succeeded and produced an approximately 8.0 GiB raw image. `lpdump super.raw.img` then succeeded.

The resulting metadata belongs to the **downloaded candidate archive**, not the live handset. It reported:
- Metadata version 10.2; metadata size 872 bytes; maximum metadata size 65,536 bytes.
- Metadata slot count 3; header flag `virtual_ab_device`.
- Physical `super` size 8,589,934,592 bytes (8 GiB).
- Groups `main_a` and `main_b`, each maximum size 8,587,837,440 bytes; default group maximum size 0.

Archive logical partition extents:

| Logical partition | Group | Extent sectors | Physical start sector | State |
|---|---|---:|---:|---|
| `product_a` | `main_a` | 4,631,512 | 2,048 | Non-empty |
| `product_b` | `main_b` | 0 | — | Empty |
| `system_a` | `main_a` | 4,927,672 | 4,634,624 | Non-empty |
| `system_b` | `main_b` | 284,384 | 9,564,160 | Non-empty, much smaller |
| `vendor_a` | `main_a` | 1,626,744 | 9,848,832 | Non-empty |
| `vendor_b` | `main_b` | 0 | — | Empty |

The metadata slot count 3 is not evidence of three Android boot slots. The header flag is consistent with Virtual A/B. The archive's B-side logical layout is asymmetric, but this must **not** be projected onto the live handset: the phone's `super` contents have not been read. In particular, do not claim the handset's active slot B is incomplete or damaged based on this archive.

### Byte-for-byte verification of duplicate image representations

The user expanded the separate sparse `vendor.img` and `system_other.img`, extracted the matching extents from `super.raw.img`, and compared them with `cmp`.

- `vendor.img`: 832,892,928 bytes expanded. `vendor_a`: 1,626,744 sectors × 512 bytes = 832,892,928 bytes.
- `system_other.img`: 145,604,608 bytes expanded. `system_b`: 284,384 sectors × 512 bytes = 145,604,608 bytes.
- `cmp vendor.raw.img vendor_a.extent.img` succeeded: `vendor images MATCH`.
- `cmp system_other.raw.img system_b.extent.img` succeeded: `system_other images MATCH`.

Thus, within this archive, `vendor.img` is byte-for-byte identical to the `vendor_a` logical extent, and `system_other.img` is byte-for-byte identical to the `system_b` logical extent. They are duplicate representations of logical partition contents, not separate physical partitions. This does not make them independent flash targets. Do not flash either image independently based on filename.

### Additional live Android / Treble / linker observations

A correctly sequenced, read-only ADB check confirmed:

| Property | Value |
|---|---|
| `ro.build.version.release` | `13` |
| `ro.build.version.sdk` | `33` |
| `ro.build.fingerprint` | `motorola/penangf_gpn/penangf:13/THA33.31-32/91:user/release-keys` |
| `ro.boot.slot_suffix` | `_b` |
| `ro.boot.dynamic_partitions` | `true` |
| `ro.virtual_ab.enabled` | `true` |
| `ro.treble.enabled` | `true` |
| `ro.product.cpu.abi` | `arm64-v8a` |
| `ro.vndk.version` | `31` |
| `ro.vendor.vndk.version` | Empty/unset |
| `ro.vendor.build.version.sdk` | `31` |
| `ro.product.first_api_level` | `33` |
| `ro.board.platform` | `mt6768` |

The VNDK/vendor SDK level 31 is an Android 12-era vendor compatibility clue while the running system is Android 13 / SDK 33. It does not prove compatibility with a specific GSI or ROM. Record `ro.vendor.vndk.version` as unset; do not infer a value.

`/system/etc/ld.config*` did not exist. The expected dynamic linker binaries were present:
- `/system/bin/linker` -> `/apex/com.android.runtime/bin/linker`
- `/system/bin/linker64` -> `/apex/com.android.runtime/bin/linker64`

The active linker configuration was found at `/linkerconfig/ld.config.txt`. Listing `/linkerconfig/` itself returned Permission denied for the shell user, but direct `ls -l` of the file and `grep` of its contents succeeded. The `[vendor]` section starts at line 584 and includes:
- `namespace.default.isolated = true`
- `namespace.default.visible = true`
- search paths `/odm/${LIB}`, `/vendor/${LIB}`, `/vendor/${LIB}/hw`, `/vendor/${LIB}/egl`
- permitted paths `/odm`, `/vendor`, `/system/vendor`
- namespace links `rs`, `system`, `vndk`, `com_android_neuralnetworks`

This is a conventional isolated vendor namespace. It is not a ROM compatibility verdict. No more linker deep dive is planned unless the selected ROM documentation requires it.

### Dedicated LineageOS 21 research lead

The user has selected a dedicated unofficial LineageOS 21 build for `penangf` as the primary target; a compatible GSI is a fallback only.

Research in the Moto G23 / XT2333-3 4PDA discussion identified an unofficial LineageOS 21.0 announcement at post #342:
- attributed to maintainer `HollowAOSP`;
- build date 2025-10-12;
- announcement date 2025-10-13;
- installation directed through LOSR (LineageOS Recovery);
- credits named CaffeineNoodle, smiley9000, Shomy, and Qiratdahaf.

A community LOSR/TWRP recovery documentation page and custom-bootloader documentation page were also identified. The recovery material describes use of `vendor_boot`; the custom-bootloader documentation warns that prebuilt versions may be firmware-specific.

**This is a lead, not an approved installation plan.** The actual ROM binary, download URL, checksum/signature, current availability, maintainer status, exact supported variant, release notes, required stock firmware/vendor base, installation commands, known bugs, and rollback procedure must be checked directly. Do not call this official LineageOS. Do not assume it supports this handset's `teleu` channel/build solely because the forum thread is for Moto G23.

The community bootloader-unlock project is another lead. Verify its primary research/source, exact method, applicability to XT2333-3 / `penangf` / `teleu`, prerequisites, and wipe behavior. `fastboot oem get_key` responding is not proof the full unlock method is safe or applicable.

### Slot B and OTA history cautions

The handset is currently observed on slot B. The asymmetrical LP layout described above belongs only to the downloaded archive. The live handset `super` metadata remains unknown; do not claim the phone's B slot is incomplete or damaged.

The user reports that the phone apparently never received OTA updates, but the cause/history is unknown. Lack of OTA history does not establish a slot issue. The user does not want to connect the phone to a network merely to check for OTA updates; respect this preference.

### User's preferred research and installation style

The user has prior phone-flashing experience and prefers careful, trustworthy, device-near community guides (for example, a well-maintained 4PDA procedure) with clear prerequisites, sequential steps, known bugs, and recovery instructions. The user wants to reduce brick risk on this relatively valuable phone, but does not want open-ended reverse engineering or unnecessary Android-internals exploration.

Keep research proportional. Do not collect more low-value diagnostics merely because they are available. Focus on:
1. the exact ROM package and device/variant support;
2. complete installation and recovery procedure;
3. unlock method and wipe behavior;
4. credible stock restore route and device-unique backup protection;
5. a sequential reviewed installation plan with explicit stop conditions.

Avoid ambiguous SP Flash Tool instructions, conflicting Download Only / Firmware Upgrade / Format All directions, or any speculative DA/authentication-bypass workflow. The user explicitly rejects improvisation and does not want an OTA check over the network.

### Revised immediate actions

1. Verify the actual unofficial LineageOS 21 package and announcement: artifact, filename, size, checksum/signature, release notes, maintainer/source, target device/product, and date.
2. Read the complete LOSR installation guide and relevant reports. Record exact prerequisites, stock firmware/vendor base, slot behavior, fastboot vs fastbootd, `vendor_boot`, AVB/vbmeta, wipe, encryption, known bugs, and rollback.
3. Verify the community unlock method against primary research/source code and confirm applicability to XT2333-3 / `penangf` / `teleu` / installed build, including exact wipe behavior.
4. Resolve the candidate stock firmware mismatch and find a credible restore procedure for this exact channel/build.
5. Determine whether a supported non-bypass method exists to back up device-unique partitions. Do not bypass production ADB permissions or authentication.
6. Prepare a device-specific sequential plan and obtain explicit user approval before unlocking or flashing.

**As of 2026-12-20: no bootloader unlock, flash, erase, format, partition write, OTA check, or device-unique raw partition backup has occurred.**
