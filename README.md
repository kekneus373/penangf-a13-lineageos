# Moto G23 --- Google-free Android / LineageOS project

## Goal

Install a clean, Google-free Android system on the Motorola Moto G23
**XT2333-3** (`penangf`, MT6768), ideally a compatible LineageOS-based
ROM or GSI without GApps.

The target system should not include Google Play Services, Google
Services Framework, Play Store, or require a Google account. Preserve
Motorola/MediaTek hardware support and prefer a ROM with good AOSP
defaults (browser, WebView, keyboard, dialer, contacts, messaging,
clock, etc.).

**Project principle:** preserve a working stock recovery path before
unlocking or flashing. No rush and no destructive experimentation.

## Device at a glance

| Property | Observed value |
|---|---|
| Model | Motorola moto g23 XT2333-3 |
| Codename | `penangf` |
| Product | `penangf_gpn` |
| SoC | MediaTek MT6768 |
| Hardware revision | PVT |
| Android | 13 |
| Build | `THA33.31-32` |
| Incremental | `91` |
| Fingerprint | `motorola/penangf_gpn/penangf:13/THA33.31-32/91:user/release-keys` |
| Carrier/channel | `teleu` |
| Current slot | B (`_b`) |
| Bootloader | Locked |
| Fastboot mode | Bootloader Fastboot, not FastbootD |
| Storage/update model | A/B, Virtual A/B, dynamic partitions |

The phone was factory-reset by its previous owner before project setup.
The user reports no personal data remains. **Firmware and
device-specific partitions have not yet been backed up.**

## Current status

**Stage 2 — firmware validation and recovery planning; ROM target selected for research.**

-   [x] Device identity and Android build recorded.
-   [x] ADB and Fastboot communication confirmed.
-   [x] Bootloader confirmed locked; active slot B.
-   [x] Package inventory and current WebView provider reviewed.
-   [x] Candidate TELEU stock firmware downloaded.
-   [x] ZIP integrity test passed.
-   [x] Firmware batch script and scatter file inspected.
-   [x] Selected scatter partition sizes compared with live handset block-node mappings.
-   [x] ADB raw-partition permission limitations documented.
-   [ ] Verify firmware archive provenance and exact build/variant
    compatibility.
-   [ ] Establish safe backup/readback of device-unique partitions.
-   [ ] Establish a reliable stock recovery path.
-   [ ] Verify unlock procedure from primary source.
-   [ ] Verify the dedicated unofficial LineageOS 21 (`penangf`) build as the primary target; retain a compatible GSI as fallback.
-   [ ] Plan and perform installation only after explicit review.
-   [ ] Validate hardware and Google-free operation.

No bootloader unlock, partition write, or firmware flash has been
performed.

## Stock firmware candidate

Downloaded locally as `penangf-stock.zip`.

Original archive filename:

`penangf_g_user_13_THAS33.31-32-1_release-keys.zip`

Mirror directory:

`https://mirrors.lolinet.com/firmware/lenomola/2023/penangf/official/TELEU/`

Recorded SHA-256:

``` text
2a8bbace44655eca4409b4947920850df619e2824308f358c73d79a320394478
```

The archive contains 44 entries. `unzip -t` reported no errors in
compressed data. This confirms ZIP integrity, **not authenticity**.

### Important version discrepancy

The handset reports `THA33.31-32`; the archive filename says
`THAS33.31-32-1`. The `TELEU` channel and `penangf` family are
promising, but this package is still only a candidate. Exact
compatibility and provenance have not been established.

### Important script warning

The included `download_V1.0.1-PN4G.bat`: - flashes many `_a`
partitions; - flashes `super`; - erases `userdata` and may flash
`userdata.img`; - flashes a preloader; - reboots at the end.

It is **not** a safe generic restore script. Do not execute it as-is. In
particular, do not assume its slot-A commands restore the currently
active slot B or correctly handle this phone's Virtual A/B and
dynamic-partition configuration.

The archive also contains `APNV_Unlock/unlock_elable.img`. Do not flash
it; its presence does not establish that it is required or safe.

