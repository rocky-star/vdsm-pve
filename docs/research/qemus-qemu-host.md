# Research: `qemus/qemu-host` CLI Flags, Multi-VM Isolation, and Shutdown Protocol

**Issue:** `rocky-star/vdsm-pve#3`
**Primary sources inspected:**
- [`qemus/qemu-host`][repo] tag `v2.06` (commit `7d07e8d`), `master`
  (commit `9c560fe`), and GitHub Releases (`v1.x`–`v2.06`)
- [`ghcr.io/qemus/qemu-host:2.06`][ghcr] OCI manifest index
- [`vdsm/virtual-dsm`][vdsm-repo] (commit `e454965`) as a cross-check
  for real-world QEMU wiring and shutdown usage

## Executive Summary

`qemus/qemu-host` is a single-file, zero-dependency Go sidecar
([`src/main.go`][main-go], 871 lines; [`src/go.mod`][go-mod]) that
speaks Virtual DSM's proprietary 4096-byte binary `vchannel` protocol
over a virtio-serial chardev and exposes a minimal JSON HTTP control
API for host-initiated queries and graceful shutdown.

1. **CLI interface:** Exposes 13 standard Go `flag` options covering
   guest/host metadata (`-cpu`, `-cpu_arch`, `-model`, `-mac`,
   `-hostsn`, `-guestsn`, `-version`, `-ts`, `-build`, `-fixNumber`),
   listeners (`-addr`, `-api`), and API timeout (`-timeout`). Reads no
   environment variables and has no verbosity or log-level flags.
2. **Multi-VM isolation:** Fully safe for concurrent multi-VM use on a
   single Proxmox host as long as each VM runs its own `qemu-host`
   process with isolated `-addr` and `-api` endpoints. Starting in
   `v2.06`, both flags accept Unix domain sockets, avoiding TCP port
   management entirely. There are no hardcoded lockfiles, PID files, or
   `/tmp` paths. The only shared-filesystem caveat is `runOnce()`,
   which executes `<executable-dir>/print.sh` if present next to the
   binary; do not place `print.sh` beside a shared host binary.
3. **HTTP control & graceful shutdown:** Registers only `/read`,
   `/write`, and catch-all `/` (no `/health` or `/ready` route).
   Graceful shutdown uses `GET /read?command=6&timeout=<sec>`, which
   has a special exemption treating an empty guest payload as HTTP 200
   `{"status":"success","data":null,"message":null}`. Every error
   (disconnected guest, timeout, bad parameter, unknown route) returns
   HTTP `500` with `{"status":"error","data":null,"message":"..."}`.
   All API calls serialize on a single global mutex (`writerMu`).
4. **Releases & verification:** Latest release is [`v2.06`][rel-206]
   (2026-07-18; `master` has zero `src/` changes since `v2.06`).
   GitHub Releases ships a single static `linux/amd64` binary named
   `qemu-host.bin` (8,965,013 bytes) with a GitHub-computed SHA-256
   digest in the Releases API (`bce765d3...2496dc`), and no separate
   checksum or signature files. `linux/arm64` is published only inside
   the multi-arch OCI image `ghcr.io/qemus/qemu-host:2.06` (`provenance:
   false`), not on GitHub Releases.

---

## 1. CLI Flags, Defaults, Logging, and Environment Variables

All CLI flags are registered with Go's standard `flag` package in
[`src/main.go#L109-L122`][main-flags] (so `-flag=value`, `-flag value`,
and `--flag=value` all work).

