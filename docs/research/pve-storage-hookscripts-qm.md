# Proxmox VE 8 & 9 Storage Writing, Hookscripts, and `qm` Config Mechanics

This document records primary-source findings from Proxmox VE 8
(`stable-bookworm` / `stable-8`) and Proxmox VE 9 (`master`) source
code and official documentation for:

1. Direct disk-image writing (`pvesm alloc` + `pvesm path`) versus
   `qm disk import` across PVE storage backends.
2. Hookscript lifecycle phases, `pre-stop` execution semantics across
   all stop/shutdown paths, timeouts, error handling, and `snippets`
   storage prerequisites.
3. `qm set` configuration mechanics (`args:`, SCSI slots and
   `virtio-scsi-single`, host block devices, VirGL, `tags`, and
   `description`).
4. Relevant CLI, storage, package, and configuration differences
   between Proxmox VE 8 (Debian 12) and Proxmox VE 9 (Debian 13).

---

## 1. Storage Backends: `pvesm alloc` + `pvesm path` vs. `qm disk import`

### 1.1 How `pvesm alloc`, `pvesm path`, Locking, and Activation Work

- **`pvesm alloc <storage> <vmid> <filename> <size> [--format <fmt>]`**
  maps to `PVE::API2::Storage::Content::create`, which parses `<size>`
  in KiB (optional `M`/`G` suffix), infers `--format` from any
  `.raw`/`.qcow2`/`.vmdk` filename extension, and calls
  `PVE::Storage::vdisk_alloc`.
  ([pvesm.pm#L642-L651](https://github.com/proxmox/pve-storage/blob/master/src/PVE/CLI/pvesm.pm#L642-L651),
  [Content.pm#L193-L280](https://github.com/proxmox/pve-storage/blob/master/src/PVE/API2/Storage/Content.pm#L193-L280))
- **Storage activation and locking in `vdisk_alloc`**:
  `PVE::Storage::vdisk_alloc` calls `activate_storage` (which also
  runs `udevadm settle --timeout=30` if `/sys/kernel/uevent_seqnum`
  advanced) and wraps `$plugin->alloc_image(...)` in
  `cluster_lock_storage`:
  - Local storage (`shared: 0`): local file lock at
    `/var/lock/pve-manager/pve-storage-<storeid>`.
  - Shared storage (`shared: 1`): cluster-wide pmxcfs lock via
    `PVE::Cluster::cfs_lock_storage`.
  ([Storage.pm#L1240-L1274](https://github.com/proxmox/pve-storage/blob/master/src/PVE/Storage.pm#L1240-L1274),
  [Storage.pm#L1452-L1486](https://github.com/proxmox/pve-storage/blob/master/src/PVE/Storage.pm#L1452-L1486),
  [Plugin.pm#L849-L864](https://github.com/proxmox/pve-storage/blob/master/src/PVE/Storage/Plugin.pm#L849-L864))
- **`pvesm path <volid>` does NOT activate storage or volumes**:
  `pvesm path` calls `PVE::Storage::path($cfg, $volid)`, which merely
  computes and prints `$plugin->path(...)`. It never calls
  `activate_storage` or `activate_volumes`, nor does `pvesm` expose
  an `activate`/`map` CLI subcommand.
  ([pvesm.pm#L120-L150](https://github.com/proxmox/pve-storage/blob/master/src/PVE/CLI/pvesm.pm#L120-L150),
  [pvesm.pm#L630-L861](https://github.com/proxmox/pve-storage/blob/master/src/PVE/CLI/pvesm.pm#L630-L861),
  [Storage.pm#L838-L848](https://github.com/proxmox/pve-storage/blob/master/src/PVE/Storage.pm#L838-L848))

### 1.2 Backend Comparison Matrix

| Backend (`type`) | Supported VM Disk Formats | `pvesm path` Output | State After `pvesm alloc` | Direct Host Write (`dd`/`open()`) Possible? | Activation / Deactivation & Caveats |
| --- | --- | --- | --- | --- | --- |
| Directory (`dir`) | `raw` (default), `qcow2`, `vmdk` | `/path/images/<vmid>/<name>` (file) | File created via `qemu-img create`; parent dir created | **Yes for `raw`**; `qcow2`/`vmdk` require `qemu-img` | `activate_storage` checks `is_mountpoint` and creates subdirs; `activate_volume` only checks `-e $path` |
| NFS (`nfs`) | `raw` (default), `qcow2`, `vmdk` | `/mnt/pve/<storeid>/images/<vmid>/<name>` (file) | Mounted by `activate_storage`, file created via `qemu-img create` | **Yes for `raw`**; `qcow2`/`vmdk` require `qemu-img` | `activate_storage` mounts NFS share if unmounted; `pvesm path` alone will NOT mount an unmounted NFS share |
| LVM (`lvm`) | PVE 8: `raw` only; PVE 9: `raw` (default), or `qcow2` (default when `snapshot-as-volume-chain: 1`) | `/dev/<vg>/<name>` (block device) | Active immediately (`lvcreate -aly`); PVE 9 sets `--setautoactivation n` | **Yes for `raw`** right after `alloc`; **No** for `qcow2`-on-LVM (needs `qemu-img`) | Inactive after reboot (PVE 9) or on other shared nodes: needs `lvchange -aey` + `lvchange --refresh` (`activate_volume`), and `lvchange -aln` (`deactivate_volume`); no `sparseinit` |
| LVM-thin (`lvmthin`) | `raw` only | `/dev/<vg>/<name>` (block device) | Active immediately (`lvcreate -aly -V ...`); PVE 9 runs `lvchange --setautoactivation n` | **Yes** right after `alloc` | Existing inactive LVs/snapshots need `lvchange -ay -K <vg>/<lv>` (`activate_volume`); `deactivate_volume` keeps active non-base/non-snap LVs active; supports `sparseinit` |
| ZFS (`zfspool`) | `raw` (zvol) for VMs (`subvol` for CTs) | `/dev/zvol/<pool>/<name>` (block device) | `zfs create -V` + `zfs_wait_for_zvol_link` (waits up to 10s CLI / 5m worker for `-b`) | **Yes** once zvol symlink appears | `activate_storage` imports pool if needed; `activate_volume` waits for `-b /dev/zvol/...`; `deactivate_volume` is a no-op; `QemuImage::convert` passes `-t none` for ZFS targets; supports `sparseinit` |
| Ceph RBD (`rbd`, `krbd: 0`, **default**) | `raw` only | `rbd:<pool>/<name>:conf=...:mon_host=...:id=...:keyring=...` (librbd URI) | Image created via `rbd create --image-format 2`; **not** mapped to `/dev` | **No** — not a POSIX path; requires `qemu-img` / `rbd import` / librbd | `activate_volume` is a no-op (`krbd: 0`); QEMU/qemu-img talks to Ceph via librbd directly; supports `sparseinit` |
| Ceph RBD (`rbd`, `krbd: 1`) | `raw` only | `/dev/rbd/<pool>[/<ns>]/<name>` (block device) | Image created via `rbd create`; **NOT mapped** (`pvesm alloc` does not call `activate_volume`) | **Only after manual `rbd map`** (and must `rbd unmap` after) | `activate_volume` calls `map_volume` (`rbd map`); `deactivate_volume` calls `unmap_volume` (`rbd unmap`); `pvesm alloc` + `pvesm path` leaves `/dev/rbd/...` absent |

Primary source references for the matrix:

- **Directory**:
  [DirPlugin.pm#L25-L59](https://github.com/proxmox/pve-storage/blob/master/src/PVE/Storage/DirPlugin.pm#L25-L59),
  [DirPlugin.pm#L234-L247](https://github.com/proxmox/pve-storage/blob/master/src/PVE/Storage/DirPlugin.pm#L234-L247),
  [Plugin.pm#L1091-L1116](https://github.com/proxmox/pve-storage/blob/master/src/PVE/Storage/Plugin.pm#L1091-L1116),
  [Plugin.pm#L1264-L1302](https://github.com/proxmox/pve-storage/blob/master/src/PVE/Storage/Plugin.pm#L1264-L1302),
  [Plugin.pm#L2274-L2291](https://github.com/proxmox/pve-storage/blob/master/src/PVE/Storage/Plugin.pm#L2274-L2291).
- **NFS**:
  [NFSPlugin.pm#L54-L88](https://github.com/proxmox/pve-storage/blob/master/src/PVE/Storage/NFSPlugin.pm#L54-L88),
  [NFSPlugin.pm#L162-L199](https://github.com/proxmox/pve-storage/blob/master/src/PVE/Storage/NFSPlugin.pm#L162-L199).
- **LVM**:
  [LVMPlugin.pm#L1115-L1134](https://github.com/proxmox/pve-storage/blob/master/src/PVE/Storage/LVMPlugin.pm#L1115-L1134),
  [LVMPlugin.pm#L1229-L1237](https://github.com/proxmox/pve-storage/blob/master/src/PVE/Storage/LVMPlugin.pm#L1229-L1237),
  [LVMPlugin.pm#L1488-L1502](https://github.com/proxmox/pve-storage/blob/master/src/PVE/Storage/LVMPlugin.pm#L1488-L1502),
  [LVMPlugin.pm#L1550-L1714](https://github.com/proxmox/pve-storage/blob/master/src/PVE/Storage/LVMPlugin.pm#L1550-L1714),
  [LVMPlugin.pm#L1962-L2046](https://github.com/proxmox/pve-storage/blob/master/src/PVE/Storage/LVMPlugin.pm#L1962-L2046),
  [LVMPlugin.pm#L2357-L2381](https://github.com/proxmox/pve-storage/blob/master/src/PVE/Storage/LVMPlugin.pm#L2357-L2381).
- **LVM-thin**:
  [LvmThinPlugin.pm#L36-L48](https://github.com/proxmox/pve-storage/blob/master/src/PVE/Storage/LvmThinPlugin.pm#L36-L48),
  [LvmThinPlugin.pm#L89-L147](https://github.com/proxmox/pve-storage/blob/master/src/PVE/Storage/LvmThinPlugin.pm#L89-L147),
  [LvmThinPlugin.pm#L258-L308](https://github.com/proxmox/pve-storage/blob/master/src/PVE/Storage/LvmThinPlugin.pm#L258-L308),
  [LvmThinPlugin.pm#L427-L434](https://github.com/proxmox/pve-storage/blob/master/src/PVE/Storage/LvmThinPlugin.pm#L427-L434).
- **ZFS (`zfspool`)**:
  [ZFSPoolPlugin.pm#L64-L78](https://github.com/proxmox/pve-storage/blob/master/src/PVE/Storage/ZFSPoolPlugin.pm#L64-L78),
  [ZFSPoolPlugin.pm#L205-L225](https://github.com/proxmox/pve-storage/blob/master/src/PVE/Storage/ZFSPoolPlugin.pm#L205-L225),
  [ZFSPoolPlugin.pm#L288-L341](https://github.com/proxmox/pve-storage/blob/master/src/PVE/Storage/ZFSPoolPlugin.pm#L288-L341),
  [ZFSPoolPlugin.pm#L745-L809](https://github.com/proxmox/pve-storage/blob/master/src/PVE/Storage/ZFSPoolPlugin.pm#L745-L809),
  [ZFSPoolPlugin.pm#L908-L916](https://github.com/proxmox/pve-storage/blob/master/src/PVE/Storage/ZFSPoolPlugin.pm#L908-L916).
- **Ceph RBD**:
  [RBDPlugin.pm#L443-L507](https://github.com/proxmox/pve-storage/blob/master/src/PVE/Storage/RBDPlugin.pm#L443-L507),
  [RBDPlugin.pm#L580-L606](https://github.com/proxmox/pve-storage/blob/master/src/PVE/Storage/RBDPlugin.pm#L580-L606),
  [RBDPlugin.pm#L767-L786](https://github.com/proxmox/pve-storage/blob/master/src/PVE/Storage/RBDPlugin.pm#L767-L786),
  [RBDPlugin.pm#L879-L951](https://github.com/proxmox/pve-storage/blob/master/src/PVE/Storage/RBDPlugin.pm#L879-L951),
  [RBDPlugin.pm#L1023-L1030](https://github.com/proxmox/pve-storage/blob/master/src/PVE/Storage/RBDPlugin.pm#L1023-L1030).

### 1.3 `qm disk import` (and Inline `import-from`) Mechanics

Both Proxmox VE 8 (`stable-bookworm`) and Proxmox VE 9 (`master`)
provide `qm disk import` with `qm importdisk` registered as an alias
(`importdisk => { alias => 'disk import' }`):

```bash
qm disk import <vmid> <source> <storage> [--format raw|qcow2|vmdk] [--target-disk <drive>]
```

([qm.pm#L630-L722](https://github.com/proxmox/qemu-server/blob/master/src/PVE/CLI/qm.pm#L630-L722),
[qm.pm#L1452-L1460](https://github.com/proxmox/qemu-server/blob/master/src/PVE/CLI/qm.pm#L1452-L1460),
[qm.pm (PVE 8)#L606-L693](https://github.com/proxmox/qemu-server/blob/stable-bookworm/src/PVE/CLI/qm.pm#L606-L693),
[qm.pm (PVE 8)#L1377-L1385](https://github.com/proxmox/qemu-server/blob/stable-bookworm/src/PVE/CLI/qm.pm#L1377-L1385))

Internal execution flow (`PVE::QemuServer::ImportDisk::do_import` and
`PVE::QemuServer::QemuImage::convert`):

1. Validates that VM `<vmid>` exists and is unlocked, that `<source>`
   is a **regular file** (`-f $source`; pipes/FIFOs and block devices
   are rejected), and that `<storage>` is enabled and allows VM images.
2. Resolves target format (`resolve_dst_disk_format`, warning and
   falling back if requested `--format` is unsupported by the storage)
   and allocates the volume with `PVE::Storage::vdisk_alloc`.
3. Queries `volume_has_feature(..., 'sparseinit', $dst_volid)`.
4. Calls `PVE::Storage::activate_volumes($storecfg, [$dst_volid])`,
   runs `qemu-img convert -p -n` (using `zeroinit:<dst_path>` when
   `sparseinit` is true, `-t none` on `zfspool`, and `--target-image-opts`
   with `discard-no-unref=true` on PVE 9 `snapshot-as-volume-chain`
   qcow2 targets), and calls `PVE::Storage::deactivate_volumes`.
5. Under `PVE::QemuConfig->lock_config($vmid, ...)`, attaches the new
   volume either to `--target-disk` (hotplugging if running, applying
   immediately if stopped) or as `unusedN` if omitted. On error or
   signal (`INT`/`TERM`/`QUIT`/`HUP`/`PIPE`), cleans up via
   `vdisk_free`.
   ([ImportDisk.pm#L19-L104](https://github.com/proxmox/qemu-server/blob/master/src/PVE/QemuServer/ImportDisk.pm#L19-L104),
   [QemuImage.pm#L100-L205](https://github.com/proxmox/qemu-server/blob/master/src/PVE/QemuServer/QemuImage.pm#L100-L205))

**Alternative inline import via `qm set` / `qm create`**:
Both PVE 8 and PVE 9 also support importing and attaching in one step
with extra drive options (e.g., `iothread=1,discard=on`):

```bash
qm set <vmid> --scsi0 <storage>:0,import-from=/abs/path/image.raw[,format=raw|qcow2]
```

Passing an absolute filesystem path to `import-from` requires
`root@pam`.
([Drive.pm#L630-L690](https://github.com/proxmox/qemu-server/blob/master/src/PVE/QemuServer/Drive.pm#L630-L690),
[Qemu.pm#L294-L347](https://github.com/proxmox/qemu-server/blob/master/src/PVE/API2/Qemu.pm#L294-L347),
[Storage.pm#L730-L733](https://github.com/proxmox/pve-storage/blob/master/src/PVE/Storage.pm#L730-L733))

**Takeaway for `vdsm-pve`**: `qm disk import` (or
`qm set --scsiX <storage>:0,import-from=...`) is the only
backend-agnostic write path across Directory, NFS, LVM (raw and PVE 9
qcow2), LVM-thin, ZFS, and Ceph RBD (`krbd: 0` and `krbd: 1`). Direct
`pvesm alloc` + `pvesm path` cannot write to default Ceph RBD
(`krbd: 0`), leaves `krbd: 1` unmapped, and breaks on `qcow2`-formatted
volumes unless wrapped in `qemu-img`.

---

## 2. Hookscript Lifecycle Phases, Stop/Shutdown Behavior, and `snippets`

### 2.1 Execution Engine and Phases

All hookscript invocations go through
`PVE::GuestHelpers::exec_hookscript($conf, $vmid, $phase, $stop_on_error, $params)`,
which runs:

```perl
PVE::Tools::run_command([$hookscript, $vmid, $phase], errfunc => $errfunc);
```

with any `$params` exported as `PVE_HOOK_<UPPERCASE_KEY>` environment
variables.
([GuestHelpers.pm#L120-L160](https://github.com/proxmox/pve-guest-common/blob/master/src/PVE/GuestHelpers.pm#L120-L160))

| Phase | Call Site in `qemu-server` | `$stop_on_error` | Non-Zero Exit Effect |
| --- | --- | --- | --- |
| `pre-start` | `vm_start_nolock` before QEMU launches | `1` (true) | **Aborts VM start** (`die`) |
| `post-pci-prepare` *(PVE 9+)* | `PCI.pm` per passed-through PCI/mdev device (`PVE_HOOK_ID`, `PVE_HOOK_PCIID`, optional `PVE_HOOK_MDEV_UUID`) | `1` (true) | **Aborts VM start** (`die`) |
| `post-start` | `vm_start_nolock` after QEMU has started | omitted (falsy) | Logs warning only (`warn`) |
| `pre-stop` | `_do_vm_stop` before QMP `guest-shutdown` / `system_powerdown` / `quit` | omitted (falsy) | Logs warning only (`warn`); **stop/shutdown still proceeds** |
| `post-stop` | `vm_stop_cleanup` (PVE 9 cleanup-flag mode) or `qm cleanup` (PVE 8 / legacy mode) | omitted (falsy) | Logs warning only (`warn`) |

Primary source call sites:
[QemuServer.pm#L5529](https://github.com/proxmox/qemu-server/blob/master/src/PVE/QemuServer.pm#L5529),
[PCI.pm#L749-L751](https://github.com/proxmox/qemu-server/blob/master/src/PVE/QemuServer/PCI.pm#L749-L751),
[QemuServer.pm#L5955](https://github.com/proxmox/qemu-server/blob/master/src/PVE/QemuServer.pm#L5955),
[QemuServer.pm#L6181-L6183](https://github.com/proxmox/qemu-server/blob/master/src/PVE/QemuServer.pm#L6181-L6183),
[QemuServer.pm#L6203](https://github.com/proxmox/qemu-server/blob/master/src/PVE/QemuServer.pm#L6203),
[qm.pm#L1180-L1183](https://github.com/proxmox/qemu-server/blob/master/src/PVE/CLI/qm.pm#L1180-L1183),
[guest-example-hookscript.pl](https://github.com/proxmox/pve-docs/blob/master/examples/guest-example-hookscript.pl).

*Backward-compatibility quirk*: If a hookscript exits non-zero and its
final stderr line is literally `got unknown phase '<phase>'` (from
older copies of the example script), `exec_hookscript` suppresses the
error even when `$stop_on_error` is `1`.
([GuestHelpers.pm#L127-L155](https://github.com/proxmox/pve-guest-common/blob/master/src/PVE/GuestHelpers.pm#L127-L155),
[hookscript-tests.pl#L23-L77](https://github.com/proxmox/pve-guest-common/blob/master/src/tests/hookscript-tests.pl#L23-L77))

### 2.2 Exact `pre-stop` and `post-stop` Trigger Matrix

`_do_vm_stop` executes `exec_hookscript($conf, $vmid, 'pre-stop')`
whenever `$nocheck` is false, **before** branching on `$shutdown`
(QMP `guest-shutdown` / `system_powerdown`) versus hard stop (QMP
`quit` + `SIGTERM`/`SIGKILL`).
([QemuServer.pm#L6189-L6268](https://github.com/proxmox/qemu-server/blob/master/src/PVE/QemuServer.pm#L6189-L6268))

| Trigger | Internal Code Path | `pre-stop` Runs? | `post-stop` Runs? |
| --- | --- | --- | --- |
| `qm shutdown <vmid>` | `qm.pm` -> `API2::Qemu::vm_shutdown` -> `vm_stop(..., $shutdown=1)` -> `_do_vm_stop` | **Yes**, before ACPI/QGA shutdown | **Yes** |
| `qm stop <vmid>` | `qm.pm` -> `API2::Qemu::vm_stop` -> `vm_stop(..., $shutdown=0, $force=1)` -> `_do_vm_stop` | **Yes**, before QMP `quit` / `SIGTERM` | **Yes** |
| PVE Web UI **Shutdown** | `Config.js` / `CmdMenu.js` -> `POST /status/shutdown` -> `vm_shutdown` -> `_do_vm_stop` | **Yes**, before ACPI/QGA shutdown | **Yes** |
| PVE Web UI **Stop** | `Config.js` / `CmdMenu.js` -> `PVE.GuestStop` -> `POST /status/stop` -> `vm_stop` -> `_do_vm_stop` | **Yes**, before QMP `quit` / `SIGTERM` | **Yes** |
| Host shutdown (`pve-guests.service`) | `ExecStop=/usr/bin/pvesh --nooutput create /nodes/localhost/stopall` -> `API2::Nodes::stopall` -> `$create_stop_worker` -> `API2::Qemu->vm_shutdown(..., forceStop => 1, timeout => down // 180)` | **Yes**, for every running VM (reverse `order`) | **Yes** |
| `qm reboot` / Web UI **Reboot** | `API2::Qemu::vm_reboot` -> `vm_reboot` -> `_do_vm_stop(..., $shutdown=1)` | **Yes**, before shutdown (then `post-stop`, `pre-start`, `post-start`) | **Yes** |
| Guest OS `poweroff` / QEMU crash | QEMU closes QMP socket -> `qmeventd` -> `qm cleanup <vmid> <clean> <guest>` -> `vm_stop_cleanup` | **No** (`_do_vm_stop` is never called) | **Yes** |
| `qm reset` / Web UI **Reset** | `API2::Qemu::vm_reset` -> QMP `system_reset` | **No** | **No** |
| Live migration source | `vm_stop(..., $migratedfrom)` -> `kill 15` + `vm_stop_cleanup(..., $skip_hookscript=1)` | **No** | **No** |

Primary source references:
[qm.pm#L1435-L1439](https://github.com/proxmox/qemu-server/blob/master/src/PVE/CLI/qm.pm#L1435-L1439),
[Qemu.pm#L3926-L4269](https://github.com/proxmox/qemu-server/blob/master/src/PVE/API2/Qemu.pm#L3926-L4269),
[CmdMenu.js#L88-L112](https://github.com/proxmox/pve-manager/blob/master/www/manager6/qemu/CmdMenu.js#L88-L112),
[Config.js#L153-L222](https://github.com/proxmox/pve-manager/blob/master/www/manager6/qemu/Config.js#L153-L222),
[pve-guests.service#L18-L26](https://github.com/proxmox/pve-manager/blob/master/services/pve-guests.service#L18-L26),
[Nodes.pm#L2355-L2514](https://github.com/proxmox/pve-manager/blob/master/PVE/API2/Nodes.pm#L2355-L2514),
[qmeventd.c#L10-L19](https://github.com/proxmox/qemu-server/blob/master/src/qmeventd/qmeventd.c#L10-L19),
[qm.pm#L1121-L1198](https://github.com/proxmox/qemu-server/blob/master/src/PVE/CLI/qm.pm#L1121-L1198).

### 2.3 Timeouts and Locking Implications

- **No hookscript execution timeout**: `exec_hookscript` calls
  `PVE::Tools::run_command` (which delegates to `PVE::Cmd::run`)
  without a `timeout` argument, and `PVE::Cmd::run` defaults
  `$timeout` to `undef` (wait indefinitely).
  ([GuestHelpers.pm#L149](https://github.com/proxmox/pve-guest-common/blob/master/src/PVE/GuestHelpers.pm#L149),
  [Cmd.pm#L102-L124](https://github.com/proxmox/pve-common/blob/master/src/PVE/Cmd.pm#L102-L124))
- **Config lock held during `pre-stop`**: `_do_vm_stop` runs inside
  `PVE::QemuConfig->lock_config($vmid, ...)`. A slow or hung
  `pre-stop` hookscript blocks both the VM's config lock and the
  shutdown/stop task — and during host shutdown, `pve-guests.service`
  has `TimeoutSec=infinity`. Hookscripts **must** enforce their own
  short internal timeouts (e.g., when talking to a guest or QEMU
  sidecar socket).
  ([QemuServer.pm#L6296-L6310](https://github.com/proxmox/qemu-server/blob/master/src/PVE/QemuServer.pm#L6296-L6310),
  [pve-guests.service#L26](https://github.com/proxmox/pve-manager/blob/master/services/pve-guests.service#L26))
- **Shutdown timeout applies after `pre-stop`**: The VM shutdown
  timeout (`--timeout`, or `startup: down=<sec>`, defaulting to `60` s
  in `_do_vm_stop` and `180` s in `Nodes::stopall`) only begins
  counting after `pre-stop` returns and QMP shutdown is sent.
  ([QemuServer.pm#L6199-L6226](https://github.com/proxmox/qemu-server/blob/master/src/PVE/QemuServer.pm#L6199-L6226),
  [Nodes.pm#L2469](https://github.com/proxmox/pve-manager/blob/master/PVE/API2/Nodes.pm#L2469))

### 2.4 `snippets` Storage Requirement and Permissions

- **Validation (`check_hookscript`)**: Both `qm set --hookscript` and
  `exec_hookscript` call `PVE::GuestHelpers::check_hookscript`, which:
  1. Resolves the volid via `PVE::Storage::path` and requires volume
     type `snippets` (`<storage>:snippets/<filename>`). Only
     file-based storages (`dir`, `nfs`, `cifs`, `cephfs`, `btrfs`,
     etc.) support `snippets`; block storages (`lvm`, `lvmthin`,
     `zfspool`, `rbd`) do not.
  2. Calls `PVE::Storage::activate_storage($storecfg, $storeid)`.
  3. Verifies the file exists (`-f $path`) and is executable (`-x $path`).
  ([GuestHelpers.pm#L99-L118](https://github.com/proxmox/pve-guest-common/blob/master/src/PVE/GuestHelpers.pm#L99-L118),
  [Qemu.pm#L2396-L2399](https://github.com/proxmox/qemu-server/blob/master/src/PVE/API2/Qemu.pm#L2396-L2399))
- **`local` does NOT enable `snippets` by default**: Fresh PVE
  installations write `dir: local` with `content iso,vztmpl,backup`
  (PVE 8) or `content iso,vztmpl,backup,import` (PVE 9). Until
  `snippets` is added to `local`'s content types (e.g., via
  `pvesm set local --content iso,vztmpl,backup,import,snippets`),
  `activate_storage` will not auto-create `/var/lib/vz/snippets`, and
  `pvesm list` / Web UI snippet management will hide the storage.
  ([StorageConfig.pm#L24-L55](https://github.com/proxmox/pve-installer/blob/master/Proxmox/Install/StorageConfig.pm#L24-L55),
  [Plugin.pm#L2225-L2239](https://github.com/proxmox/pve-storage/blob/master/src/PVE/Storage/Plugin.pm#L2225-L2239))
- **Permissions and hotplug**: `hookscript` is not in any non-root
  option group in `check_vm_modify_config_perm`, so setting or
  deleting it via API/`qm set` is **`root@pam`-only**. It is listed in
  `$fast_plug_option`, so changes take effect immediately even while
  the VM is running.
  ([Qemu.pm#L1115-L1164](https://github.com/proxmox/qemu-server/blob/master/src/PVE/API2/Qemu.pm#L1115-L1164),
  [QemuServer.pm#L4420-L4434](https://github.com/proxmox/qemu-server/blob/master/src/PVE/QemuServer.pm#L4420-L4434))

---

## 3. `qm set` Configuration Mechanics

### 3.1 `args:` — Overwrite Semantics, Root-Only, and Parsing

- **Overwrites, never merges**: In `PVE::API2::Qemu::update_vm_api`,
  `args` hits the default branch
  `$conf->{pending}->{$opt} = $param->{$opt}`. Calling
  `qm set <vmid> --args "..."` completely replaces any existing `args:`
  line. Tools that add custom flags (such as
  `-device`/`-chardev`/`-fw_cfg` for `vdsm-pve`) must read the current
  `args:` value (e.g., `qm config <vmid>`), update it carefully, and
  write back the merged string.
  ([Qemu.pm#L2752-L2753](https://github.com/proxmox/qemu-server/blob/master/src/PVE/API2/Qemu.pm#L2752-L2753))
- **Pending on running VMs**: `args` is **not** in `$fast_plug_option`;
  on a running VM it is written under `[PENDING]` and only applied on
  the next cold stop/start (or `qm reboot`).
  ([QemuServer.pm#L4420-L4434](https://github.com/proxmox/qemu-server/blob/master/src/PVE/QemuServer.pm#L4420-L4434))
- **Root-only**: `args` falls through `check_vm_modify_config_perm`
  to `die "only root can set 'args' config\n"`.
  ([Qemu.pm#L1159-L1163](https://github.com/proxmox/qemu-server/blob/master/src/PVE/API2/Qemu.pm#L1159-L1163))
- **Command-line injection**: In `config_to_command`, `$conf->{args}`
  is tokenized with `PVE::Tools::split_args` (shell-like quoting,
  e.g., `-smbios 'type=0,vendor=FOO'`) and appended at the very end of
  the QEMU argv array.
  ([QemuServer.pm#L550-L561](https://github.com/proxmox/qemu-server/blob/master/src/PVE/QemuServer.pm#L550-L561),
  [QemuServer.pm#L3812-L3816](https://github.com/proxmox/qemu-server/blob/master/src/PVE/QemuServer.pm#L3812-L3816))

### 3.2 SCSI Limits (`scsi9`, `scsi10`, `scsi11+`) and `scsihw: virtio-scsi-single`

- **Slot limit**: `PVE::QemuServer::Drive::$MAX_SCSI_DISKS = 31` in
  both PVE 8 and PVE 9, providing **`scsi0` through `scsi30`** (31
  slots total). Therefore `scsi9`, `scsi10`, `scsi11`, and up to
  `scsi30` are all first-class supported slots.
  ([Drive.pm#L160](https://github.com/proxmox/qemu-server/blob/master/src/PVE/QemuServer/Drive.pm#L160),
  [Drive.pm#L706-L735](https://github.com/proxmox/qemu-server/blob/master/src/PVE/QemuServer/Drive.pm#L706-L735),
  [Drive.pm (PVE 8)#L151](https://github.com/proxmox/qemu-server/blob/stable-bookworm/src/PVE/QemuServer/Drive.pm#L151))
- **Controller mapping (`scsihw_infos` and `PCI.pm`)**:
  - `scsihw: virtio-scsi-single`: `maxdev = 1`, giving each `scsiN`
    its own dedicated controller `virtioscsiN` (`virtioscsi0` through
    `virtioscsi30` are all mapped on PCI bus 3, addresses 1..31), with
    `bus=virtioscsiN.0,channel=0,scsi-id=0,lun=N`. This enables
    per-disk `iothread=1`.
  - `scsihw: virtio-scsi-pci`: `maxdev = 256`, sharing a single
    controller `scsihw0` across all 31 drives.
  - `scsihw: lsi` (default) / `lsi53c810`: `maxdev = 7`, allocating a
    new controller (`scsihw0`..`scsihw4`) every 7 drives.
  ([DriveDevice.pm#L30-L50](https://github.com/proxmox/qemu-server/blob/master/src/PVE/QemuServer/DriveDevice.pm#L30-L50),
  [DriveDevice.pm#L93-L108](https://github.com/proxmox/qemu-server/blob/master/src/PVE/QemuServer/DriveDevice.pm#L93-L108),
  [PCI.pm#L249-L282](https://github.com/proxmox/qemu-server/blob/master/src/PVE/QemuServer/PCI.pm#L249-L282))

### 3.3 Host Block Device Passthrough (`/dev/disk/by-id/...`)

- **Syntax**: `qm set <vmid> --scsi11 /dev/disk/by-id/<id>[,options]`
  passes an unmanaged absolute host path directly as the drive's
  `file`.
- **Permissions**: `PVE::Storage::check_volume_access` enforces
  `Only root can pass arbitrary filesystem paths` (`root@pam` only).
  ([Storage.pm#L730-L733](https://github.com/proxmox/pve-storage/blob/master/src/PVE/Storage.pm#L730-L733))
- **Format & SCSI device type**:
  - Unmanaged paths default to `format=raw` (avoiding QEMU format
    probing) unless `format=...` is explicitly given.
    ([Drive.pm#L131-L155](https://github.com/proxmox/qemu-server/blob/master/src/PVE/QemuServer/Drive.pm#L131-L155))
  - `get_scsi_device_type` defaults to `scsi-hd` (emulated SCSI disk
    backed by the host block device, which supports `serial=`,
    `vendor=`, `product=`, and `write-cache`).
  - Only when `scsiblock=1` is set **and** `path_is_scsi` succeeds
    with SCSI type 0 does PVE emit `scsi-block` (full SCSI command
    passthrough; PVE warns this can trigger I/O errors under low or
    fragmented host memory, and `vendor`/`product` are disallowed).
    ([Drive.pm#L322-L330](https://github.com/proxmox/qemu-server/blob/master/src/PVE/QemuServer/Drive.pm#L322-L330),
    [Drive.pm#L1171-L1215](https://github.com/proxmox/qemu-server/blob/master/src/PVE/QemuServer/Drive.pm#L1171-L1215),
    [Qemu.pm#L1169-L1196](https://github.com/proxmox/qemu-server/blob/master/src/PVE/API2/Qemu.pm#L1169-L1196))
- **Replication restriction**: Non-managed/pass-through volumes cannot
  be added to a replicated VM unless `replicate=0` is set.
  ([Qemu.pm#L2360-L2367](https://github.com/proxmox/qemu-server/blob/master/src/PVE/API2/Qemu.pm#L2360-L2367))

### 3.4 VirGL (`vga: virtio-gl`) and Host Packages

- **QEMU flags generated**: Setting `vga: virtio-gl` (or
  `vga: virtio-gl,memory=<MiB>`) causes `qemu-server` to emit:
  - `-device virtio-vga-gl,...` on `x86_64` (or `virtio-gpu-gl` on
    `aarch64`), with optional `memory` converted to
    `max_hostmem=<bytes>`.
  - `-display egl-headless,gl=core` alongside the standard VNC UNIX
    socket (`-vnc unix:/var/run/qemu-server/<vmid>.vnc,password=on`).
  ([QemuServer.pm#L1457-L1503](https://github.com/proxmox/qemu-server/blob/master/src/PVE/QemuServer.pm#L1457-L1503),
  [QemuServer.pm#L3415-L3420](https://github.com/proxmox/qemu-server/blob/master/src/PVE/QemuServer.pm#L3415-L3420))
- **Host packages (PVE 8 and PVE 9)**:
  - `pve-qemu-kvm` has `Build-Depends: libvirglrenderer-dev` and
    `Depends: ${shlibs:Depends}`, so **`libvirglrenderer1` is already
    pulled in automatically** as a runtime dependency on both PVE 8
    and PVE 9.
  - However, `libgl1` is only in `Suggests: libgl1`, and OpenGL/EGL
    userspace libraries are not installed by default. Both the PVE 8
    and PVE 9 official `qm` manuals explicitly instruct:
    ```bash
    apt install libgl1 libegl1
    ```
  ([pve-qemu control (master)](https://github.com/proxmox/pve-qemu/blob/master/debian/control#L35-L58),
  [pve-qemu control (PVE 8)](https://github.com/proxmox/pve-qemu/blob/stable-bookworm/debian/control),
  [qm.adoc#L1044-L1053](https://github.com/proxmox/pve-docs/blob/master/qm.adoc#L1044-L1053),
  [qm.adoc (PVE 8)#L987-L996](https://github.com/proxmox/pve-docs/blob/stable-bookworm/qm.adoc#L987-L996))

### 3.5 `tags` and `description` (`notes`) Metadata in `<vmid>.conf`

- Both `tags` and `description` are in `$fast_plug_option`, so
  `qm set` commits them immediately even on running VMs.
  ([QemuServer.pm#L4420-L4434](https://github.com/proxmox/qemu-server/blob/master/src/PVE/QemuServer.pm#L4420-L4434))
- **`tags`**:
  - Validated against `pve-tag-list`, where each tag matches
    `[a-z0-9_][a-z0-9_\-\+\.]*` (case-insensitive).
  - Stored as a semicolon-separated string (`tags: tag1;tag2`),
    normalized and deduplicated by `PVE::GuestHelpers::get_unique_tags`
    (respecting datacenter `tag-style` case-sensitivity).
  - `qm set <vmid> --tags "..."` **overwrites** the entire tag list
    (so read-modify-write is required to add a tag without removing
    existing user tags).
  ([JSONSchema.pm#L891-L904](https://github.com/proxmox/pve-common/blob/master/src/PVE/JSONSchema.pm#L891-L904),
  [Qemu.pm#L2706-L2711](https://github.com/proxmox/qemu-server/blob/master/src/PVE/API2/Qemu.pm#L2706-L2711),
  [GuestHelpers.pm#L376-L385](https://github.com/proxmox/pve-guest-common/blob/master/src/PVE/GuestHelpers.pm#L376-L385))
- **`description` (shown as "Notes" in the Web UI)**:
  - Maximum length is **8 KiB (`maxLength => 1024 * 8`)** in both
    PVE 8 and PVE 9 (validated by `pve8to9`).
  - Serialized at the top of `/etc/pve/qemu-server/<vmid>.conf` as
    comment lines (`#` followed by `PVE::Tools::encode_text` per
    line), rather than a `description:` key.
  - Omitted when copying config into snapshots and preserved across
    snapshot rollbacks.
  ([QemuServer.pm#L373-L379](https://github.com/proxmox/qemu-server/blob/master/src/PVE/QemuServer.pm#L373-L379),
  [QemuServer.pm#L2000-L2008](https://github.com/proxmox/qemu-server/blob/master/src/PVE/QemuServer.pm#L2000-L2008),
  [QemuServer.pm#L2143-L2152](https://github.com/proxmox/qemu-server/blob/master/src/PVE/QemuServer.pm#L2143-L2152),
  [AbstractConfig.pm#L926-L961](https://github.com/proxmox/pve-guest-common/blob/master/src/PVE/AbstractConfig.pm#L926-L961))

---

## 4. Proxmox VE 8 (Debian 12) vs. Proxmox VE 9 (Debian 13) Differences

| Area | Proxmox VE 8 (Debian 12 Bookworm) | Proxmox VE 9 (Debian 13 Trixie) | Primary Source |
| --- | --- | --- | --- |
| Base OS & Python | Debian 12; default `python3` is **3.11** | Debian 13; default `python3` is **3.13** | [Debian Bookworm/Trixie](https://www.debian.org/releases/) |
| QEMU & Drive CLI | QEMU 8/9 (`-drive`) | QEMU 10+ (switches to `-blockdev` and explicit `device_id` / `write-cache` on machine version `>= 10.0`) | [DriveDevice.pm#L81-L212](https://github.com/proxmox/qemu-server/blob/master/src/PVE/QemuServer/DriveDevice.pm#L81-L212), [PVE 9 Upgrade](https://pve.proxmox.com/wiki/Upgrade_from_8_to_9) |
| `qm disk import` / `qm importdisk` | Both commands exist (`importdisk` aliases `disk import`), `--format`, `--target-disk`; checks `content->{images}` | Same CLI & alias; checks granular `vm-vol` content allowance, locks config around `template_create`, and supports qcow2-on-LVM via `--target-image-opts` (`discard-no-unref=true`) | [qm.pm#L630-L722](https://github.com/proxmox/qemu-server/blob/master/src/PVE/CLI/qm.pm#L630-L722), [qm.pm (PVE 8)#L606-L693](https://github.com/proxmox/qemu-server/blob/stable-bookworm/src/PVE/CLI/qm.pm#L606-L693), [QemuImage.pm#L138-L177](https://github.com/proxmox/qemu-server/blob/master/src/PVE/QemuServer/QemuImage.pm#L138-L177) |
| `qm disk resize` | Synchronous CLI call | Async worker with `$upid_exit` | [qm.pm#L1462-L1466](https://github.com/proxmox/qemu-server/blob/master/src/PVE/CLI/qm.pm#L1462-L1466) |
| Thick LVM (`lvm`) | `raw` only; new LVs inherit default autoactivation | Supports `snapshot-as-volume-chain` (`qcow2` on LVs, defaulting to `qcow2` when enabled); new LVs created with `--setautoactivation n` | [LVMPlugin.pm#L1229-L1237](https://github.com/proxmox/pve-storage/blob/master/src/PVE/Storage/LVMPlugin.pm#L1229-L1237), [LVMPlugin.pm#L1550-L1560](https://github.com/proxmox/pve-storage/blob/master/src/PVE/Storage/LVMPlugin.pm#L1550-L1560), [pve8to9.pm#L1868-L1874](https://github.com/proxmox/pve-manager/blob/master/PVE/CLI/pve8to9.pm#L1868-L1874) |
| LVM-thin (`lvmthin`) | `raw` only; new thin LVs inherit default autoactivation | `raw` only; `alloc_image` runs `lvchange --setautoactivation n` after `lvcreate -aly` | [LvmThinPlugin.pm#L101-L146](https://github.com/proxmox/pve-storage/blob/master/src/PVE/Storage/LvmThinPlugin.pm#L101-L146), [pve8to9.pm#L1868-L1874](https://github.com/proxmox/pve-manager/blob/master/PVE/CLI/pve8to9.pm#L1868-L1874) |
| Granular storage content types | `images`, `rootdir`, `iso`, `vztmpl`, `backup`, `snippets`, `import` | Adds `vm-vol`, `vm-state`, `ct-vol` alongside `images`/`rootdir`; default installer `dir: local` includes `import` (still not `snippets`) | [DirPlugin.pm#L25-L42](https://github.com/proxmox/pve-storage/blob/master/src/PVE/Storage/DirPlugin.pm#L25-L42), [StorageConfig.pm#L24-L55](https://github.com/proxmox/pve-installer/blob/master/Proxmox/Install/StorageConfig.pm#L24-L55) |
| Hookscripts | 4 phases (`pre-start`, `post-start`, `pre-stop`, `post-stop`); `post-stop` driven from `qm cleanup` | Adds `post-pci-prepare` phase (with `PVE_HOOK_*` env vars) and `/run/qemu-server/<vmid>.cleanup` flag so `vm_stop_cleanup` fires `post-stop` consistently | [PCI.pm#L749-L751](https://github.com/proxmox/qemu-server/blob/master/src/PVE/QemuServer/PCI.pm#L749-L751), [RunState.pm#L205-L228](https://github.com/proxmox/qemu-server/blob/master/src/PVE/QemuServer/RunState.pm#L205-L228), [QemuServer.pm#L6177-L6185](https://github.com/proxmox/qemu-server/blob/master/src/PVE/QemuServer.pm#L6177-L6185) |
| VirGL (`vga: virtio-gl`) | `libvirglrenderer1` via `pve-qemu-kvm` shlibs; `apt install libgl1 libegl1` required on host | Unchanged: `libvirglrenderer1` via shlibs; `apt install libgl1 libegl1` required on host | [pve-qemu control](https://github.com/proxmox/pve-qemu/blob/master/debian/control#L35-L58), [qm.adoc#L1044-L1053](https://github.com/proxmox/pve-docs/blob/master/qm.adoc#L1044-L1053) |
| SCSI slots & `args:` | `MAX_SCSI_DISKS = 31` (`scsi0`..`scsi30`); `args:` overwrites | Unchanged | [Drive.pm#L160](https://github.com/proxmox/qemu-server/blob/master/src/PVE/QemuServer/Drive.pm#L160), [Qemu.pm#L2752-L2753](https://github.com/proxmox/qemu-server/blob/master/src/PVE/API2/Qemu.pm#L2752-L2753) |
| `description` limit | 8 KiB (`1024 * 8`) | 8 KiB (`1024 * 8`); `pve8to9` flags existing configs exceeding 8 KiB | [QemuServer.pm#L378](https://github.com/proxmox/qemu-server/blob/master/src/PVE/QemuServer.pm#L378), [pve8to9.pm#L2086-L2096](https://github.com/proxmox/pve-manager/blob/master/PVE/CLI/pve8to9.pm#L2086-L2096) |