The scatter file declares MT6768, project `penangf`, EMMC storage, and
lists device-specific partitions including `nvram`, `nvdata`, `nvcfg`,
`persist`, `proinfo`, `rfcal`, and `cid`. Its layout still needs
independent comparison with the actual handset. The archive is not a
backup of the phone's unique partition contents.

## Roadmap

1.  **Identify the device and firmware** --- initial read-only
    identification complete.
2.  **Validate stock firmware and back up device-specific data** ---
    current stage.
3.  **Verify bootloader unlock feasibility** --- not started.
4.  **Research and verify a compatible no-GApps ROM** --- primary target is the community unofficial LineageOS 21 build for `penangf`; GSI remains a fallback. Package and installation procedure are not yet verified.
5.  **Prepare an exact installation/recovery plan; unlock and flash only
    with approval** --- not started.
6.  **Test hardware, stability, updates, and Google-free operation** ---
    not started.

See [`AGENTS.md`](AGENTS.md) for detailed working rules, confirmed
observations, package inventory notes, and the next technical tasks.

## Immediate next steps

1. Verify the actual unofficial LineageOS 21 package announced for `penangf` (maintainer, exact device/variant, build date, download provenance, checksum/signature, and release notes).
2. Read the complete LOSR installation and recovery procedure, including prerequisites, firmware/vendor expectations, slot handling, known bugs, and rollback instructions.
3. Verify the community bootloader-unlock method against its primary research/documentation and the exact XT2333-3 variant.
4. Continue resolving a trustworthy stock restore path and device-unique partition backup strategy. The downloaded TELEU archive remains a candidate, not a verified exact-build restore package.
5. Only after those checks, produce a device-specific, reviewed command plan. No unlock or flash yet.

## Safety rules

-   Do not unlock or flash yet.
-   Do not run the included Windows batch script.
-   Do not flash preloader or `unlock_elable.img`.
-   Do not improvise MediaTek readback or authentication-bypass
    procedures.
-   Do not remove every `com.google.*` package from stock Android; many
    are platform modules or essential system components.
-   Keep the full SoC ID, generated unlock key, IMEI, serial number, and
    calibration data private.

## Additional inspection findings (2026-12-18)

### Scatter versus live handset partition map

The user supplied the full relevant output from `MT6768_Android_scatter.txt`.
Its header declares `MT6768`, project `penangf`, storage `EMMC`. The scatter
contains A/B entries and a `super` partition of `0x200000000` bytes (8 GiB).
Selected scatter sizes match the live device mapping:

| Partition | Scatter size | Live by-name mapping |
|---|---:|---|
| `nvcfg` | `0x02000000` (32 MiB) | `/dev/block/mmcblk0p16` |
| `nvdata` | `0x04000000` (64 MiB) | `/dev/block/mmcblk0p17` |
| `persist` | `0x03000000` (48 MiB) | `/dev/block/mmcblk0p18` |
| `proinfo` | `0x00300000` (3 MiB) | `/dev/block/mmcblk0p33` |
| `nvram` | `0x04000000` (64 MiB) | `/dev/block/mmcblk0p35` |
| `rfcal` | `0x00300000` (3 MiB) | `/dev/block/mmcblk0p36` |
| `cid` | `0x00020000` (128 KiB) | `/dev/block/mmcblk0p37` |
| `super` | `0x200000000` (8 GiB) | `/dev/block/mmcblk0p62` |

This is a strong structural match between the candidate package and the
handset, but not proof of exact carrier/build compatibility or archive
authenticity. The table is a selected comparison, not a complete partition
map validation. The live `ls -l /dev/block/by-name` output establishes
symlink targets, not readable partition contents or independently measured
partition sizes.

The scatter's A/B layout defines separate `_a` and `_b` partitions for
several boot and low-level firmware components. The archive supplies images
for many A-side entries (for example `boot_a`, `vbmeta_a`, `md1img_a`,
`spmfw_a`, `scp_a`, `sspm_a`, `gz_a`, `lk_a`, `dtbo_a`, and `tee_a`) while
corresponding B-side entries are listed with `file_name: NONE` and
`is_download: false`. `vendor_boot_a` and `vendor_boot_b` are also listed
without supplied images. The batch script targets A-side partitions, while
the handset was observed running slot B. Do not infer that this package
updates/restores both slots.