| Flag | Type | Default | Validation / Transform | Protocol Usage |
| :--- | :--- | :--- | :--- | :--- |
| `-cpu` | `int` | `1` | Must be `>= 1`; exits via `log.Fatal` otherwise ([L234-L236][main-validate]) | Command `7`: `vcpu_num` and suffix of `cpuinfo` (`"<cpu_arch>, <cpu>"`) ([L485-L486][main-payload]) |
| `-cpu_arch` | `string` | `"QEMU, Virtual CPU, X86_64"` | None | Command `7`: prefix of `cpuinfo` ([L485][main-payload]) |
| `-version` | `string` | `"2.6.5-12202"` | None | Command `8`: `version` field in VMM metadata JSON ([L499][main-payload]) |
| `-ts` | `int` | `int(time.Now().Unix())` | None | Command `8`: `timestamp` field in VMM metadata JSON ([L498][main-payload]) |
| `-fixNumber` | `int` | `0` | None | Command `4`: `smallfixnumber` field in host version JSON ([L473][main-payload]) |
| `-build` | `int` | `69057` | None | Command `4`: `buildnumber` field in host version JSON ([L472][main-payload]) |
| `-model` | `string` | `"Virtualhost"` | None | Command `15`: Host model string ([L533][main-payload]) |
| `-mac` | `string` | `"00:00:00:00:00:00"` | `-` replaced with `:`, lowercased ([L530][main-payload]) | Command `14`: Host MAC address ([L530][main-payload]) |
| `-hostsn` | `string` | `"0000000000000"` | Uppercased ([L527][main-payload], [L811][main-ids]) | Command `13` (Host SN) and Command `12` (Cluster UUID = `md5("h" + upper(hostsn))`) ([L523][main-payload], [L810-L820][main-ids]) |
| `-guestsn` | `string` | `"0000000000000"` | Uppercased ([L478][main-payload], [L815][main-ids]) | Command `5` (Guest SN), Command `11` (Guest UUID = `md5("g" + upper(guestsn))`), and outbound `REQ.GuestUUID` ([L519][main-payload], [L555][main-newreq], [L814-L820][main-ids]) |
| `-addr` | `string` | `"0.0.0.0:12345"` | Non-empty; Unix path must be absolute ([L165-L192][main-parse]) | Guest `vchannel` listener (TCP or Unix socket) ([L135][main-main]) |
| `-api` | `string` | `":2210"` | Same `parseListener` rules as `-addr` ([L142][main-main]) | HTTP control API listener (TCP or Unix socket) ([L142-L149][main-main]) |
| `-timeout` | `int` | `10` | Must be `1 <= timeout <= 9223372036` (`maxTimeoutSeconds`) ([L91][main-const], [L237-L239][main-validate]) | Default timeout in seconds for `/read` when `timeout` query param is omitted ([L743][main-parsetimeout]) |

### Notable Details & Quirks

- **Listener syntax (`-addr` and `-api`):** Both flags pass through
  `parseListener()` ([`src/main.go#L165-L192`][main-parse]):
  - `unix:/abs/path` or bare `/abs/path` (`filepath.IsAbs`) -> Unix
    domain socket (`net.Listen("unix", path)`). Relative Unix paths
    are rejected.
  - `tcp:host:port` or any other non-empty string (e.g. `:2210`,
    `127.0.0.1:2210`) -> TCP (`net.Listen("tcp", address)`).
  - Unix socket support for `-addr` and `-api` was introduced in
    `v2.06` ([commit `17e05d9`][commit-unix]). In `v2.05` and earlier,
    both listeners were TCP-only
    ([`v2.05/src/main.go#L82-L92`][v205-main]).
- **CPU description formatting:** In `payload()` for Command `7`,
  `qemu-host` joins `*GuestCPUArch` and `*GuestCPUs` as
  `"<cpu_arch>, <cpu>"` ([L485][main-payload]). In
  [`vdsm/virtual-dsm` `src/serial.sh`][vdsm-serial], custom CPU names
  are formatted as `"${HOST_CPU%%,*},,"` so that DSM receives a
  comma-delimited string with empty family/suffix fields.
- **Bind address security:** Default `-api :2210` and
  `-addr 0.0.0.0:12345` bind all network interfaces without
  authentication. For Proxmox deployments, always bind to a per-VM
  Unix socket path or `127.0.0.1`.
