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

  --------------------------------------------------------------------------------------------------------
  Property                            Observed value
  ----------------------------------- --------------------------------------------------------------------
  Model                               Motorola moto g23 XT2333-3

  Codename                            `penangf`

  Product                             `penangf_gpn`

  SoC                                 MediaTek MT6768

  Hardware revision                   PVT

  Android                             13

  Build                               `THA33.31-32`

  Incremental                         `91`

  Fingerprint                         `motorola/penangf_gpn/penangf:13/THA33.31-32/91:user/release-keys`

  Carrier/channel                     `teleu`

  Current slot                        B (`_b`)

  Bootloader                          Locked

  Fastboot mode                       Bootloader Fastboot, not FastbootD

  Storage/update model                A/B, Virtual A/B, dynamic partitions
  --------------------------------------------------------------------------------------------------------

The phone was factory-reset by its previous owner before project setup.
The user reports no personal data remains. **Firmware and
device-specific partitions have not yet been backed up.**

## Current status

`<badge>`{=html}Stage 2 --- firmware validation and recovery
planning`</badge>`{=html}

-   [x] Device identity and Android build recorded.
-   [x] ADB and Fastboot communication confirmed.
-   [x] Bootloader confirmed locked; active slot B.
-   [x] Package inventory and current WebView provider reviewed.
-   [x] Candidate TELEU stock firmware downloaded.
-   [x] ZIP integrity test passed.
-   [x] Firmware batch script and scatter file inspected.
-   [ ] Verify firmware archive provenance and exact build/variant
    compatibility.
-   [ ] Establish safe backup/readback of device-unique partitions.
-   [ ] Establish a reliable stock recovery path.
-   [ ] Verify unlock procedure from primary source.
-   [ ] Verify a compatible no-GApps LineageOS build or GSI.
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
4.  **Research and verify a compatible no-GApps LineageOS build/GSI**
    --- not started.
5.  **Prepare an exact installation/recovery plan; unlock and flash only
    with approval** --- not started.
6.  **Test hardware, stability, updates, and Google-free operation** ---
    not started.

See [`AGENTS.md`](AGENTS.md) for detailed working rules, confirmed
observations, package inventory notes, and the next technical tasks.

## Immediate next steps

1.  Continue static inspection of the downloaded archive:
    version/scatter metadata, `vendor.map`, installed-files lists, and
    checksum configuration.
2.  Compare its partition map with read-only metadata from the actual
    phone.
3.  Research a supported readback method for this exact MT6768 Motorola
    variant while the bootloader is locked.
4.  Verify the candidate firmware against the handset's exact
    variant/channel/build before relying on it as a restore package.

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