### ADB raw-partition access limitations

Read-only diagnostics on the handset returned:

- `adb shell id`: `uid=2000(shell)` with SELinux context
  `u:r:shell:s0`.
- `su` is inaccessible or not found; no usable root path was observed.
- Sensitive block nodes such as `cid`, `nvcfg`, `nvdata`, `persist`,
  `rfcal`, and `super` are `root:root` mode `0600`.
- `nvram` and `proinfo` are `root:system` mode `0660`; the ADB shell user
  is not a member of `system`.
- `blockdev --getsize64` against the selected device-specific partitions
  returned `Permission denied`.
- `cat /proc/partitions` also returned `Permission denied`.

This is consistent with a production, non-root Android build. Do not try to
bypass these restrictions or alter node permissions. No raw partition
contents or device-unique backups have been obtained.

### Checksum tooling and vendor inventory

`Checksum.ini` declares `VERSION=V1`, `TOOL=v5.2228.00`,
`Change_ID=1697040440`, and `CHECKSUM_SWITCH=1`. It lists 16-bit-looking
hexadecimal values for the images used by the batch script (preloader,
A-slot vbmeta/firmware/boot images, logo, super, and userdata). These values
are not cryptographic signatures and do not authenticate the archive.

`CheckSum_Gen` was extracted for identification to
`/tmp/penangf-CheckSum_Gen`; `file` identifies it as a dynamically linked
x86-64 ELF executable, not stripped, BuildID
`ce498b61853543a266c1452a13d1562126ea22c4`. Its strings reference
`libflashtool.so` and MediaTek Download Agent/scatter APIs including
`DL_LoadScatter`, `DL_AutoLoadRomImages`, and `DL_CalculateROMsMemBuf`.
It has not been executed. Its exact checksum algorithm remains unverified.

The `installed-files-vendor.txt` listing shows substantial MediaTek and
vendor-specific content, including Mali GLES libraries, MediaTek RIL/radio
libraries, camera HAL and sensor-tuning files, neural-network components,
Wi-Fi driver modules, and Widevine DRM components. This supports the
project strategy of preserving the matching vendor implementation while
replacing the Android system layer, subject to ROM/GSI compatibility.

### Next inspection

The user will run a read-only host-side inspection of image signatures (first
four bytes), archive image sizes, and availability of `file`, `simg2img`,
`lpdump`, `unpack_bootimg`, and `avbtool`. No large images need to be
extracted for that initial check. No phone writes or unlock operations have
occurred.

### Boot image, AVB, and sparse-image inspection (2026-12-18)

Host-side inspection tools are installed on the user's NixOS system:
`file`, `simg2img`, `lpdump`, `unpack_bootimg`, and `avbtool`.

The following archive image signatures were observed:

- `boot.img`: `41 4e 44 52` (`ANDR` Android boot image).
- `dtbo.img`: `d7 b7 ab 1e` (DTBO image magic).
- `super.img`, `vendor.img`, `system_other.img`: `3a ff 26 ed`
  (Android sparse-image magic).
- `vbmeta.img`, `vbmeta_system.img`, `vbmeta_vendor.img`: `AVB0`.

Sparse headers (4 KiB blocks):

- `super.img`: version 1.0, 2,097,152 blocks = 8 GiB expanded,
  8,174 chunks, checksum field zero.
- `vendor.img`: version 1.0, 203,343 blocks = 832,892,928 bytes
  expanded, 21 chunks, checksum field zero.
- `system_other.img`: version 1.0, 35,548 blocks = 145,604,608 bytes
  expanded, 9 chunks, checksum field zero.

`super.img`'s expanded size exactly matches the scatter's 8 GiB `super`
partition. Sparse container size is not the same as expanded image size.

`unpack_bootimg` reported for `boot.img`: Android boot image header v2,
page size 2048, kernel size 11,348,094 bytes, ramdisk size 12,002,863
bytes, DTB size 116,032 bytes, kernel load address `0x40080000`,
ramdisk load address `0x47c80000`, kernel tags/DTB address `0x4bc80000`,
header OS version 12.0.0, patch level 2023-10, command line
`bootopt=64S3,32N2,64N2 buildvariant=user`. The boot-header OS-version
field alone must not be used to infer the installed Android release.

