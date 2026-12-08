# Research: `vdsm/virtual-dsm` Image Pipeline, Disk Layout, and QEMU Args

Primary-source analysis of [`vdsm/virtual-dsm`][vdsm-repo] at `master`
commit `e4549655c5f44b1ef73d71ce5ebad226d6abd11a` (release `v7.67`,
2026-11-15), its base image [`qemus/qemu`][qemu-repo] at tag `v7.50`
(`4c20fb80a6116dd0348bfcc79cf018bf4d0cd401`), historical extraction
commits (`39428909d6`, `3e69f4bcc9`, `da968f8e45`), and Synology's
primary CDN (`global.synologydownload.com` / `archive.synology.com`).

## Architecture Overview

Since [PR #1363][pr-1363] (2026-08-10), `vdsm/virtual-dsm` copies its
entire runtime base from `qemux/qemu:7.50` and layers only the
DSM-specific scripts (`src/`), web status UI (`web/`), `fakeroot`, and
the `qemu-host` sidecar binary (`ghcr.io/qemus/qemu-host:2.06`, placed
at `/run/host.bin`) on top ([`Dockerfile#L5-L29`][vdsm-dockerfile]).

`src/entry.sh` sources scripts from both repos in a fixed order
([`src/entry.sh#L21-L38`][vdsm-entry]):

1. Base image (`qemus/qemu:v7.50`): `start.sh`, `utils.sh`, `init.sh`,
   `memory.sh`, `server.sh`, `download.sh`
2. DSM installer (`vdsm/virtual-dsm`): `install.sh`
3. Base image disks & graphics: `disk.sh`, `display.sh`
4. DSM disk attachment & web teardown: `prepare.sh`
5. Base image network, boot, CPU: `network.sh`, `boot.sh`, `proc.sh`
6. DSM serial/sidecar & shutdown: `serial.sh`, `power.sh`
7. Base image ballooning: `balloon.sh`
8. DSM QEMU CLI assembly & launch: `config.sh`, `finish.sh`, then
   `qemu-system-x86_64 $ARGS`.

---

## 1. DSM `.pat` Discovery, Selection, Verification, and Extraction

### 1.1 Source Selection Precedence (No Dynamic Discovery)

`vdsm/virtual-dsm` performs **no dynamic version discovery** against
Synology's release feeds. Instead, `installDSM()` in
[`src/install.sh#L477-L583`][vdsm-install] resolves the `.pat` identity
(`BASE`) and source (`URL`) in the following order:

1. **Persisted installation state**: Reads `$STORAGE/dsm.ver` to restore
   `BASE` (falling back to `DSM_VirtualDSM_69057` if empty, or
   `DSM_VirtualDSM_42962` if absent for legacy installs;
   [`src/install.sh#L491-L498`][vdsm-install]).
2. **Pre-extracted `/boot.pat` or `$STORAGE/boot.pat` directory bind**:
   Sets `BASE="DSM_VirtualDSM"` and requires both
   `$STORAGE/DSM_VirtualDSM.boot.img` and `.system.img` to exist
   ([`src/install.sh#L500-L516`][vdsm-install]).
3. **Local `/boot.pat` or `$STORAGE/boot.pat` file bind**: Takes
   precedence over `URL`; sets `BASE="DSM_VirtualDSM"` and
   `URL="file://$patFile"` ([`src/install.sh#L518-L527`][vdsm-install]).
4. **Explicit `URL` environment variable**: Accepts `http(s)://...`,
   `file://...`, or a bare basename that resolves to
   `$STORAGE/$BASE.pat` ([`src/install.sh#L533-L548`][vdsm-install]).
   `BASE` is sanitized via `sanitizePatBase()` (strip query string and
   `.pat`, URL-decode `%XX`, replace non-`[A-Za-z0-9._-]` with `_`;
   [`src/install.sh#L341-L351`][vdsm-install]).
5. **Existing-install short-circuit**: If both
   `$STORAGE/$BASE.boot.img` and `$STORAGE/$BASE.system.img` are
   non-empty, installation is skipped completely
   ([`src/install.sh#L552-L554`][vdsm-install]).
6. **Hardcoded default URL**: When `URL` is still unset, `v7.67` sets
   `URL="$mirror/release/7.0.1/42218/DSM_VirtualDSM_42218.pat"`
   ([`src/install.sh#L576-L578`][vdsm-install]).

### 1.2 Mirrors, Download Mechanics, and Verification

* **Two Synology mirror bases**
  ([`src/install.sh#L558-L574`][vdsm-install]):
  * Global: `https://global.synologydownload.com/download/DSM`
  * China: `https://cndl.synology.cn/download/DSM` (Note: live `HEAD`
    verification on 2026-12-08 shows `cndl.synology.cn` returns HTTP
    `301` redirecting to `global.synologydownload.com`.)
* **Country detection**: Checks explicit mirror substring in `URL`, then
  `COUNTRY` env var, then China `TZ` values (`Asia/Harbin`, `Beijing`,
  `Urumqi`, `Kashgar`, `Shanghai`, `Chongqing`), then sequential
  best-effort JSON queries to six GeoIP services (`api.ipapi.is`,
  `ifconfig.co/json`, `api.ip2location.io`, `ipinfo.io/json`,
  `api.ipquery.io`, `api.myip.com`;
  [`src/install.sh#L409-L448`][vdsm-install]).
* **Download & retry**: Calls `downloadRetry()` from `qemus/qemu`
  ([`src/install.sh#L102-L110`][vdsm-install],
  [`qemus/qemu src/download.sh#L816-L904`][qemu-download]), which tries
  multi-connection `aria2c` (`CONNECTIONS=4` default), waits 5 seconds
  on failure, removes partial `.aria2` state, and retries once with
  single-connection `wget`.
* **Verification**: In current `v7.67`, **no cryptographic checksum or
  signature check** is performed on the downloaded `.pat` (`checksum.syno`
  and `Synology.sig` inside the archive are ignored). Validation consists
  solely of:
  1. Non-empty file check (`-s "$pat"`, exit `69`).
  2. Minimum size check: `size >= 250000000` bytes (250 MB) to reject
     smaller DSM update packs (exit `62`,
     [`src/install.sh#L637-L640`][vdsm-install]).
  3. Plain TAR archive test: `tar tf "$pat"` must succeed (exit `63`,
     [`src/install.sh#L131-L134`][vdsm-install]).

### 1.3 Evolution of `.pat` Extraction (Three Eras)

Understanding `vdsm/virtual-dsm`'s history is essential because its
extraction strategy changed **twice**, including a major reversal in
November 2026:

| Era | Commits / Dates | Default DSM Build | Encrypted `.pat` Extraction Method |
|---|---|---|---|
| **1. ELF Extractor** | Through `39428909d6` (up to 2025-03-26) | `7.2.1-69057-1`, then `7.2.2-72806` ([PR #815][pr-815]) | Extracted Synology's `scemd` binary + 7 `.so` libs from `7.0.1-42218`'s `rd.gz` as `syno_extract_system_patch` |
| **2. Pure Python (`patology`)** | `3e69f4bcc9` ([PR #954][pr-954], 2025-03-26) to 2026-11-12 | `7.2.2-72806` (also verified with `7.4.1-90080` in [PR #1408][pr-1408]) | Bundled [`sud0woodo/patology`][patology-py] (`patology.py` + `msgpack`, `pysodium`, `dissect.cstruct`) |
| **3. Plain TAR Only (Current `v7.67`)** | `da968f8e45` ([PR #1411][pr-1411], 2026-11-12) onward | `7.0.1-42218` (unencrypted TAR) | **None.** Rejects encrypted `.pat` files; users upgrade to 7.2/7.3/7.4+ via DSM Control Panel after boot |

#### Era 1 Details (`syno_extract_system_patch`)

In [`src/install.sh` at `39428909d6`][vdsm-install-pre954]
(lines 117–297):

* Downloaded `rd.gz` directly from `DSM_VirtualDSM_42218.pat` using an
  HTTP `Range` request (`curl -r 65627648-71021835`, 5,394,188 bytes)
  and verified its MD5 against `b4215a4b213ff5154db0488f92c87864`,
  falling back to downloading the full 379,637,760-byte `.pat` and
  running `tar --extract ... rd.gz`
  ([`L139-L188`][vdsm-install-pre954]). Cached as `$STORAGE/dsm.rd`.
* Decompressed `rd.gz` with `xz -dc` (expecting exit code `1` due to
  trailing garbage) and unpacked via `cpio -idm` (falling back to
  `fakeroot cpio -idmu`; [`L195-L204`][vdsm-install-pre954]).
* Copied `/usr/syno/bin/scemd` (renamed to `syno_extract_system_patch`)
  along with seven shared libraries from `$TMP/usr/lib/` into
  `/run/extract/` ([`L206-L226`][vdsm-install-pre954]):
  `libcurl.so.4`, `libmbedcrypto.so.5`, `libmbedtls.so.13`,
  `libmbedx509.so.1`, `libmsgpackc.so.2`, `libsodium.so`, and
  `libsynocodesign-ng-virtual-junior-wins.so.7`.
* On non-`amd64` hosts, also copied `libc.so.6`, `libpthread.so.0`, and
  `ld-linux-x86-64.so.2` into `/lib64/` and ran the extractor under
  `qemu-x86_64` ([`L218-L223`][vdsm-install-pre954],
  [`L285-L289`][vdsm-install-pre954]).
* Invoked `LD_LIBRARY_PATH=/run/extract /run/extract/syno_extract_system_patch "$PAT" "$TMP/."`.

#### Era 2 Details (`sud0woodo/patology`)

[PR #954][pr-954] replaced the ELF extractor with
[`patology.py`][patology-py], eliminating `cpio`, `qemu-user`, and the
`42218` `rd.gz` bootstrap download. `patology.py` parses Synology's
encrypted `.pat` format natively:

1. Checks 24-bit magic `0xADBEEF` at offset `0` (`L213-L222`).
2. Reads the MessagePack header and verifies its 64-byte detached
   Ed25519 signature against Synology's public key
   (`pysodium.crypto_sign_verify_detached`, `L87-L89`, `L223-L244`).
3. Derives a 32-byte ChaCha20 key via `crypto_kdf_derive_from_key` from
   the hardcoded full-patch master subkey, `subkey_id`, and 7-byte
   context (`L92-L94`, `L246-L269`).
4. Verifies every encrypted block against its 32-byte BLAKE2b digest in
   the MessagePack index (`L270-L293`).
5. Decrypts each GNU-tar entry header (403 bytes) and payload (in 4 MiB
   + 17-byte tag chunks) using libsodium
   `crypto_secretstream_xchacha20poly1305_pull` (`L294-L448`).

#### Era 3 Details (Plain TAR Only — PR #1411 Reversion)

On 2026-11-12, [PR #1411][pr-1411] (`da968f8e45`, released as `v7.67`)
removed `patology.py`, `python3-msgpack`, `python3-pysodium`, and
`dissect.cstruct`, reverted the default URL to unencrypted
`7.0.1-42218`, and updated `readme.md` to instruct users to upgrade
inside DSM Control Panel after installation
([`readme.md#L240`][vdsm-readme]). The PR itself contains no body or
comment explaining why `patology.py` was dropped. [PR #1408][pr-1408]
(which tested `7.4.1-90080` with `patology.py`) was subsequently closed
by its author because `v7.67` had changed the default install to
`7.0.1-42218` with in-DSM upgrades.

Separately on the same day, Docker Hub removed the `vdsm/virtual-dsm`
image repository following a third-party DMCA takedown request
([Issue #1409][issue-1409]), while the GitHub repository itself was not
DMCA'd. Primary sources do not establish a causal link between that
Docker Hub takedown and the removal of `patology.py`.

### 1.4 Verified Synology VirtualDSM `.pat` Releases

Verified directly against [`archive.synology.com/download/Os/DSM`][syno-archive]
and HTTP `HEAD` requests to `global.synologydownload.com` on 2026-12-08:

| DSM Version | Download URL (`global.synologydownload.com/download/DSM/...`) | Size (bytes) | Format |
|---|---|---|---|
| `7.0.1-42218` | `release/7.0.1/42218/DSM_VirtualDSM_42218.pat` | `379,637,760` | Unencrypted GNU TAR (last unencrypted build; current `vdsm/virtual-dsm` default) |
| `7.2.2-72806` | `release/7.2.2/72806/DSM_VirtualDSM_72806.pat` | `361,010,261` | Encrypted `.pat` (previous `vdsm/virtual-dsm` default) |
| `7.3-81180` | `release/7.3/81180/DSM_VirtualDSM_81180.pat` | `378,432,311` | Encrypted `.pat` |
| `7.3.2-86009` | `release/7.3.2/86009/DSM_VirtualDSM_86009.pat` | `377,290,078` | Encrypted `.pat` |
| `7.4.1-90080` | `release/7.4.1/90080/DSM_VirtualDSM_90080.pat` | `381,442,836` | Encrypted `.pat` (latest full VirtualDSM installer; verified booting in [PR #1408][pr-1408]) |

---

## 2. Boot Disk, System Disk, and Data Disk Conventions

### 2.1 Boot Disk (`$STORAGE/$BASE.boot.img`)

* **Extraction**: `createSystemImage()` locates the bootloader archive
  with `find "$tmp" -name "*.bin.zip" -print -quit`, creates `$tmp/boot`
  (applying `chattr +C` first on Btrfs since [PR #1376][pr-1376]),
  extracts it with `7z x -y -o"$bootTmp" "$DSM_BOOT"` (previously
  `unzip -q -o`), and moves the uncompressed `.bin` file verbatim to
  `$STORAGE/$BASE.boot.img`
  ([`src/install.sh#L158-L198`][vdsm-install],
  [`L470-L471`][vdsm-install]).
* **Exact size & contents**: `vdsm/virtual-dsm` does **not** create,
  pad, or enforce a `128 MiB` boot image; it uses the extracted raw
  `.bin` size verbatim. Direct TAR/ZIP inspection of
  `DSM_VirtualDSM_42218.pat` shows:
  * Archive member: `synology_kvmx64_virtualdsm_42218_8521570C__.bin.zip`
    at TAR offset `362,059,264` (`17,557,354` bytes compressed)
  * Inner raw disk image:
    `synology_kvmx64_virtualdsm_42218_8521570C__.bin` =
    **`115,343,360` bytes (`110.00 MiB`)**.
  (When importing into a Proxmox VM volume, allocating `>= 128 MiB` or
  importing the exact `.bin` image size via `qm importdisk` avoids any
  truncation across DSM versions.)
* **Attachment**: Attached by `src/prepare.sh` as raw disk `id=synoboot`,
  `bootindex=1`, PCI address **`0xa`**
  ([`src/prepare.sh#L15`][vdsm-prepare]).

### 2.2 System Disk (`$STORAGE/$BASE.system.img`)

* **Exact image size**: **`10,738,466,816` bytes** (`10 GiB + 1 MiB` =
  `20,973,568` 512-byte sectors = `2048` alignment sectors +
  `16,777,216` rootfs sectors + `4,194,304` swap sectors;
  [`src/install.sh#L204`][vdsm-install]). Increased from `4,954,537,983`
  bytes (~4.6 GiB) in [PR #815][pr-815] for DSM 7.2.2+.
* **File allocation**: `touch` -> `setOwner` -> Btrfs `chattr +C` ->
  `fallocate -l` -> fallback `fallocate -l -x` -> fallback `truncate -s`
  ([`src/install.sh#L215-L239`][vdsm-install]).
* **MBR partition layout** written via `sfdisk -q "$SYSTEM"`
  ([`src/install.sh#L243-L258`][vdsm-install]):

```text
label: dos
label-id: 0x6f9ee2e9
device: <SYSTEM>
unit: sectors
sector-size: 512

<SYSTEM>1 : start=        2048, size=    16777216, type=83
<SYSTEM>2 : start=    16779264, size=     4194304, type=82
```

* **Partition 1 (rootfs)**: Starts at sector `2048` (byte offset
  `1,048,576`), size `16,777,216` sectors (`8 GiB` = `2,097,152` 4 KiB
  blocks), MBR type `0x83` (Linux).
* **Partition 2 (swap)**: Starts at sector `16,779,264` (byte offset
  `8,590,983,168`), size `4,194,304` sectors (`2 GiB`), MBR type `0x82`
  (Linux swap). **`vdsm/virtual-dsm` does not run `mkswap`** on
  partition 2; it leaves the partition unformatted for DSM to initialize
  at boot.
* **Rootfs assembly & package cleanup**
  ([`src/install.sh#L271-L325`][vdsm-install]):
  1. Verifies `$tmp/hda1.tgz` is non-empty and renames it to `hda1.txz`
     (in Synology `.pat` files, `hda1.tgz` is actually XZ-compressed
     despite the `.tgz` extension).
  2. If `$tmp/packages/` exists, moves it to
     `$mount/.SynoUpgradePackages/`.
  3. **Removes ActiveInsight**: `rm -f "$mount/.SynoUpgradePackages/ActiveInsight-"*`
     ([`src/install.sh#L295`][vdsm-install]). No other packages are
     removed.
  4. If `indexdb.txz` exists, pre-creates
     `$mount/usr/syno/synoman/indexdb`.
  5. Inside a single `fakeroot -- bash -c ...` invocation (preserving
     UID/GID ownership and permissions without root mounts or
     `losetup`):
     * Extracts `synohdpack_img.txz` into `$mount/` (`tar xpfJ ... --absolute-names`)
     * Extracts `indexdb.txz` into `$mount/usr/syno/synoman/indexdb/`
       (`tar xpfJ ... --absolute-names`)
     * Extracts `hda1.txz` into `$mount/` with `--skip-old-files` so
       earlier `synohdpack_img` / `indexdb` files are not clobbered
     * Populates the ext4 filesystem directly at byte offset `1048576`
       inside `$SYSTEM` using `mke2fs -d`:

```bash
mke2fs -q -t ext4 -b 4096 -d "$mount/" -L 1.44.1-42218 -F -E offset=1048576 "$SYSTEM" 2097152
```

  * The ext4 volume label is hardcoded to **`1.44.1-42218`** across all
    DSM versions ([`src/install.sh#L303`][vdsm-install]).
* **Attachment**: Attached by `src/prepare.sh` as raw disk `id=synosys`,
  `bootindex=2`, PCI address **`0xb`**
  ([`src/prepare.sh#L16`][vdsm-prepare]).

### 2.3 Data Disk Conventions (PCI Slots, Multi-Disk, Serials, Resizing)

`src/entry.sh` sets `DISK_OFFSET="2"`, `DISK_SIZE="256G"`, and
`DISK_MINIMUM="6G"` ([`src/entry.sh#L13-L16`][vdsm-entry]), and
`qemus/qemu`'s [`src/disk.sh`][qemu-disk] manages all user data disks:

* **Controller & PCI slot topology** (not Proxmox `scsi9`/`scsi10`):
  `vdsm/virtual-dsm` defaults to `DISK_TYPE="scsi"` and creates **one
  dedicated `virtio-scsi-pci` controller per disk** on the root PCI bus
  (`pcie.0` for `q35`, `pci.0` for `pc`), sharing one `-object iothread,id=io2`
  ([`qemus/qemu src/disk.sh#L642-L647`][qemu-disk],
  [`L763-L781`][qemu-disk], [`L1230-L1248`][qemu-disk]):

| Role | QEMU `id` | `bootindex` | PCI `addr` | Default Path / Env Var |
|---|---|---|---|---|
| Boot disk | `synoboot` | `1` | `0xa` (10) | `$STORAGE/$BASE.boot.img` (`raw`) |
| System disk | `synosys` | `2` | `0xb` (11) | `$STORAGE/$BASE.system.img` (`raw`) |
| Data disk 1 | `data3` | `3` | `0xc` (12) | `$STORAGE/data.{img\|qcow2}` (`DISK_SIZE`, `/disk1`, `DEVICE`) |
| Data disk 2 | `data4` | `4` | `0xd` (13) | `/storage2/data2.{img\|qcow2}` (`DISK2_SIZE`, `/disk2`, `DEVICE2`) |
| Data disk 3 | `data5` | `5` | `0xe` (14) | `/storage3/data3.{img\|qcow2}` (`DISK3_SIZE`, `/disk3`, `DEVICE3`) |
| Data disk 4 | `data6` | `6` | `0xf` (15) | `/storage4/data4.{img\|qcow2}` (`DISK4_SIZE`, `/disk4`, `DEVICE4`) |

  * Because `DISK_ADDRESSES` has 6 slots (`0xa`–`0xf`) and
    `DISK_OFFSET=2` reserves `0xa` and `0xb`, `vdsm/virtual-dsm`
    supports up to **4 data disks** (`i = 0..3`).
  * **Clarification on `scsi9`/`scsi10`/`scsi11+` and serials**:
    `vdsm/virtual-dsm` does **not** use Proxmox's `scsi9`/`scsi10`/
    `scsi11+` naming and does **not** set `serial=` on `scsi-hd` (or
    `virtio-blk-pci` / `ide-hd`) devices. In `createDevice()`, the
    `diskSerial` parameter (`$6`) is always passed as `""`
    ([`src/prepare.sh#L15-L16`][vdsm-prepare],
    [`qemus/qemu src/disk.sh#L581`][qemu-disk],
    [`L898`][qemu-disk]); only `DISK_TYPE=nvme` emits `serial=${diskId}`.
    The `scsi9`/`scsi10`/`scsi11+` convention seen in Proxmox vDSM
    setups comes from Proxmox VE's `virtio-scsi-single` slot-to-PCI
    mapping (where `scsi9`/`scsi10` land at PCI slots `0xa`/`0xb` or
    reserve high controller indices), not from `vdsm/virtual-dsm`'s
    script itself.
* **Exact QEMU disk flags** (`DISK_TYPE=scsi`, default
  `DISK_FMT=raw`, `DISK_CACHE=none`, `DISK_IO=native`,
  `DISK_DISCARD=unmap`, `DISK_ROTATION=1`, `ALLOCATE=N`):

```text
-drive file=<path>,id=<id>,format=<raw|qcow2>,cache=none,aio=native,discard=unmap,detect-zeroes=on,if=none
-device virtio-scsi-pci,id=<id>,bus=pcie.0,addr=<0xa..0xf>,iothread=io2,hotplug=off
-device scsi-hd,drive=<id>,bus=<id>.0,channel=0,scsi-id=0,lun=0,rotation_rate=1,bootindex=<1..6>
-object iothread,id=io2
```

* **Filesystem & passthrough quirks**:
  * On filesystems without `O_DIRECT` (`ecryptfs`, `tmpfs`, `ramfs`,
    `nilfs2`, `ubifs`, `jffs2`, `bcachefs`), `createDevice()` degrades
    automatically to `cache=writeback,aio=threads`
    ([`qemus/qemu src/disk.sh#L99-L118`][qemu-disk],
    [`L596-L601`][qemu-disk]).
  * **Formatting**: Data disks are created completely blank (sparse
    `truncate` when `ALLOCATE=N`, `fallocate` or `preallocation=falloc`
    when `ALLOCATE=Y`). DSM Storage Manager partitions and formats them.
  * **Resizing**: Grow-only (`allocateRaw` for `raw`, `qemu-img resize`
    for `qcow2`); shrinking is ignored/rejected
    ([`qemus/qemu src/disk.sh#L353-L408`][qemu-disk],
    [`L838-L853`][qemu-disk]). Switching `DISK_FMT` between `raw` and
    `qcow2` auto-converts via `qemu-img convert` through a `.tmp` file.
  * **Block-device passthrough sector geometry**: For whole-disk 512e
    passthrough in `legacy` boot mode, `logical_block_size` /
    `physical_block_size` are intentionally omitted because DSM fails to
    recognize whole-disk passthrough when explicit sector sizes are
    passed; partitions (`TYPE=part`) or 4Kn disks (`logical != 512`)
    pass `,logical_block_size=<L>,physical_block_size=<P>`
    ([`qemus/qemu src/disk.sh#L961-L972`][qemu-disk]; originally fixed
    in `vdsm/virtual-dsm` commit `0b5d21357e`).

---

## 3. QEMU Hardware Arguments and `qemu-host` Invocation

`vdsm/virtual-dsm` launches `qemu-system-x86_64` (Debian Sid QEMU
`11.1.0+ds-2` with SeaBIOS `1.17.0-1` in `qemux/qemu:7.50`;
[`qemus/qemu Dockerfile#L14-L15`][qemu-dockerfile]) with `-nodefaults`
and `-boot strict=on` ([`src/config.sh#L127-L139`][vdsm-config]).

### 3.1 Machine, Firmware, CPU, Memory, RNG, and SMBIOS

* **Machine & firmware** (`MACHINE="q35"`, `BOOT_MODE="legacy"`,
  `SMM="N"`, `TPM="N"`; [`qemus/qemu src/init.sh#L16`][qemu-init],
  [`src/entry.sh#L17`][vdsm-entry],
  [`src/config.sh#L85-L99`][vdsm-config],
  [`qemus/qemu src/boot.sh#L85-L96`][qemu-boot]):
  * Default KVM:
    `-machine type=q35,smm=off,usb=off,vmport=off,dump-guest-core=off,hpet=off,accel=kvm -enable-kvm -global kvm-pit.lost_tick_policy=discard`
  * With `VIRTGPU_GUEST_PAT=Y` (Intel/dGPU Venus on Linux 6.16+):
    `-machine type=q35,smm=off,usb=off,vmport=off,dump-guest-core=off,hpet=off -accel kvm,honor-guest-pat=on -global kvm-pit.lost_tick_policy=discard`
  * With `KVM=N` on `amd64`: `-accel tcg,thread=multi`
  * If `MACHINE=pc` / `pc-i440fx*`: PCI bus switches from `pcie.0` to
    `pci.0` and `boot.sh` adds
    `-global PIIX4_PM.acpi-root-pci-hotplug=off`
    ([`qemus/qemu src/boot.sh#L232-L234`][qemu-boot]).
  * No OVMF/UEFI pflash drives; SeaBIOS boots `synoboot` (`bootindex=1`)
    in legacy BIOS mode.
* **CPU & topology** ([`src/install.sh#L327-L339`][vdsm-install],
  [`qemus/qemu src/proc.sh#L76-L287`][qemu-proc],
  [`src/config.sh#L17-L25`][vdsm-config]):
  * Host CPU **must** expose `sse4_2` under KVM (checked by
    `checkSse42()`, exit `88` unless `DEBUG=Y`).
  * Default KVM CPU string (`VM=Y`, `HV=N`, `VMX=Y`, host clocksource
    `tsc` with `constant_tsc` and `nonstop_tsc`):
    `-cpu host,kvm=on,l3-cache=on,+hypervisor,migratable=no,+invtsc`
    (switches to `,-invtsc` if TSC checks fail; appends `,-vmx` if
    `VMX=N`).
  * Default TCG CPU string on `amd64`:
    `-cpu max,l3-cache=on,+hypervisor,migratable=no` (non-`amd64` host:
    `Skylake-Client-v4` with conservative flags).
  * Single-socket, single-thread-per-core topology (commented as
    required for predictable DSM licensing and topology reporting):
    `-smp $CPU_CORES,sockets=1,dies=1,cores=$CPU_CORES,threads=1`.
* **Memory & ballooning** ([`src/config.sh#L27-L32`][vdsm-config],
  [`L115-L120`][vdsm-config],
  [`qemus/qemu src/balloon.sh`][qemu-balloon]):
  * `-m 2G` (`RAM_SIZE="2G"`, minimum `RAM_MINIMUM="1G"`).
  * Always attaches `-device virtio-balloon-pci,id=balloon0,bus=pcie.0,addr=0x4`.
  * When `BALLOONING=Y`, switches to
    `-device virtio-balloon-pci,free-page-reporting=on,guest-stats-polling-interval=1,id=balloon0,bus=pcie.0,addr=0x4`
    plus `-qmp unix:/run/shm/qemu-qmp-ballooning.sock,server=on,wait=off`
    controlled by `balloon.py`.
* **RNG, identity, SMBIOS** ([`src/config.sh#L78-L79`][vdsm-config],
  [`L95-L96`][vdsm-config], [`L108-L111`][vdsm-config],
  [`qemus/qemu src/boot.sh#L266-L283`][qemu-boot]):
  * `-object rng-random,id=objrng0,filename=/dev/urandom`
  * `-device virtio-rng-pci,rng=objrng0,id=rng0,bus=pcie.0,addr=0x1c`
  * `-name Virtual-DSM,process=virtual-dsm -pidfile /run/shm/qemu.pid`
  * Optional `-uuid $UUID` and `-smbios type=1,serial=$BIOS_SERIAL`
    (derived from host `/sys/class/dmi/id/product_serial` if readable).

### 3.2 Display and VirGL / Venus GPU Arguments

* **Default headless mode** (`GPU=N`, `DISPLAY=none`, `VGA=none`;
  [`src/entry.sh#L10-L11`][vdsm-entry],
  [`qemus/qemu src/display.sh#L64-L65`][qemu-display]):
  `-display none -vga none`.
* **Accelerated GPU mode** (`GPU=Y`, `amd64` only, `VRAM_SIZE=4G`
  default, `RENDERNODE=/dev/dri/renderD128` auto-detected;
  [`qemus/qemu src/display.sh#L95-L969`][qemu-display]):
  * Maps `VGA=none` -> `virtio-gpu-gl` (or `virtio-vga` ->
    `virtio-vga-gl`).
  * Exports `VKR_DEVICE_MEMORY_LIMIT_BYTES=$VRAM_BYTES` and
    `override_vram_size=$((VRAM_BYTES / 1048576))`.
  * Validates DRM render node for Intel (`0x8086`, Mesa Crocus/Iris
    excluding legacy Gen3 IDs), AMD (`0x1002`, Mesa), or NVIDIA
    (`0x10de`, NVIDIA Container Toolkit + `nvidia_drm.modeset=1`).
  * On Linux host kernels **>= 6.13**, appends
    `,hostmem=$VRAM_BYTES,max_hostmem=$VRAM_BYTES,blob=true` for OpenGL
    4.6 host blobs; if Vulkan 1.1+ with `VK_KHR_external_memory_fd`
    (and NVIDIA >= 570.86, plus Linux >= 6.16 guest PAT on Intel+dGPU)
    is present, appends `,venus=true`. (`drm_native_context=on` is
    gated to `APP=qemu` and is **not** enabled for Virtual DSM.)
  * Emits:
    `-display egl-headless,rendernode=$RENDERNODE -device virtio-gpu-gl[,hostmem=...,max_hostmem=...,blob=true[,venus=true]]`.
  * Per [`readme.md#L230`][vdsm-readme], VirGL GPU acceleration enables
    Synology Photos facial recognition, not hardware video transcoding.

### 3.3 Network Interface Arguments

* **Guest NIC device** ([`qemus/qemu src/network.sh#L11`][qemu-network],
  [`L2386-L2394`][qemu-network]):
  `-device virtio-net-pci,id=net0,netdev=hostnet0,romfile=,mac=$MAC[,host_mtu=$GUEST_MTU]`.
* **Deterministic MAC generation** ([`src/install.sh#L380-L407`][vdsm-install]):
  When `MAC` is unset and no persisted `$STORAGE/virtual-dsm.mac` (or
  legacy `$STORAGE/dsm.mac`) exists, `prepareMac()` hashes `containerID`
  with `md5sum` and formats it under the locally-administered
  Synology-style OUI **`02:11:32:XX:YY:ZZ`** (Synology's official OUI
  is `00:11:32`).
* **Netdev backends** ([`qemus/qemu src/network.sh`][qemu-network]):
  * Bridge/TAP NAT (`NETWORK=Y`):
    `-netdev tap,id=hostnet0,ifname=qemu[,vhost=on,vhostfd=40],script=no,downscript=no`
  * Macvtap DHCP (`DHCP=Y`):
    `-netdev tap,id=hostnet0,vhost=on,vhostfd=40,fd=30`
  * `passt` stream mode:
    `-netdev stream,id=hostnet0,server=off,addr.type=unix,addr.path=$PASST_SOCKET`
  * SLIRP user mode:
    `-netdev user,id=hostnet0,ipv4=on,host=...,net=...,dhcpstart=...,...`
    with `reservePorts()` always adding
    `5000/tcp,5001/tcp,80/tcp,443/tcp,445/tcp` to `USER_PORTS`
    ([`src/install.sh#L375`][vdsm-install]).

### 3.4 VirtIO Serial (`vchannel`) and `qemu-host` Sidecar

* **Console & VirtIO serial channel**
  ([`src/serial.sh#L136-L165`][vdsm-serial]):

```text
-serial mon:stdio
-device virtio-serial-pci,id=virtio-serial0,bus=pcie.0,addr=0x3
-chardev socket,id=charchannel0,path=/run/shm/qemu-host-agent.sock,reconnect-ms=1000
-device virtserialport,bus=virtio-serial0.0,nr=1,chardev=charchannel0,id=channel0,name=vchannel
```

  (In interactive managed mode, `-serial mon:stdio` is replaced by two
  Unix sockets: `console0` and `monitor0`.)
* **`qemu-host` invocation** ([`Dockerfile#L29`][vdsm-dockerfile],
  [`src/serial.sh#L45-L134`][vdsm-serial]):
  `/run/host.bin` (from `ghcr.io/qemus/qemu-host:2.06`) is started
  **before** QEMU; `serial.sh` waits up to 5 seconds for both Unix
  sockets to appear before launching QEMU:

```bash
./host.bin \
  -cpu="$CPU_CORES" \
  -cpu_arch="$HOST_CPU" \          # "<model>,," or "QEMU, Virtual CPU, X86_64"
  -api=/run/shm/qemu-host-api.sock \
  -addr=/run/shm/qemu-host-agent.sock \
  [-mac="$HOST_MAC"] \
  [-model="$HOST_MODEL"] \
  [-hostsn="$HOST_SERIAL"] \
  [-guestsn="$GUEST_SERIAL"]
```

* **Host-to-guest sidecar API usage**:
  * **IP/port discovery**: [`src/print.sh#L26-L111`][vdsm-print] polls
    `http://localhost/read?command=10` over `/run/shm/qemu-host-api.sock`
    every 3 seconds to read `.data.data.dsm_setting.data.http_port` and
    the IPv4 address of `eth0`.
  * **Graceful shutdown**: Virtual DSM ignores ACPI `system_powerdown`,
    so [`src/power.sh#L53-L83`][vdsm-power] sends
    `http://localhost/read?command=6&timeout=$API_TIMEOUT` (default
    `90`s) over `/run/shm/qemu-host-api.sock`, escalating to `SIGTERM`
    and `SIGKILL` if the guest fails to exit within `TIMEOUT` (`105`s).

### 3.5 Complete Default QEMU Command Summary (`v7.67`, KVM, Headless)

```text
qemu-system-x86_64 \
  -nodefaults \
  -machine type=q35,smm=off,usb=off,vmport=off,dump-guest-core=off,hpet=off,accel=kvm \
  -enable-kvm -global kvm-pit.lost_tick_policy=discard \
  -cpu host,kvm=on,l3-cache=on,+hypervisor,migratable=no,+invtsc \
  -smp 2,sockets=1,dies=1,cores=2,threads=1 \
  -m 2G \
  -name Virtual-DSM,process=virtual-dsm \
  -pidfile /run/shm/qemu.pid \
  [-smbios type=1,serial=<host-serial>] \
  -display none -vga none \
  -serial mon:stdio \
  -device virtio-serial-pci,id=virtio-serial0,bus=pcie.0,addr=0x3 \
  -chardev socket,id=charchannel0,path=/run/shm/qemu-host-agent.sock,reconnect-ms=1000 \
  -device virtserialport,bus=virtio-serial0.0,nr=1,chardev=charchannel0,id=channel0,name=vchannel \
  -netdev tap,id=hostnet0,ifname=qemu,vhost=on,vhostfd=40,script=no,downscript=no \
  -device virtio-net-pci,id=net0,netdev=hostnet0,romfile=,mac=02:11:32:XX:YY:ZZ \
  -drive file=/storage/DSM_VirtualDSM_42218.boot.img,id=synoboot,format=raw,cache=none,aio=native,discard=unmap,detect-zeroes=on,if=none \
  -device virtio-scsi-pci,id=synoboot,bus=pcie.0,addr=0xa,iothread=io2,hotplug=off \
  -device scsi-hd,drive=synoboot,bus=synoboot.0,channel=0,scsi-id=0,lun=0,rotation_rate=1,bootindex=1 \
  -drive file=/storage/DSM_VirtualDSM_42218.system.img,id=synosys,format=raw,cache=none,aio=native,discard=unmap,detect-zeroes=on,if=none \
  -device virtio-scsi-pci,id=synosys,bus=pcie.0,addr=0xb,iothread=io2,hotplug=off \
  -device scsi-hd,drive=synosys,bus=synosys.0,channel=0,scsi-id=0,lun=0,rotation_rate=1,bootindex=2 \
  -drive file=/storage/data.img,id=data3,format=raw,cache=none,aio=native,discard=unmap,detect-zeroes=on,if=none \
  -device virtio-scsi-pci,id=data3,bus=pcie.0,addr=0xc,iothread=io2,hotplug=off \
  -device scsi-hd,drive=data3,bus=data3.0,channel=0,scsi-id=0,lun=0,rotation_rate=1,bootindex=3 \
  -object iothread,id=io2 \
  -boot strict=on \
  -object rng-random,id=objrng0,filename=/dev/urandom \
  -device virtio-rng-pci,rng=objrng0,id=rng0,bus=pcie.0,addr=0x1c \
  -device virtio-balloon-pci,id=balloon0,bus=pcie.0,addr=0x4
```

---

## 4. Linux-Specific Dependencies and Windows Portability Implications

A major positive finding in `vdsm/virtual-dsm` is that **neither
`losetup` nor `mount` (nor root kernel mount privileges) is used** to
build `system.img`. However, several tools in the extraction and disk
preparation pipeline remain Linux-specific:

| Pipeline Step | `vdsm/virtual-dsm` Dependency | Linux-Specific? | Windows Portability Assessment |
|---|---|---|---|
| **PAT download** | `aria2c`, `wget`, `curl` | No | Easily replaced by native HTTP client (Rust/Go/Python/PowerShell) |
| **Unencrypted `.pat` unpack** (`7.0.1-42218`) | GNU `tar` | No | Pure cross-platform TAR library |
| **Encrypted `.pat` decrypt (Era 1)** | `scemd` (`syno_extract_system_patch`) + 7 `.so` libs + `xz` + `cpio` + `qemu-x86_64` | **Yes (hard)** | Linux x86-64 ELF binary; cannot run natively on Windows without WSL2 or a Linux container |
| **Encrypted `.pat` decrypt (Era 2)** | `patology.py` (libsodium, msgpack, BLAKE2b, Ed25519) | **No (technically)** | Portable cryptographically, but depends on third-party packages (`msgpack`, `pysodium`, `dissect.cstruct`) outside Python's stdlib |
| **Boot `.bin.zip` extract** | `7z` (`7zip`) | No | Standard ZIP library |
| **Sparse allocation & Btrfs NOCOW** | `fallocate`, `truncate`, `chattr +C`, `lsattr`, `stat -f -c %T` | Linux FS calls | Trivial on Windows (`SetEndOfFile` / sparse file); Btrfs NOCOW is Linux-only and unnecessary on NTFS |
| **MBR partition table** | `sfdisk` (`util-linux`) | Linux CLI | Trivial to replace in ~20 lines of portable code (write disk ID `0x6f9ee2e9` at `0x1B8`, two 16-byte MBR entries at `0x1BE`/`0x1CE`, `0x55AA` at `0x1FE`) |
| **Rootfs extract & ext4 build** | `fakeroot`, GNU `tar` (`xpfJ --absolute-names --skip-old-files`), `mke2fs -t ext4 -b 4096 -d ... -E offset=1048576` (`e2fsprogs`) | **Yes (hard on NTFS)** | Unpacking a Linux rootfs (`hda1.txz`, `synohdpack_img.txz`, `indexdb.txz`) onto Windows NTFS loses POSIX UID/GID, mode bits, symlinks, and device nodes, and `e2fsprogs` `mke2fs -d` is not native to Windows |

### Implications for `vdsm-pve`

1. **PVE-side disk prep avoids Windows blockers cleanly**: Because the
   deployment target of `vdsm-pve` is always a **Proxmox VE (Debian
   Linux) host**, running `tar` + `fakeroot` + `sfdisk` + `mke2fs -d`
   directly on the PVE node (or building the image there) requires only
   standard Debian packages (`e2fsprogs`, `util-linux`, `fakeroot`,
   `xz-utils`, `unzip`/`7zip`) and keeps any future Windows CLI client
   completely free of native Linux filesystem tooling.
2. **Self-contained cross-platform image builder (optional future
   path)**: If `vdsm-pve` ever needs to assemble `.boot.img` and
   `.system.img` locally on Windows before uploading to Proxmox, the
   only non-trivial piece is replacing `fakeroot` + `tar` + `mke2fs -d`
   with a streaming tar-to-ext4 writer (writing MBR + ext4 directly
   from the in-memory/streamed `.txz` archives without touching NTFS).
3. **Encrypted `.pat` strategy**: Bootstrapping from unencrypted
   `DSM_VirtualDSM_42218.pat` (matching `vdsm/virtual-dsm` `v7.67`)
   avoids both the Linux-only `syno_extract_system_patch` ELF binary
   and third-party crypto dependencies like `patology.py`, whereas
   directly installing encrypted 7.2–7.4.1 `.pat` files requires either
   `syno_extract_system_patch` (Linux-only) or a native decryptor.

---

## Primary Sources

[vdsm-repo]: https://github.com/vdsm/virtual-dsm/tree/e4549655c5f44b1ef73d71ce5ebad226d6abd11a
[vdsm-dockerfile]: https://github.com/vdsm/virtual-dsm/blob/e4549655c5f44b1ef73d71ce5ebad226d6abd11a/Dockerfile
[vdsm-entry]: https://github.com/vdsm/virtual-dsm/blob/e4549655c5f44b1ef73d71ce5ebad226d6abd11a/src/entry.sh
[vdsm-install]: https://github.com/vdsm/virtual-dsm/blob/e4549655c5f44b1ef73d71ce5ebad226d6abd11a/src/install.sh
[vdsm-prepare]: https://github.com/vdsm/virtual-dsm/blob/e4549655c5f44b1ef73d71ce5ebad226d6abd11a/src/prepare.sh
[vdsm-config]: https://github.com/vdsm/virtual-dsm/blob/e4549655c5f44b1ef73d71ce5ebad226d6abd11a/src/config.sh
[vdsm-serial]: https://github.com/vdsm/virtual-dsm/blob/e4549655c5f44b1ef73d71ce5ebad226d6abd11a/src/serial.sh
[vdsm-power]: https://github.com/vdsm/virtual-dsm/blob/e4549655c5f44b1ef73d71ce5ebad226d6abd11a/src/power.sh
[vdsm-print]: https://github.com/vdsm/virtual-dsm/blob/e4549655c5f44b1ef73d71ce5ebad226d6abd11a/src/print.sh
[vdsm-readme]: https://github.com/vdsm/virtual-dsm/blob/e4549655c5f44b1ef73d71ce5ebad226d6abd11a/readme.md
[vdsm-install-pre954]: https://github.com/vdsm/virtual-dsm/blob/39428909d6a53dbdc828554cc5631a15e5fd6588/src/install.sh
[pr-815]: https://github.com/vdsm/virtual-dsm/commit/f9df3c6db6e1f6897bc331d044bcdbde52d51b23
[pr-954]: https://github.com/vdsm/virtual-dsm/commit/3e69f4bcc99347b3b4613f05c0bbfc05ab3a3b07
[pr-1363]: https://github.com/vdsm/virtual-dsm/commit/ec8440db03
[pr-1376]: https://github.com/vdsm/virtual-dsm/commit/d5bb90f012
[pr-1408]: https://github.com/vdsm/virtual-dsm/pull/1408
[issue-1409]: https://github.com/vdsm/virtual-dsm/issues/1409
[pr-1411]: https://github.com/vdsm/virtual-dsm/commit/da968f8e45208049d32e1b3591b1f94d619f4c93
[qemu-repo]: https://github.com/qemus/qemu/tree/4c20fb80a6116dd0348bfcc79cf018bf4d0cd401
[qemu-dockerfile]: https://github.com/qemus/qemu/blob/4c20fb80a6116dd0348bfcc79cf018bf4d0cd401/Dockerfile
[qemu-init]: https://github.com/qemus/qemu/blob/4c20fb80a6116dd0348bfcc79cf018bf4d0cd401/src/init.sh
[qemu-disk]: https://github.com/qemus/qemu/blob/4c20fb80a6116dd0348bfcc79cf018bf4d0cd401/src/disk.sh
[qemu-boot]: https://github.com/qemus/qemu/blob/4c20fb80a6116dd0348bfcc79cf018bf4d0cd401/src/boot.sh
[qemu-proc]: https://github.com/qemus/qemu/blob/4c20fb80a6116dd0348bfcc79cf018bf4d0cd401/src/proc.sh
[qemu-display]: https://github.com/qemus/qemu/blob/4c20fb80a6116dd0348bfcc79cf018bf4d0cd401/src/display.sh
[qemu-network]: https://github.com/qemus/qemu/blob/4c20fb80a6116dd0348bfcc79cf018bf4d0cd401/src/network.sh
[qemu-download]: https://github.com/qemus/qemu/blob/4c20fb80a6116dd0348bfcc79cf018bf4d0cd401/src/download.sh
[qemu-balloon]: https://github.com/qemus/qemu/blob/4c20fb80a6116dd0348bfcc79cf018bf4d0cd401/src/balloon.sh
[patology-py]: https://github.com/sud0woodo/patology/blob/main/patology.py
[syno-archive]: https://archive.synology.com/download/Os/DSM