- **Logging and verbosity:** There are no `-debug`, `-verbose`,
  `-quiet`, or `-log-file` flags. Operational events (`Version ...`,
  `Guest connected`, `Disconnected: ...`, `Received: ...`,
  `Replied: ...`, `Request: ...`, `Command: ...`) print unconditionally
  to `stdout` via `fmt.Print*`, while errors and `API: <msg>` lines go
  to `stderr` via Go's default `log` package. `vdsm/virtual-dsm` mutes
  normal output by redirecting `stdout` to `/dev/null` unless
  `HOST_DEBUG` is enabled ([`src/serial.sh`][vdsm-serial]).
- **Environment variables:** None. `src/main.go` performs zero
  `os.Getenv` or `os.LookupEnv` calls.
- **Binary version injection:** `-version` sets the emulated VMM
  version returned to DSM, not the `qemu-host` release version. The
  binary's own `main.Version` string is injected at build time via
  `-ldflags "-X main.Version=$VERSION_ARG"`
  ([`Dockerfile#L12`][dockerfile]) and printed once at startup
  (`Version %s started listening on %s\n`, [L151][main-main]).
- **Exit code quirk on bind failure:** `validateOptions()` calls
  `log.Fatal` (exit code `1`), and `http.Serve` errors call
  `log.Fatalf` (exit code `1`), but `openListener()` failures in
  `main()` only call `log.Println(...)` and `return` — exiting with
  status **`0`** ([`src/main.go#L135-L147`][main-main]). Supervisors
  must therefore check that the process stayed alive and created its
  sockets rather than relying solely on a non-zero exit code.

---

## 2. Multi-VM Concurrency and Isolation on a Single Host

**Verdict:** Multiple `qemu-host` instances can run concurrently on a
single Proxmox VE host with complete isolation, provided each VM runs
its own `qemu-host` process with dedicated `-addr` and `-api` endpoints.

### Audit of Potential Collision Points

1. **One process per VM (mandatory):** Each `qemu-host` process stores
   a single global `activeConnection *connectionState`
   ([`src/main.go#L100`][main-globals], [`L283-L293`][main-conn]). If a
   second client connects to `-addr`, `setConnection()` replaces
   `activeConnection`, fails any in-flight API call with `"guest
   connection was replaced"`, and closes the previous connection. A
   single instance cannot multiplex multiple VMs.
2. **Default ports collide if flags are omitted:** Defaults
   (`0.0.0.0:12345` and `:2210`) collide on the second instance unless
   overridden per VM.
3. **No hardcoded files, lockfiles, PID files, or `/tmp` state:** A
   full audit of all 871 lines of [`src/main.go`][main-go] confirms no
   hardcoded paths, lockfiles, PID files, or `/tmp` usage.
4. **Unix socket lifecycle (`v2.06+`):**
   - `openListener()` calls `removeSocket()` before `net.Listen("unix",
     path)` ([L215-L219][main-open]). If the path already exists and is
     a Unix socket (`os.ModeSocket`), it unlinks it; if it is a regular
     file or directory, startup fails safely without deleting it
     ([L194-L207][main-open]).
   - `openListener()` does **not** create parent directories
     (`os.MkdirAll` is never called) and does **not** `chmod` sockets
     (permissions follow the process `umask`).
   - `openListener()` sets `unixListener.SetUnlinkOnClose(true)`
     ([L226-L228][main-open]) and `main()` defers `Close()`. However,
     `qemu-host` installs **no `os/signal` handler**; `SIGTERM` or
     `SIGKILL` terminates the process before deferred `Close()` runs,
     leaving stale `.sock` files on disk. The supervisor/hookscript
     should remove per-VM socket files on VM stop (though the next
     startup will also safely unlink stale sockets via `removeSocket`).