`avbtool info_image` results:

- All three vbmeta images report libavb minimum version 1.0, algorithm
  `SHA256_RSA2048`, rollback index 10, flags 0, release `avbtool 1.2.0`.
- Top-level `vbmeta.img` public-key SHA-1:
  `d0b62852033e8c92091604dec649220cf8f5266f`. It has chained partition
  descriptors for `boot` (rollback location 3), `vbmeta_system`
  (location 2), and `vbmeta_vendor` (location 4), plus a hash descriptor
  for `dtbo` (image size 1,567,648 bytes).
- `vbmeta_system.img` public-key SHA-1:
  `8f7e8bf035bb268afa19d163c56ffd27e16fe4bd`. Its properties declare
  Android 13, fingerprint
  `motorola/penangf_g/penangf:13/THAS33.31-32-1/130:user/release-keys`,
  and security patch `2023-10-05`. It contains hashtree descriptors for
  `product` (image size 2,333,831,168 bytes) and `system`
  (2,483,073,024 bytes).
- `vbmeta_vendor.img` public-key SHA-1:
  `2cea7401ac1a4640222fd71005bde245035486c0`. Its properties declare
  vendor fingerprint
  `motorola/vnd_penangf/penangf:12/THAS33.31-32-1/130:user/release-keys`,
  vendor OS version 12, and security patch `2023-10-05`. It contains a
  hashtree descriptor for logical partition `vendor` (image size
  819,666,944 bytes).

The system AVB metadata declares Android 13, while the vendor metadata and
boot image header carry Android 12 version fields. These are separate
metadata fields; do not interpret the boot header/vendor version as proof
that the system is Android 12.

### Important firmware identity discrepancy

The handset's observed build is `THA33.31-32`, incremental `91`, with
fingerprint `motorola/penangf_gpn/penangf:13/THA33.31-32/91:user/release-keys`
(as recorded earlier). The candidate archive's AVB system/product fingerprint
is `motorola/penangf_g/penangf:13/THAS33.31-32-1/130:user/release-keys`;
its vendor fingerprint uses `motorola/vnd_penangf/penangf:12/.../130`.
This is a meaningful build/product-fingerprint and incremental-version
difference. It does not by itself prove incompatibility, but exact carrier
and firmware compatibility remain unverified. Do not describe this archive
as an exact installed-build match or flash it as recovery firmware until the
difference is resolved.

The scatter contains `vendor_boot_a` and `vendor_boot_b`, but no separate
physical `vendor` partition entry; the physical `super` partition is
flashable. `vbmeta_vendor` nevertheless authenticates a logical partition
named `vendor`. The archive separately contains `vendor.img`, but the
provided batch script does not flash it as a separate target. Treat it as
an image associated with the dynamic-partition layout; inspect the LP
metadata inside `super.img` before deciding how it relates to the separate
archive file. Do not flash `vendor.img` independently based only on its
filename or AVB descriptor.

Historical note: this was the next step before LP inspection. It has since
been completed: `super.img` was converted locally, LP metadata was read, and
the separate `vendor.img` / `system_other.img` files were compared byte for
byte with their corresponding extents. No phone unlock, flash, erase, format,
or raw partition read has occurred.


## Follow-up findings and project direction (2026-12-18 to 2026-12-20)

### Sparse-image conversion and logical-partition metadata

The user checked disk space before conversion:

- `df -h .` and `df -h /tmp` both showed the same disk-backed filesystem (`/dev/sda3`), with approximately 247 GiB available. `/tmp` is not a RAM filesystem.
- `lpdump super.img` could not parse the Android sparse container directly and reported `Logical partition metadata has invalid geometry magic signature`.
- `simg2img super.img super.raw.img` succeeded. The resulting raw image was approximately 8.0 GiB.
- `lpdump super.raw.img` succeeded and reported metadata version `10.2`, metadata size 872 bytes, maximum metadata size 65,536 bytes, metadata slot count 3, and header flag `virtual_ab_device`.

**Important scope limitation:** this metadata was extracted from the downloaded candidate archive's `super.img`, not from the live handset. It describes the archive, not the phone's current logical-partition state.

The archive's LP metadata reported:

