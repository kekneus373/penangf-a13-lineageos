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

### Stage 4 --- ROM/GSI research

**Not started.** - Find device-specific LineageOS builds and GSIs;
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

**Current stage: Stage 2 --- stock firmware candidate inspection and
recovery planning. No unlock or flash has occurred.**

The user has supplied the archive's batch script, checksum config,
scatter header, and partition map. The key findings: - Batch script
targets `_a` images, flashes `super`, erases userdata, and flashes a
preloader. It is not safe to run as-is. - Scatter identifies MT6768 /
`penangf` / EMMC and lists unique partitions, but its mapping is not yet
independently verified against the phone. - Archive integrity test
passed, but authenticity and exact build compatibility remain open.

Next work: 1. Parse the archive's `RSA_User_Version_scatter` and other
metadata to identify the intended software version/variant. 2. Inspect
`vendor.map`, installed-files lists, and checksum tooling/configuration
without running binaries. 3. Compare partition names/sizes with
read-only device-reported partition metadata where available; do not
write anything. 4. Research a supported locked-bootloader readback
method for this exact MT6768 Motorola variant. Do not improvise SP Flash
Tool/MTKClient operations or bypass authentication. 5. Only after that
decide whether the candidate firmware can serve as a restore package and
whether a complete device-unique backup is feasible.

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