5. **Hidden side effect — `<executable-dir>/print.sh`:**
   - Handling guest requests for Command `5` (Guest SN), `11` (Guest
     UUID), `12` (Cluster UUID), or `13` (Host SN) calls `runOnce()`
     ([L477][main-payload], [L518][main-payload], [L522][main-payload],
     [L526][main-payload]).
   - `runOnce()` checks for a file named `print.sh` in
     `filepath.Dir(os.Executable())` and, if it exists, executes it
     asynchronously with **no arguments**, once per boot (`executed`
     atomic flag resets when the guest sends Command `3` "Guest power")
     ([L336-L338][main-proc], [L822-L871][main-runonce]).
   - **Multi-VM hazard:** If multiple VMs invoke a shared binary (e.g.
     `/usr/local/bin/qemu-host`), do **not** place any `print.sh` in
     the same directory. When absent, `runOnce()` is a no-op.
6. **Hardcoded `GuestID`:** `newRequest()` sets `REQ.GuestID = 10000000`
   in outbound packets ([L556][main-newreq]). Because each VM has an
   isolated point-to-point virtio-serial channel and dedicated
   `qemu-host` process, this does not cause cross-VM collisions.

### Recommended Per-VM Wiring Pattern

Following `vdsm/virtual-dsm` ([`src/serial.sh`][vdsm-serial]), give
each VM `<vmid>` a dedicated runtime directory (e.g.
`/run/vdsm-pve/<vmid>/`):

- `qemu-host` flags:
  `-addr=/run/vdsm-pve/<vmid>/vchannel.sock`
  `-api=/run/vdsm-pve/<vmid>/api.sock`
- QEMU args (where `qemu-host` listens and QEMU connects as a
  reconnecting client):
  ```text
  -device virtio-serial-pci,id=virtio-serial0,bus=pci.0,addr=0x3
  -chardev socket,id=charchannel0,path=/run/vdsm-pve/<vmid>/vchannel.sock,reconnect-ms=1000
  -device virtserialport,bus=virtio-serial0.0,nr=1,chardev=charchannel0,id=channel0,name=vchannel
  ```
- Wait for both Unix sockets (`test -S`) while confirming the
  `qemu-host` PID is still alive before starting QEMU (matching
  `waitForSocket` in [`vdsm/virtual-dsm` `src/serial.sh`][vdsm-serial]).

---

## 3. HTTP Control API and Graceful Shutdown Protocol

### Wire Protocol Summary

Over `-addr`, host and guest exchange fixed 4096-byte packets
(`PacketSize = 4096`): a 64-byte little-endian `REQ` header followed by
up to 4031 bytes of null-padded payload
(`maxPayloadSize = 4096 - 64 - 1`, reserving a trailing NUL byte)
([`src/main.go#L51-L91`][main-const], [`L418-L436`][main-encode]). Outbound API requests use
`IsReq=1, IsResp=0, SubCommand=1, ReqLength=0, GuestID=10000000`,
`GuestUUID=md5("g"+upper(guestsn))`, and a random `RandID`
([L552-L565][main-newreq]). Inbound guest responses are matched solely
by `CommandID` and active connection pointer (`RandID` is not required
to match) ([L591-L610][main-deliver]).

### HTTP Routes and Query Parameters

`httpListener()` registers three handlers on `http.NewServeMux()` with
no authentication and no HTTP method filtering (`GET`, `POST`, etc. all
behave identically) ([`src/main.go#L242-L254`][main-http]):

| Route | Query Params | Wire Behavior |
| :--- | :--- | :--- |
| `/read` | `command=<int >= 1>` (required), `timeout=<int 1..max>` (optional; default `-timeout` = `10`s) | Sends `REQ` with `NeedResponse=1`; blocks until guest responds with matching `CommandID`, disconnects, or timer expires ([L625-L697][main-read]). |
| `/write` | `command=<int >= 1>` (required); `timeout` ignored | Sends `REQ` with `NeedResponse=0`; returns HTTP `200` immediately after writing the 4096-byte packet to the socket ([L699-L724][main-write]). |
| `/` (catch-all) | Ignored | Always returns HTTP `500` with `{"status":"error","data":null,"message":"No command specified"}` ([L762-L764][main-home]). |

### Response Format and HTTP Status Codes

Every response sets `Content-Type: application/json` and encodes
`{"status": "...", "data": ..., "message": ...}`
([L81-L85][main-const], [L766-L808][main-home]):