| Logical partition | Group | Extent sectors | Physical start sector | State |
|---|---|---:|---:|---|
| `product_a` | `main_a` | 4,631,512 | 2,048 | Non-empty |
| `product_b` | `main_b` | 0 | — | Empty |
| `system_a` | `main_a` | 4,927,672 | 4,634,624 | Non-empty |
| `system_b` | `main_b` | 284,384 | 9,564,160 | Non-empty, much smaller |
| `vendor_a` | `main_a` | 1,626,744 | 9,848,832 | Non-empty |
| `vendor_b` | `main_b` | 0 | — | Empty |

Other metadata:

- `super` block device size: 8,589,934,592 bytes (8 GiB).
- Groups `main_a` and `main_b` each declare maximum size 8,587,837,440 bytes.
- Default group maximum size is 0.
- Metadata slot count 3 is a metadata-copy/slot parameter; it does **not** mean the handset has three Android boot slots.
- Header flag `virtual_ab_device` is consistent with Virtual A/B metadata, but this is still the candidate archive's metadata.

The layout is asymmetric: full `product_a`, `system_a`, and `vendor_a` extents; empty `product_b` and `vendor_b`; and a much smaller `system_b`. Do not assume this is the live handset's layout or infer that the handset's active slot B is incomplete. We have not read the phone's `super` partition.

### Exact duplicate-image comparisons within the archive

The user extracted and expanded `vendor.img` and `system_other.img`, then extracted the corresponding byte ranges from `super.raw.img` using the LP metadata offsets:

- `vendor.img` expanded size: 832,892,928 bytes.
- `vendor_a` extent size: 1,626,744 sectors × 512 bytes = 832,892,928 bytes.
- `system_other.img` expanded size: 145,604,608 bytes.
- `system_b` extent size: 284,384 sectors × 512 bytes = 145,604,608 bytes.

Both byte-for-byte comparisons using `cmp` succeeded:

- `vendor.raw.img` == extracted `vendor_a.extent.img` (`vendor images MATCH`).
- `system_other.raw.img` == extracted `system_b.extent.img` (`system_other images MATCH`).

Therefore, inside this archive, `vendor.img` is an exact duplicate representation of the `vendor_a` logical partition contents, and `system_other.img` is an exact duplicate representation of the `system_b` logical partition contents. These are not additional physical partitions. This does not establish that either image should be flashed independently; the included batch script's behavior and the LP layout must still be considered. Keep the original sparse images and raw conversion/extraction files clearly distinguished.

### Additional live Android / Treble / linker observations

A separate, correctly sequenced set of read-only ADB commands confirmed:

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

The `ro.vendor.build.version.sdk=31` / `ro.vndk.version=31` values indicate an Android 12-era vendor interface level, while the running system reports Android 13 / SDK 33. This is a compatibility clue, not sufficient proof that a particular GSI or ROM will work. The empty `ro.vendor.vndk.version` should be recorded as unset rather than guessed.

The first attempt to locate linker configuration under `/system/etc/ld.config*` failed; that path is not where this device exposes the active configuration. The device has the expected dynamic linker binaries:

- `/system/bin/linker` -> `/apex/com.android.runtime/bin/linker`
- `/system/bin/linker64` -> `/apex/com.android.runtime/bin/linker64`

The active configuration exists at `/linkerconfig/ld.config.txt`. Listing `/linkerconfig/` itself was denied to the shell user, but `ls -l /linkerconfig/ld.config.txt` and reading it with `grep` succeeded. The `[vendor]` section begins at line 584 and reports:

- `namespace.default.isolated = true`
- `namespace.default.visible = true`
- search paths `/odm/${LIB}`, `/vendor/${LIB}`, `/vendor/${LIB}/hw`, `/vendor/${LIB}/egl`
- permitted paths include `/odm`, `/vendor`, and `/system/vendor`
- linked namespaces include `rs`, `system`, `vndk`, and `com_android_neuralnetworks`

This confirms a conventional isolated vendor linker namespace and its search paths. It does not independently prove ROM/GSI compatibility. No further linker-configuration archaeology is currently planned unless a specific ROM prerequisite requires it.

### ROM target decision and community research leads (2026-12-20)

