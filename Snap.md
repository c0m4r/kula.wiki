# 📦 Kula Snap Guide

**Everything about the Kula snap — installing, unlocking features inside the
sandbox, building, testing, and publishing.**

[![Get it from the Snap Store](https://snapcraft.io/en/dark/install.svg)](https://snapcraft.io/kula)

---

Kula ships as a **strictly-confined** snap. That keeps installation to a single
`snap install` and auto-updates from the Snap Store, but it also means Kula runs
inside a sandbox (AppArmor + seccomp + namespaces) and can only read the
system-wide data it needs once you **connect the right interfaces**.

This guide is split into two halves:

- **[For users](#-for-users)** — install Kula and unlock its collectors inside the sandbox.
- **[For maintainers](#%EF%B8%8F-for-maintainers)** — build, test, and publish the snap.

If you need *full* parity with a normal install (every collector, no sandbox
caveats), use the [`.deb`/`.rpm`/tarball](https://github.com/c0m4r/kula/?tab=readme-ov-file#-installation) instead — see
[Strict confinement: the trade-off](#strict-confinement-the-trade-off).

## Contents

- [For users](#-for-users)
  - [Quick start](#quick-start)
  - [Strict confinement: the trade-off](#strict-confinement-the-trade-off)
  - [Connecting interfaces — unlocking collectors](#connecting-interfaces--unlocking-collectors)
  - [Configuring and operating Kula](#configuring-and-operating-kula)
  - [Known limitations under strict confinement](#known-limitations-under-strict-confinement)
- [For maintainers](#%EF%B8%8F-for-maintainers)
  - [How the snap is wired](#how-the-snap-is-wired)
  - [Build prerequisites](#build-prerequisites)
  - [Building](#building)
  - [Testing before you publish](#testing-before-you-publish)
  - [Publishing to the Snap Store](#publishing-to-the-snap-store)
  - [Logging in & the keyring problem](#logging-in--the-keyring-problem)
  - [Requesting interface auto-connection](#requesting-interface-auto-connection)
- [Troubleshooting](#-troubleshooting)
- [Reference](#-reference)

---

# 👤 For users

## Quick start

```bash
# 1. Install
sudo snap install kula

# 2. Connect the observation interfaces (network/network-bind auto-connect; the
#    rest are manual — see the table further down for what each one unlocks)
sudo snap connect kula:system-observe
sudo snap connect kula:hardware-observe
sudo snap connect kula:mount-observe
sudo snap connect kula:network-observe

# 3. Open the dashboard
xdg-open http://localhost:27960    # or just browse to it
```

The daemon (`kula.daemon`) starts automatically on install and again on every
boot. That's it for a basic setup — CPU, memory, swap, load, network, disk I/O,
processes, thermals and battery start showing up once the interfaces above are
connected.

> **Heads-up:** on a fresh install you'll see little or no data until you connect
> `system-observe` and `hardware-observe`. That's the sandbox doing its job, not
> a bug.

## Strict confinement: the trade-off

Kula is a whole-system monitor, so it wants to read system-wide `/proc`,
`/sys`, the network stack, and assorted local sockets. Under **strict
confinement** none of that is available by default — each capability is granted
by an interface you connect.

| | Snap (strict) | `.deb` / `.rpm` / tarball |
|---|---|---|
| Install / update | `snap install`, auto-updates | manual / apt / dnf |
| Sandbox | Yes (AppArmor + seccomp) | No (your own systemd hardening) |
| Core metrics | ✅ after connecting interfaces | ✅ |
| MySQL/Postgres | ✅ over **TCP** only | ✅ TCP **and** unix socket |
| Docker | ⚠️ only if Docker is *also* a snap | ✅ |
| podman | ❌ | ✅ |
| NVIDIA via `nvidia-smi` | ❌ (sysfs GPU still works) | ✅ |
| Disk usage on extra mounts | ⚠️ needs extra interfaces | ✅ |

If any ❌/⚠️ row matters to you, install the `.deb`/`.rpm`/tarball instead. For
the common case (a server's CPU/mem/net/disk/thermal/processes plus a TCP
database or an HTTP app probe), the strict snap is fine.

> Kula's built-in **Landlock** self-sandbox is a no-op inside the snap: snapd's
> seccomp filter already bounds the process, so Kula just logs
> `Warning: Landlock sandbox not enforced` and carries on. This is expected and
> harmless — the snap sandbox is the sandbox here.

## Connecting interfaces — unlocking collectors

Only `network` and `network-bind` connect automatically. Everything else you
connect once with `sudo snap connect kula:<interface>`. Each interface maps to a
group of collectors:

| Interface | Connect command | Unlocks |
|---|---|---|
| `network` | *auto* | Web/REST/WebSocket clients, outbound probes (MySQL/Postgres over TCP, nginx/apache status URLs, Ollama) |
| `network-bind` | *auto* | The dashboard/API listener on port **27960** |
| `system-observe` | `sudo snap connect kula:system-observe` | CPU, memory, swap, load, disk **I/O**, processes, uptime, entropy, system-wide `/proc` |
| `hardware-observe` | `sudo snap connect kula:hardware-observe` | Thermals, battery/power supply, GPU via `/sys` (load/VRAM/power) |
| `mount-observe` | `sudo snap connect kula:mount-observe` | Mount table + filesystem **usage** (the `auto`/`host` mounts detection) |
| `network-observe` | `sudo snap connect kula:network-observe` | TCP socket stats (established, retrans, resets, errors), socket counts |
| `docker` | `sudo snap connect kula:docker` | Docker container metrics — **only if Docker is installed as a snap** (see limitations) |

Verify what's actually wired up at any time:

```bash
snap connections kula
```

A connected interface shows a slot in the third column; an unconnected one shows
a `-`. Example after the quick-start connects:

```
Interface         Plug                  Slot             Notes
network           kula:network          :network         -
network-bind      kula:network-bind     :network-bind    -
system-observe    kula:system-observe   :system-observe  manual
hardware-observe  kula:hardware-observe :hardware-observe manual
...
docker            kula:docker           -                -      # not connected
```

To disconnect one again: `sudo snap disconnect kula:system-observe`.

## Configuring and operating Kula

**Where things live** (managed by the snap, not `/etc` or `/var/lib`):

| Path | What |
|---|---|
| `/var/snap/kula/current/config.yaml` | Active config — seeded from the bundled example on first run |
| `/var/snap/kula/common/data` | Metric storage (the tiered ring buffers) |
| `$SNAP/etc/kula/config.example.yaml` | Read-only reference copy inside the snap |

> Storage is forced to `/var/snap/kula/common/data` via the `KULA_DIRECTORY`
> environment variable, because a strict snap cannot write the usual
> `/var/lib/kula`. Editing `storage.directory` in `config.yaml` has no effect in
> the snap — everything else in the config is honored normally.

**Edit the config and apply it:**

```bash
sudo nano /var/snap/kula/current/config.yaml
sudo snap restart kula.daemon
```

**Service management** (snapd wraps it as a systemd service):

```bash
snap services kula                 # status of kula.daemon
sudo snap start   kula.daemon
sudo snap stop    kula.daemon
sudo snap restart kula.daemon
snap logs -f kula.daemon           # follow logs
```

**CLI subcommands** (the `kula` app). These read the same config/data as the
daemon, so the storage-touching ones generally need `sudo`:

```bash
kula --version                     # no privileges needed
sudo snap run kula tui             # terminal dashboard
sudo snap run kula inspect         # storage tier info
sudo snap run kula hash-password   # generate an Argon2 hash for web.auth
```

**Change the listen address / port** without editing the file — the snap honors
Kula's environment overrides. Set them on the daemon via snapd:

```bash
sudo snap set kula ...    # NOT supported — Kula has no snap config hooks
```

Instead, edit `web.listen` / `web.port` in `config.yaml` and restart. (The
`KULA_LISTEN` / `KULA_PORT` env overrides exist but aren't exposed through
`snap set`; the config file is the supported path inside the snap.)

**Enable authentication:**

```bash
sudo snap run kula hash-password         # copy the printed hash
sudo nano /var/snap/kula/current/config.yaml   # paste under web.auth
sudo snap restart kula.daemon
```

## Known limitations under strict confinement

These are inherent to the sandbox, not bugs. Use the `.deb`/`.rpm`/tarball if
you need them:

- **Docker** — the `docker` interface plugs into a slot provided by the **Docker
  snap**. If Docker came from your distro's packages (`apt`/`dnf`), there is no
  slot to connect to and the Docker collector won't work in the snap. The Docker
  *snap* exposes the slot, so `sudo snap connect kula:docker` only works there.
- **podman** — no snap interface exposes the podman socket; the podman collector
  is unavailable under strict confinement.
- **MySQL / MariaDB / PostgreSQL** — connecting over a **unix socket**
  (`/run/mysqld/...`, `/run/postgresql/...`) is blocked. Configure these
  collectors with a **TCP** `host`/`port` (e.g. `127.0.0.1:3306`) — that works
  via the `network` interface.
- **NVIDIA GPU** — the `nvidia-smi` exporter is an external command and cannot be
  executed from inside the sandbox. The sysfs GPU collector (`/sys/class/drm`,
  load/VRAM/power) still works via `hardware-observe`.
- **Filesystem usage on extra mounts** — usage on the root filesystem and normal
  system mounts works with `mount-observe`. Usage on user home mounts or external
  media may be blocked; connect `home` / `removable-media` if you need them
  (`sudo snap connect kula:removable-media`) — note these are **not** declared by
  default and would require adding the plug.
- **cgroup details** — raw cgroup reads under `/sys/fs/cgroup` may be partial
  depending on the host.

---

# 🛠️ For maintainers

## How the snap is wired

| File | Purpose |
|---|---|
| [snap/snapcraft.yaml](https://github.com/c0m4r/kula/blob/main/snap/snapcraft.yaml) | The snap recipe — strict/`core24`, `go` plugin build-from-source, the `kula` (CLI) + `daemon` apps, plugs, and `platforms` for amd64/arm64/riscv64 |
| [snap/local/launch](https://github.com/c0m4r/kula/blob/main/snap/local/launch) | Runtime wrapper shared by both apps: seeds `config.yaml` on first run and points `KULA_DIRECTORY` at `$SNAP_COMMON/data` |
| [addons/build_snap.sh](https://github.com/c0m4r/kula/blob/main/addons/build_snap.sh) | Build helper: host arch, `cross`/`all`, or `--remote` |
| [addons/release.sh](https://github.com/c0m4r/kula/blob/main/addons/release.sh) | Runs `build_snap.sh cross` alongside the deb/rpm/tarball artifacts (skipped if snapcraft is absent) |

Key design points:

- **Built from source** with the `go` plugin (`override-build` mirrors
  `addons/build.sh`: `-trimpath -ldflags="-s -w" -buildvcs=false`,
  `CGO_ENABLED=0`). Version comes from the `VERSION` file via `adopt-info`.
- **The daemon runs as root** under strict confinement. That's normal for snaps
  and actually helps a monitor read every process's `/proc` entry — the sandbox,
  not the uid, is what bounds it.
- **Cross-building needs no emulation.** Kula is a pure-Go static binary with
  **zero `stage-packages`**, so every `platforms` target lists all three arches
  in `build-on`; snapcraft builds in a host-arch instance and the go plugin
  cross-compiles to `build-for` (it honors `CRAFT_ARCH_BUILD_FOR`). A single
  amd64 box produces all three snaps.

## Build prerequisites

You need **snapcraft** and a **build backend** (LXD recommended; Multipass also
works). Building snaps with `core24` works from any Linux distro thanks to the
backend's Ubuntu build instance.

**On Ubuntu (easiest):**

```bash
sudo snap install snapcraft --classic
sudo snap install lxd
sudo lxd init --auto
sudo usermod -aG lxd "$USER"   # log out/in so the group takes effect
```

**On Arch / Manjaro:** snapd itself must be installed first (it isn't shipped by
default):

Arch have snapd in AUR only:

```bash
git clone https://aur.archlinux.org/snapd.git
cd snapd
makepkg -si
```

Manjaro has snapd in the repositories so you can install via pacman:

```bash
pacman -S snapd
```

Once snap is installed continue the setup:

```bash
sudo systemctl enable --now snapd.socket
sudo ln -s /var/lib/snapd/snap /snap     # so /snap/bin works
reboot # required
sudo snap install snapcraft --classic
sudo snap install lxd && sudo lxd init --auto
sudo usermod -aG lxd "$USER"   # re-login afterwards
```

Force the LXD backend (handy when Multipass isn't installed):

```bash
export SNAPCRAFT_BUILD_ENVIRONMENT=lxd
```

> **Why not `--destructive-mode`?** It builds directly on the host with no
> backend, but requires the host to *be* the snap's base OS (Ubuntu 24.04 for
> `core24`). On Manjaro/Arch it won't match, so use the LXD backend.

## Building

All commands drop renamed artifacts into `dist/` as
`kula-<version>-<arch>.snap`:

```bash
./addons/build_snap.sh            # current host architecture
./addons/build_snap.sh cross      # cross-build amd64 + arm64 + riscv64 locally
./addons/build_snap.sh --remote   # native per-arch builds on Launchpad
./addons/build_snap.sh --help
```

`cross` vs `--remote`:

- **`cross`** cross-compiles all arches on one machine (fast — ~1 min for all
  three once the base image and `go` snap are cached). This is what
  `addons/release.sh` uses.
- **`--remote`** builds each architecture *natively* on Launchpad (slower; needs
  a Launchpad account and `--launchpad-accept-public-upload`, which makes the
  uploaded source public). For a pure-Go static binary the two are functionally
  equivalent, so `cross` is the practical default and `--remote` is there if you
  want native verification.

Inspect a built snap without installing it:

```bash
unsquashfs -ll dist/kula-*-amd64.snap | grep -E 'bin/kula|bin/launch|snap.yaml'
# or dump the generated metadata:
unsquashfs -d /tmp/kula-sq dist/kula-*-amd64.snap meta/snap.yaml && cat /tmp/kula-sq/meta/snap.yaml
```

## Testing before you publish

snapd must be running on the test machine. The strict-confinement *behavior* is
only enforced faithfully where AppArmor is fully wired up (Ubuntu). On
Arch/Manjaro `snap version` shows no `apparmor`/confinement line, meaning the
snap may run effectively unconfined — it'll install and run, but won't prove the
interface-gating. **Do the definitive confinement test in an Ubuntu 24.04 VM.**

**1. Install your unsigned local build:**

```bash
# First a no-confinement smoke test — does the app even run?
sudo snap install dist/kula-*-amd64.snap --dangerous --devmode

# Then the real thing — strict confinement, exactly as users get it:
sudo snap remove --purge kula
sudo snap install dist/kula-*-amd64.snap --dangerous
```

**2. Connect interfaces and verify:**

```bash
sudo snap connect kula:system-observe
sudo snap connect kula:hardware-observe
sudo snap connect kula:mount-observe
sudo snap connect kula:network-observe

snap connections kula
snap services kula
snap logs -f kula.daemon
curl -fsS http://localhost:27960/health     # -> "kula is healthy"
snap run kula --version

sudo ls -l /var/snap/kula/current/config.yaml   # seeded on first run
sudo ls -l /var/snap/kula/common/data           # storage
```

**3. Fast iteration** without repacking — install straight from the primed tree,
edit, repeat:

```bash
snapcraft prime
sudo snap try prime/
sudo snap remove --purge kula     # when done
```

**4. Hunt confinement denials** — the point of strict testing:

```bash
sudo snap install snappy-debug
sudo snappy-debug                 # leave running, exercise Kula in another shell
# it translates AppArmor/seccomp denials into the interface you'd need
# raw alternative:
sudo dmesg | grep -i DENIED
```

**5. Pre-publish review** — run the same automated checks the Snap Store does
*before* uploading:

```bash
sudo snap install review-tools
review-tools.snap-review dist/kula-*-amd64.snap
```

## Publishing to the Snap Store

```bash
# One-time: claim the name (needs to be authenticated — see the next section)
snapcraft register kula

# Upload each architecture and release it to a channel
snapcraft upload --release=stable dist/kula-0.20.1-amd64.snap
snapcraft upload --release=stable dist/kula-0.20.1-arm64.snap
snapcraft upload --release=stable dist/kula-0.20.1-riscv64.snap
```

Channels are `<track>/<risk>` — use `edge`/`beta`/`candidate` for testing and
promote to `stable` once verified:

```bash
snapcraft upload --release=edge dist/kula-0.20.1-amd64.snap
# later, promote a known-good revision:
snapcraft release kula <revision> stable
snapcraft status kula            # see what's in each channel/arch
```

## Logging in & the keyring problem

`snapcraft login` stores its credentials in the system **keyring** (via the
`keyring` library / Secret Service). On a **headless** server or VM there's no
keyring backend, so you'll hit:

```
No keyring found to store or retrieve credentials from.
Recommended resolution: Ensure the keyring is working or
SNAPCRAFT_STORE_CREDENTIALS is correctly exported into the environment
```

There are two fixes.

### Recommended: exported credentials (no keyring needed)

`export-login` authenticates (prompts for email, password, and 2FA) and writes
the credentials to a **file** instead of the keyring — the standard headless/CI
path:

```bash
# Prompts for your Ubuntu One login; writes a credentials blob to the file:
snapcraft export-login kula-creds.txt

# Feed it via the environment — the keyring is never touched:
export SNAPCRAFT_STORE_CREDENTIALS="$(cat kula-creds.txt)"

snapcraft register kula
snapcraft upload --release=stable dist/kula-0.20.1-amd64.snap
```

Scope and time-limit the credential (it's a secret that grants upload rights).
Run `snapcraft export-login --help` for the exact `--acls` values:

```bash
snapcraft export-login --snaps kula --expires 2026-12-31 kula-creds.txt
```

> ⚠️ `kula-creds.txt` is a **live secret**. Keep it out of the repo and your
> shell history. This exact string is what goes into a
> `SNAPCRAFT_STORE_CREDENTIALS` GitHub Actions secret if you ever automate
> publishing.

### Alternative: give the machine a keyring

If you want interactive `snapcraft login` (or `export-login` itself complains
about the keyring on your snapcraft version):

```bash
sudo apt update && sudo apt install -y gnome-keyring
dbus-run-session -- bash                 # sub-shell with a D-Bus session
  gnome-keyring-daemon --unlock <<< ''   # unlock with an empty password
  snapcraft login                        # now succeeds; stored in the keyring
  snapcraft upload --release=stable dist/kula-0.20.1-amd64.snap
```

## Requesting interface auto-connection

For a self-published strict snap, the observation interfaces
(`system-observe`, `hardware-observe`, `mount-observe`, `network-observe`,
`docker`) **do not auto-connect** — users must run `snap connect` (as documented
in the [user section](#connecting-interfaces--unlocking-collectors)).

To make them connect automatically on install, file an auto-connection request
on the [Snapcraft forum](https://forum.snapcraft.io/) under
*store-requests*, listing the interfaces and the justification (Kula is a system
monitor that needs read-only system observation). A reviewer grants a
snap-declaration; until then, the manual `snap connect` flow is the supported
path. This is normal for monitoring snaps.

---

# 🔧 Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `No keyring found` on `snapcraft login` | Headless machine, no Secret Service | Use `export-login` + `SNAPCRAFT_STORE_CREDENTIALS`, or install `gnome-keyring` — see [above](#logging-in--the-keyring-problem) |
| Dashboard shows little/no data | Observe interfaces not connected | `sudo snap connect kula:system-observe` (and `hardware-observe`, `mount-observe`, `network-observe`); check `snap connections kula` |
| Dashboard unreachable on `:27960` | Daemon down, or `web.listen`/firewall | `snap services kula`; `snap logs kula.daemon`; check `config.yaml`; confirm `network-bind` is connected |
| `Warning: Landlock sandbox not enforced` in logs | snapd seccomp blocks Landlock syscalls | **Expected** — harmless; the snap sandbox is in effect |
| Docker collector empty | Docker installed from distro packages, not as a snap | Strict confinement can only reach the **Docker snap's** socket; use the `.deb`/`.rpm` for distro Docker |
| MySQL/Postgres collector fails | Configured for a unix socket | Switch the collector to a **TCP** `host`/`port` |
| `snapcraft` can't find a backend | LXD/Multipass not installed or not initialized | `sudo snap install lxd && sudo lxd init --auto`; ensure you're in the `lxd` group; `export SNAPCRAFT_BUILD_ENVIRONMENT=lxd` |
| `snapcraft` build fails on Arch/Manjaro destructively | Host base ≠ `core24` | Don't use `--destructive-mode`; use the LXD backend |
| Confinement seems to allow everything on Arch/Manjaro | Partial AppArmor support | Expected; test real confinement in an Ubuntu 24.04 VM |
| `snap install` rejects the local file | Unsigned local build | Add `--dangerous` (and `--devmode` for an unconfined smoke test) |
| A network related operation failed in a context of no network access. | docker iptables rules blocking access | `sudo iptables -P FORWARD ACCEPT` |

---

# 📑 Reference

**Snap layout**

```
kula (snap)
├── apps
│   ├── kula           → bin/launch            (CLI: tui, inspect, hash-password, --version)
│   └── daemon         → bin/launch serve      (daemon: simple, install-mode: enable)
├── plugs              network, network-bind, system-observe, hardware-observe,
│                      mount-observe, network-observe, docker
├── $SNAP/bin/kula                     the binary
├── $SNAP/bin/launch                   the wrapper
└── $SNAP/etc/kula/config.example.yaml reference config
```

**Runtime paths**

| Variable | Path | Use |
|---|---|---|
| `$SNAP` | `/snap/kula/current` | read-only squashfs |
| `$SNAP_DATA` | `/var/snap/kula/current` | per-revision writable — holds `config.yaml` |
| `$SNAP_COMMON` | `/var/snap/kula/common` | revision-independent writable — holds `data/` |

**Useful commands**

```bash
snap info kula                 # store/channel info
snap connections kula          # interface status
snap services kula             # daemon status
snap logs -f kula.daemon       # logs
snap revert kula               # roll back to the previous revision
snap refresh kula              # update now
sudo snap remove --purge kula  # remove + delete data
```

**See also:** [README.md](https://github.com/c0m4r/kula/blob/main/README.md) · [snap/snapcraft.yaml](https://github.com/c0m4r/kula/blob/main/snap/snapcraft.yaml) ·
[Snapcraft docs](https://documentation.ubuntu.com/snapcraft/stable/) ·
[Snap interfaces](https://snapcraft.io/docs/supported-interfaces)