- **Success (`ok()`):** HTTP `200 OK`, `status: "success"`,
  `message: null`. `apiData()` sets `data` to `null` if trimmed payload
  is empty, embeds valid `{...}` or `[...]` payloads as raw JSON
  objects/arrays (not escaped strings), and returns any other non-empty
  text as a JSON string ([L779-L799][main-home]).
- **Error (`fail()`):** HTTP **`500 Internal Server Error`** for **all**
  error conditions (never `400`, `404`, `503`, or `504`), with
  `status: "error"`, `data: null`, and `message` capitalized on its
  first byte ([L766-L777][main-home]).

### Complete Error Matrix

| Condition | HTTP Status | `message` | Source |
| :--- | :--- | :--- | :--- |
| Unknown route or `/` | `500` | `No command specified` | [L763][main-home] |
| Missing `command` param | `500` | `No command specified` | [L729][main-parseparam] |
| Non-integer or `< 1` `command` | `500` | `Failed to parse command: <val>` | [L734][main-parseparam] |
| Invalid or out-of-range `timeout` | `500` | `Failed to parse timeout: <val>` | [L748][main-parsetimeout] |
| No guest connected (`activeConnection == nil`) | `500` | `No connection to guest` | [L643][main-read], [L711][main-write] |
| Pending slot already occupied | `500` | `A previous request is still pending` | [L655][main-read] |
| Socket write error on `/read` | `500` | `Failed reading command <id> from guest: <err>` | [L663][main-read] |
| Socket write error on `/write` | `500` | `Failed sending command <id> to guest: <err>` | [L719][main-write] |
| Timeout waiting for guest reply | `500` | `Timeout while reading command <id> from guest` | [L676][main-read] |
| Guest disconnects mid-`/read` | `500` | `Failed reading command <id> from guest: guest disconnected` | [L302][main-conn], [L686][main-read] |
| New guest connection replaces active one mid-`/read` | `500` | `Failed reading command <id> from guest: guest connection was replaced` | [L290][main-conn], [L686][main-read] |
| Guest replies with empty payload (`command != 6`) | `500` | `Received no data for command <id>` | [L691-L694][main-read] |

### Graceful Shutdown Behavior (`command=6`)

Virtual DSM ignores ACPI `system_powerdown`, so graceful shutdown must
use `qemu-host` Command `6` (`"Guest shutdown"`)
([`vdsm/virtual-dsm` `src/power.sh`][vdsm-power]).

- **Invocation:**
  `curl --unix-socket /run/vdsm-pve/<vmid>/api.sock -sS -m 92 "http://localhost/read?command=6&timeout=90"`
- **Special empty-payload exemption:** In `read()`, empty payloads
  normally fail with HTTP `500`, **except** for `commandID == 6`:
  `if resp.data == "" && commandID != 6 { fail(...) }`
  ([`src/main.go#L691-L696`][main-read]). When DSM acknowledges
  shutdown with an empty reply, `qemu-host` returns HTTP `200` and
  `{"status":"success","data":null,"message":null}`.
- **Shutdown vs. disconnect race:** If the guest shuts down and closes
  the vchannel before sending the Command `6` response packet,
  `clearConnection()` fails the pending waiter immediately with HTTP
  `500` and `"Failed reading command 6 from guest: guest disconnected"`
  ([L295-L303][main-conn], [L685-L688][main-read]). Shutdown callers
  should check whether QEMU is already exiting rather than treating a
  mid-shutdown disconnect as a hard failure.