The user has selected **a dedicated unofficial LineageOS 21 build for `penangf` as the primary target**, with a compatible GSI only as a fallback. This better matches the original goal of a reasonably complete AOSP/LineageOS experience without manually assembling replacements for basic apps.

Community research surfaced these leads:

- A 4PDA Moto G23 / XT2333-3 discussion contains a LineageOS 21.0 unofficial announcement, identified in the conversation as post #342.
- The announcement was attributed to maintainer `HollowAOSP`, with a build dated 2025-10-12 and announcement dated 2025-10-13.
- The announcement directs installation through LOSR (LineageOS Recovery).
- Credits in the announcement include CaffeineNoodle, smiley9000, Shomy, and Qiratdahaf.
- A community LOSR/TWRP recovery documentation page and a custom-bootloader documentation page were also found. The recovery notes describe use of `vendor_boot`; the custom-bootloader documentation warns that prebuilt versions may be firmware-specific.

**Verification status:** these are research leads reported from community pages, not yet a fully verified installation plan. The actual ROM binary, download URL, checksum/signature, current availability, exact device/variant support, maintainer status, installation steps, required firmware base, and known issues still need direct inspection. Do not describe this as official LineageOS; it is an unofficial community build. Do not assume that a forum announcement alone proves compatibility with this handset's `teleu` channel/build.

The community unlock project is another lead, but the exact unlock method, primary-source implementation, supported device variants, prerequisites, and wipe behavior must be independently verified. The fact that `fastboot oem get_key` responds is not proof that the unlock sequence is safe or applicable.

### Slot B and OTA history: interpretation cautions

The handset was observed booted on slot B. The asymmetrical LP metadata described above belongs only to the downloaded archive. **The live handset's `super` metadata has not been read**, so do not claim that the phone's slot B is incomplete or damaged.

The user reports that the phone apparently never received OTA updates; the reason and history are unknown. This does not establish a slot problem. Possible explanations should not be asserted without evidence. The user does not want to connect the handset to a network merely to check for OTA updates; respect that preference and do not ask them to do so as a diagnostic shortcut.

### Agreed working style / scope control

The user prefers a practical, trustworthy, device-near installation guide in the style of careful community/4PDA instructions, rather than open-ended reverse engineering or improvised tool use. They have flashed phones before and are comfortable following a well-documented procedure, but want to reduce the risk of bricking this relatively valuable device.

Keep research proportional. Do not continue inspecting Android internals merely because more data can be collected. Gather only what is needed to:
1. verify the exact ROM package and target variant;
2. understand its complete installation/recovery procedure and prerequisites;
3. verify the bootloader unlock procedure;
4. establish a credible stock restore route and protect device-unique data;
5. produce a clear, sequential, reviewed installation plan with explicit stop conditions.

Avoid ambiguous or contradictory SP Flash Tool procedures, especially any instruction involving “Format All,” uncertain Download Agent/authentication settings, or conflicting operation modes. Do not improvise. The user explicitly rejects speculative SP Flash Tool experimentation and does not want an OTA check over the network.

### Revised next actions

1. Inspect the actual unofficial LineageOS 21 package and announcement: exact download artifact, filename, size, checksum/signature, release notes, maintainer/source, target device/product, and date.
2. Read the full LOSR installation guide and relevant user reports. Record exact prerequisites, required stock firmware/vendor base, slot expectations, fastboot vs fastbootd requirements, `vendor_boot` handling, AVB/vbmeta handling, data wipe, encryption, known bugs, and rollback path. Do not copy commands into a plan until each target is understood.
3. Verify the community unlock method against original research/source code and confirm applicability to XT2333-3 / `penangf` / `teleu` / current build. Record exact wipe behavior.
4. Resolve the stock firmware archive discrepancy and find a credible restore procedure for this exact channel/build. The downloaded archive is not yet a verified restore package.
5. Determine whether a supported, non-bypass method exists to back up device-unique partitions; do not bypass production ADB permissions or authentication.
6. Only after these checks, prepare a sequential, device-specific plan and obtain explicit approval before unlocking or flashing.

**No unlock, flash, erase, format, partition write, OTA check, or device-unique raw partition backup has occurred as of 2026-12-20.**