- **Why `/read` instead of `/write`:** `/write?command=6` sets
  `NeedResponse=0` and returns immediately after writing the packet,
  giving no confirmation that DSM accepted or completed shutdown prep.
  `/read?command=6&timeout=<sec>` blocks until DSM confirms readiness to
  power off (matching `vdsm/virtual-dsm`'s `API_TIMEOUT=90` with `curl
  -m $((API_TIMEOUT+2))`, [`src/power.sh`][vdsm-power]).
- **Global serialization lock:** Both `/read` and `/write` hold
  `writerMu.Lock()` for their entire execution, including the full
  `timeout` wait on `/read` ([L626-L627][main-read],
  [L700-L701][main-write]). A 90-second shutdown `/read` blocks any
  concurrent `/read` or `/write` call on the same `qemu-host` instance.

### Known Command IDs

Defined in `commandsName` ([L27-L44][main-cmds]) and `payload()`
([L465-L541][main-payload]):

| ID | Name | Direction & Behavior |
| :--- | :--- | :--- |
| `2` | Guest info | Named in map; no host responder |
| `3` | Guest power | Guest -> host notification; resets `executed` (`runOnce` guard) to `false` ([L336-L338][main-proc]) |
| `4` | Host version | Host answers `{"buildnumber":<build>,"smallfixnumber":<fixNumber>}` |
| `5` | Guest SN | Host answers uppercase `-guestsn`; triggers `runOnce()` |
| `6` | Guest shutdown | Host -> guest via `/read?command=6`; empty response accepted as success |
| `7` | Guest CPU info | Host answers `{"cpuinfo":"<cpu_arch>, <cpu>","vcpu_num":<cpu>}` |
| `8` | VM version | Host answers `{"id":"Virtualization","name":"Virtual Machine Manager","timestamp":<ts>,"version":"<version>"}` |
| `9` | Host version | Named in map; no host responder |
| `10` | Get Guest Info | Bidirectional: host -> guest `/read?command=10` returns guest JSON (`data.ip`, `data.dsm_setting.data.http_port`, used by [`vdsm/virtual-dsm` `src/print.sh`][vdsm-print]); guest -> host answered with `{"detail":[{"success":false,"type":"set_net"}]}` |
| `11` | Guest UUID | Host answers `uuid(md5("g" + upper(guestsn)))`; triggers `runOnce()` |
| `12` | Cluster UUID | Host answers `uuid(md5("h" + upper(hostsn)))`; triggers `runOnce()` |
| `13` | Host SN | Host answers uppercase `-hostsn`; triggers `runOnce()` |
| `14` | Host MAC | Host answers lowercase `-mac` with `-` replaced by `:` |
| `15` | Host model | Host answers `-model` |
| `16` | Update Deadline | Host answers `"9223372036854775807"` (`0x7fffffffffffffff`) |
| `17` | Guest Timestamp | Named in map; no host responder |

### Readiness and Health Checks

There is **no dedicated `/health`, `/ready`, or `/status` endpoint**
(any unrecognized path hits `home()` and returns HTTP `500` `"No
command specified"`).

- **Sidecar startup readiness:** Wait for both Unix sockets (`test -S`)
  or TCP listen ports while verifying the process is alive. Note that
  `main()` opens `-addr` before `-api`, then starts `go
  httpListener(apiListener)` ([L135-L149][main-main]).
- **Guest agent readiness:** Poll `GET /read?command=10&timeout=5`.
  - Before QEMU/guest connects: returns HTTP `500` `"No connection to
    guest"` immediately.
  - Once DSM's guest agent is up: returns HTTP `200` with
    `status: "success"` and guest IP / DSM `http_port` metadata (the
    exact pattern used in
    [`vdsm/virtual-dsm` `src/print.sh`][vdsm-print]).

---

## 4. Release Artifacts, Architectures, Versioning, and Verification

### Versioning & Current State

- **Latest release:** [`v2.06`][rel-206], published
  `2026-07-18T09:31:44Z`, tagged at commit
  `7d07e8d1922d2328ac4116864216e94ffaca7521`.
- **Difference between `v2.06` and `master`:** `master`
  (`9c560fe27b46cef19811af59dd2b29d313617d0e`, 2026-11-15) is 9 commits
  ahead of `v2.06`, modifying only CI workflows, Dependabot/Renovate
  configs, and `readme.md` (including dropping Docker Hub in favor of
  GHCR in [commit `e132256`][commit-build]). Zero files in `src/` or
  `Dockerfile` have changed since `v2.06`.
- **Versioning convention:** GitHub tags use `vMAJOR.MINOR` with a
  two-digit minor (`v2.05`, `v2.06`); OCI image tags drop the `v`
  (`2.06`, `latest`) ([`.github/workflows/build.yml`][build-yml]).
- **Release history:** 25 GitHub Releases (`v1.x` through `v2.06`).
  Releases `v2.04` and earlier have **no attached binary assets**;
  only [`v2.05`][rel-205] and [`v2.06`][rel-206] attach a binary.

### Artifact Naming and Architectures

| Distribution Channel | Artifact / Tag | Architectures | Notes |
| :--- | :--- | :--- | :--- |
| GitHub Release [`v2.06`][rel-206] | `qemu-host.bin` (8,965,013 bytes) | **`linux/amd64` only** | Verified ELF header: 64-bit little-endian static ELF (`ET_EXEC`, `EM_X86_64` = `0x3e`, `CGO_ENABLED=0`). Extracted on `ubuntu-latest` by `shrink/actions-docker-extract@v4` without a platform flag ([`build.yml#L57-L62`][build-yml]). |
| GHCR [`ghcr.io/qemus/qemu-host:2.06`][ghcr] | `FROM scratch` image containing `/qemu-host.bin` | **`linux/amd64`** and **`linux/arm64`** | OCI image index manifests: `amd64` `sha256:b98a98a6cf6db01bf805c94b5aa4dae0f4c5463ff24815c253482a2554ddfd4e`, `arm64` `sha256:9bb4192c156bf1c25b49fd557dd3f22381e2c6b623b2a0ec9143695c2c47ca34`. Built with `CGO_ENABLED=0` on `golang:1.26-alpine` ([`Dockerfile`][dockerfile]). |
| Windows / macOS builds | None | None | Not built in CI or releases. |

Note that [`vdsm/virtual-dsm` `Dockerfile`][vdsm-dockerfile] obtains
its multi-arch binary via
`COPY --chmod=755 --from=ghcr.io/qemus/qemu-host:2.06 /qemu-host.bin /run/host.bin`.

### Checksums and Verification Availability

- **No separate checksum or signature assets:** Releases do not attach
  `SHA256SUMS`, `.sha256`, GPG `.asc`/`.sig`, or Sigstore/cosign
  bundles, and `build.yml` explicitly sets `provenance: false` on the
  OCI image push ([`build.yml#L50`][build-yml]).
- **GitHub Releases API native SHA-256 digest:** Starting with `v2.06`,
  the GitHub Releases API `assets[].digest` field exposes a
  GitHub-computed SHA-256 digest for `qemu-host.bin` (`v2.05` has
  `digest: null`):
  ```text
  sha256:bce765d32f8ebfbd85c20d5d5497d2e10a9efa88137957bd42369ad3a32496dc
  ```
- **Verification options for `vdsm-pve`:**
  1. **Direct download (`linux/amd64`, standard Proxmox VE):** Fetch
     `https://github.com/qemus/qemu-host/releases/download/v2.06/qemu-host.bin`
     and verify its SHA-256 against the pinned digest above.
  2. **Multi-arch (`linux/arm64`):** Extract `/qemu-host.bin` from
     `ghcr.io/qemus/qemu-host:2.06` pinned by OCI manifest digest.
  3. **Build from source:** `src/main.go` has zero external Go
     dependencies ([`src/go.mod`][go-mod]), so building from pinned tag
     `v2.06` (`7d07e8d`) with `CGO_ENABLED=0 go build` is lightweight
     and requires no third-party module downloads.

---

[repo]: https://github.com/qemus/qemu-host
[ghcr]: https://github.com/qemus/qemu-host/pkgs/container/qemu-host
[vdsm-repo]: https://github.com/vdsm/virtual-dsm/tree/e4549655c5f44b1ef73d71ce5ebad226d6abd11a
[main-go]: https://github.com/qemus/qemu-host/blob/v2.06/src/main.go
[main-cmds]: https://github.com/qemus/qemu-host/blob/v2.06/src/main.go#L27-L44
[main-const]: https://github.com/qemus/qemu-host/blob/v2.06/src/main.go#L51-L91
[main-globals]: https://github.com/qemus/qemu-host/blob/v2.06/src/main.go#L94-L106
[main-flags]: https://github.com/qemus/qemu-host/blob/v2.06/src/main.go#L109-L122
[main-main]: https://github.com/qemus/qemu-host/blob/v2.06/src/main.go#L131-L163
[main-parse]: https://github.com/qemus/qemu-host/blob/v2.06/src/main.go#L165-L192
[main-open]: https://github.com/qemus/qemu-host/blob/v2.06/src/main.go#L194-L231
[main-validate]: https://github.com/qemus/qemu-host/blob/v2.06/src/main.go#L233-L240
[main-http]: https://github.com/qemus/qemu-host/blob/v2.06/src/main.go#L242-L254
[main-conn]: https://github.com/qemus/qemu-host/blob/v2.06/src/main.go#L256-L311
[main-proc]: https://github.com/qemus/qemu-host/blob/v2.06/src/main.go#L313-L365
[main-encode]: https://github.com/qemus/qemu-host/blob/v2.06/src/main.go#L418-L436
[main-payload]: https://github.com/qemus/qemu-host/blob/v2.06/src/main.go#L465-L541
[main-newreq]: https://github.com/qemus/qemu-host/blob/v2.06/src/main.go#L552-L565
[main-deliver]: https://github.com/qemus/qemu-host/blob/v2.06/src/main.go#L591-L610
[main-read]: https://github.com/qemus/qemu-host/blob/v2.06/src/main.go#L625-L697
[main-write]: https://github.com/qemus/qemu-host/blob/v2.06/src/main.go#L699-L724
[main-parseparam]: https://github.com/qemus/qemu-host/blob/v2.06/src/main.go#L726-L738
[main-parsetimeout]: https://github.com/qemus/qemu-host/blob/v2.06/src/main.go#L740-L752
[main-home]: https://github.com/qemus/qemu-host/blob/v2.06/src/main.go#L762-L808
[main-ids]: https://github.com/qemus/qemu-host/blob/v2.06/src/main.go#L810-L820
[main-runonce]: https://github.com/qemus/qemu-host/blob/v2.06/src/main.go#L822-L871
[go-mod]: https://github.com/qemus/qemu-host/blob/v2.06/src/go.mod
[dockerfile]: https://github.com/qemus/qemu-host/blob/v2.06/Dockerfile
[build-yml]: https://github.com/qemus/qemu-host/blob/9c560fe27b46cef19811af59dd2b29d313617d0e/.github/workflows/build.yml
[rel-206]: https://github.com/qemus/qemu-host/releases/tag/v2.06
[rel-205]: https://github.com/qemus/qemu-host/releases/tag/v2.05
[v205-main]: https://github.com/qemus/qemu-host/blob/v2.05/src/main.go#L82-L92
[commit-unix]: https://github.com/qemus/qemu-host/commit/17e05d934dccea9a5d5f53150ea0fdfe711c5f0a
[commit-build]: https://github.com/qemus/qemu-host/commit/e132256f424304fbdef1245c9833cbc9568cf566
[vdsm-dockerfile]: https://github.com/vdsm/virtual-dsm/blob/e4549655c5f44b1ef73d71ce5ebad226d6abd11a/Dockerfile
[vdsm-serial]: https://github.com/vdsm/virtual-dsm/blob/e4549655c5f44b1ef73d71ce5ebad226d6abd11a/src/serial.sh
[vdsm-power]: https://github.com/vdsm/virtual-dsm/blob/e4549655c5f44b1ef73d71ce5ebad226d6abd11a/src/power.sh
[vdsm-print]: https://github.com/vdsm/virtual-dsm/blob/e4549655c5f44b1ef73d71ce5ebad226d6abd11a/src/print.sh
