# Security

This page describes Kula 0.22.

For a mostly read-only monitoring dashboard, some of Kula's security measures may feel
like overkill in a small or already isolated setup. That is fine: not every deployment
needs every layer. The options are available so you can choose what makes sense for your
network and threat model.

Kula combines web security defaults, optional authentication, request limits, an in-process
Landlock sandbox, and a hardened systemd service in the Debian and RPM packages.

## Recommended deployment

Kula exposes fairly detailed information about the host, so keeping it behind a firewall
or VPN is a good default. For an Internet-facing instance, a trusted [reverse proxy with
HTTPS](https://github.com/c0m4r/kula/wiki/Running-behind-reverse-proxy-(nginx)), Kula
authentication, and proxy or firewall rate limits make a sensible baseline.

The default `web.listen: ""` listens on all IPv4 and IPv6 interfaces. Bind only to
loopback when a reverse proxy runs on the same host:

```yaml
web:
  listen: "127.0.0.1"
  port: 27960
  trust_proxy: true
```

Alternatively, remove the TCP listener entirely and use a Unix socket:

```yaml
web:
  unix_socket: /run/kula/kula.sock
  unix_socket_mode: "0660"
  trust_proxy: true
```

A socket peer has no address, so without `trust_proxy` every client shares one login rate
limit and a few wrong passwords from anyone lock everyone out; Kula warns about this at
startup. If `unix_socket_mode` cannot be applied, Kula removes the socket and refuses to
start rather than serve it with other permissions.

The packaged systemd unit creates `/run/kula` at startup, owned by `kula:kula` with mode
`0750`. Grant the reverse-proxy user access to the `kula` group if it needs to connect to
this socket. Note that the same group can read `/etc/kula/config.yaml`, including the
secrets in it (see [Authentication and sessions](#authentication-and-sessions)).

Without authentication, Kula answers only local `Host` names. If you reach it by a regular
DNS name, list that name in `web.security.allowed_hosts` (see
[Host names without authentication](#host-names-without-authentication)).

## Security configuration

All settings below belong in `/etc/kula/config.yaml` for a packaged installation.
Restart Kula after making changes:

```bash
sudo systemctl restart kula
sudo journalctl -u kula -n 50 --no-pager
```

Kula refuses to start on a setting it does not know, on a malformed `allowed_origins` or
`allowed_hosts` entry, and on a zero `session_timeout` or WebSocket limit. The journal
names the setting.

### Reduce the exposed surface

```yaml
web:
  enabled: true
  ui: true
  max_websocket_conns: 100
  max_websocket_conns_per_ip: 5
  trust_proxy: false

  prometheus_metrics:
    enabled: false
    token: ""
```

- `web.enabled: false` disables the web server and opens no listener.
- `web.ui: false` disables the dashboard, WebSocket, and JSON API; only enabled
  Prometheus metrics and the `/health` and `/status` endpoints remain.
- `max_websocket_conns` and `max_websocket_conns_per_ip` bound live WebSocket
  connections globally and per client IP.
- `trust_proxy` makes Kula trust two headers from a reverse proxy: `X-Forwarded-Proto`
  (the `Secure` cookie flag and HSTS) and the rightmost `X-Forwarded-For` address, which
  becomes the client IP for the login, WebSocket and AI-chat limits and for logging.
  Enable it only when clients cannot bypass the proxy, and have the proxy set
  `X-Forwarded-For` itself. Otherwise a client can choose its own IP and evade the login
  limit.
- Prometheus authentication is separate from dashboard authentication. If
  `prometheus_metrics.enabled` is true and `token` is empty, `/metrics` needs no
  credentials, and answers only local `Host` names and those in
  `web.security.allowed_hosts`, whether or not dashboard authentication is on. With a
  bearer token it answers any `Host`. Set a strong token unless network policy already
  protects the endpoint.

You can also reduce information disclosure in the dashboard and API:

```yaml
global:
  show_system_info: false
  show_system_details: false
  show_version: false
```

`show_system_details` is off by default: the system info page and API then report only
OS, kernel, architecture, CPU, memory and uptime. Turning it on adds the storage, network,
connected-device and sensor inventory.

Disable application collectors you do not use. Each enabled HTTP/database collector adds
the corresponding Landlock connection permission, while container monitoring opens a
Docker or Podman socket when one is available. Database collectors should always use
dedicated, least-privilege monitoring accounts. Whatever answers on the configured host
and port receives that account's password unless the server certificate is verified:
prefer the Unix socket for a database on the same host, and `sslmode: verify-full` across
a network.

### Browser and request protections

The strict defaults are:

```yaml
web:
  security:
    headers: true
    frame_protection: true
    origin_validation: true
    # allowed_origins:
    #   - https://dashboard.example.com
    # allowed_hosts:
    #   - kula.example.com
```

| Option | Effect |
| --- | --- |
| `headers` | Emits CSP, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`, and HSTS on HTTPS requests. Disabling it also disables the CSP and frame response headers. |
| `frame_protection` | Sends `X-Frame-Options: DENY` and CSP `frame-ancestors 'none'`. Set it to `false` only when Kula must be embedded in an iframe. |
| `origin_validation` | Requires a same-host or explicitly allowed `Origin`/`Referer` on state-changing requests and validates browser WebSocket origins. Keep it enabled unless an equivalent control is enforced elsewhere. |
| `allowed_origins` | Allows exact cross-origin browser origins and emits credentialed CORS headers for them. Each entry is `scheme://host[:port]`: an `http`/`https` page, or an app or extension origin such as `tauri://localhost`. Wildcards and paths stop startup. |
| `allowed_hosts` | Extra `Host` names Kula answers while authentication is disabled, and on `/metrics` without a token. See below. |

When `allowed_origins` is non-empty, session cookies use `SameSite=None; Secure`.
Cross-origin authentication therefore requires HTTPS, either directly or through a trusted
proxy with `trust_proxy: true`. Allow only origins you control. Keep `origin_validation`
on alongside `allowed_origins`: with it off, the WebSocket accepts any origin, so any site
a signed-in user visits can read the live stream. Disabling origin validation is
particularly unsafe when authentication is also disabled. Kula logs a `Security Warning`
at startup for each of these combinations.

### Host names without authentication

With authentication disabled, a web page can point its own domain at your server's
address (DNS rebinding), and the visitor's browser then lets that page read the dashboard
and API. With authentication disabled and a TCP listener, Kula therefore answers only
`Host` names that no public DNS server can answer for:

- IP addresses, `localhost`, and single-label names such as `myserver`;
- names ending in `.local`, `.lan`, `.home`, `.corp`, `.localdomain`, `.internal`, `.test`
  or `.home.arpa`;
- the machine's hostname and `global.hostname`;
- the hosts of `http`/`https` entries in `allowed_origins`, and the names in
  `allowed_hosts`.

Any other name gets `403 host not allowed`, logged once per name. `/health` and `/status`
stay open. Add the name you reach Kula by when it is a regular DNS name: internal DNS,
Tailscale MagicDNS, or a reverse proxy that forwards the browser's `Host` (Caddy and
Traefik by default, nginx with `proxy_set_header Host $host`).

```yaml
web:
  security:
    allowed_hosts:
      - kula.example.com
```

`"*"` answers any `Host` and turns the protection off. With authentication enabled, a
rebinding page has no session to send, so the check applies only to `/metrics` without a
token. It never applies on a Unix socket.

Local and single-label names are answered by the local resolver, so on a network whose DNS
you do not trust they are no protection. Enable authentication there.

### Authentication and sessions

Authentication is optional and disabled by default:

```yaml
web:
  auth:
    enabled: true
    username: admin
    password_hash: "..."
    password_salt: "..."
    session_timeout: 24h
    session_max_lifetime: 168h
    argon2:
      time: 3
      memory: 32768 # KiB
      threads: 4
    # users:
    #   - username: operator
    #     password_hash: "..."
    #     password_salt: "..."
```

Generate a password hash after choosing the Argon2 parameters, because changing those
parameters later requires regenerating the hashes:

```bash
sudo -u kula /usr/bin/kula --config /etc/kula/config.yaml hash-password
```

Kula uses Argon2id and lets you tune `time`, `memory`, and `threads` for the host. Test
stronger values on the target hardware so logins remain responsive. All configured users
share the same Argon2 cost settings, but each user has an independent salt and hash.

Sessions have sliding expiration controlled by `session_timeout`, and an absolute cap of
`session_max_lifetime` measured from login (7 days by default; `0` disables it). Without
the cap, an open dashboard tab would renew a session forever. Session tokens are random,
stored only as SHA-256 hashes in `sessions.json` (mode `0600`, in the storage directory),
and accepted through an `HttpOnly`, `SameSite=Strict` cookie or an
`Authorization: Bearer` header. Cookie-authenticated state changes also require a
constant-time-checked CSRF synchronizer token.

Each session is tied to the account and password it was issued for. Removing an account
or changing its password signs its sessions out at the next start. While authentication
is disabled, `/api/login` answers `404`, no session can be created, and stored sessions
are cleared. An open dashboard re-checks its session every 30 seconds, so a live
connection cannot outlive a logout or the absolute lifetime.

The config may contain database passwords, the Prometheus token, and password verifiers.
The packages install `/etc/kula` as `root:kula 0750` and `config.yaml` as `root:kula 0640`,
and set those modes again on upgrade: only root and the `kula` group can read the file,
and the service cannot rewrite its own config. Do not change it to mode `600`, or the
service can no longer read it. Check the result with:

```bash
ls -ld /etc/kula /etc/kula/config.yaml
```

For a manual installation, apply the same ownership:

```bash
sudo chown root:kula /etc/kula /etc/kula/config.yaml
sudo chmod 0750 /etc/kula
sudo chmod 0640 /etc/kula/config.yaml
```

## Built-in security features

### Landlock

Kula confines itself with [Landlock](https://landlock.io/) right after loading its
configuration, before it opens storage, starts a collector or listens. Typical startup
output, here with nginx and a remote PostgreSQL enabled, looks like this:

```text
Landlock sandbox enforced (ABI v10 confines files, TCP, signals, abstract Unix sockets, Unix sockets, UDP; paths: /proc[ro] /sys[ro] /etc/kula/config.yaml[ro] /var/lib/kula[rw], net: bind TCP/27960, apps: [nginx:connect-tcp/80 postgres:connect-tcp/5432 dns:udp+tcp/53(db.example.com)])
```

The line names the kernel's Landlock ABI, what it confines, and every grant. The sandbox
allows:

- reading `/proc`, `/sys`, the config file, the resolver files (`/etc/hosts`,
  `/etc/resolv.conf`, `/etc/nsswitch.conf`) and the login records used for the logged-in
  user count;
- reading and writing the storage directory;
- creating and removing the socket in the directory of `web.unix_socket`, or binding the
  configured web port;
- for each enabled collector and the Ollama proxy: its TCP port or its Unix socket, and
  the certificate files its TLS settings name;
- DNS (UDP and TCP port 53) only when an enabled target is a host name that `/etc/hosts`
  does not answer.

Everything else is denied: other files, executing programs, other TCP ports and Unix
sockets, other UDP, and signals to processes outside the sandbox.

How much of this the kernel enforces depends on its Landlock ABI. Kula uses best-effort
enforcement and applies the part the kernel supports; the startup line lists the rest
after `not confined:`.

| Landlock ABI | Adds |
| --- | --- |
| 1 (Linux 5.13) | Files: reading, writing, executing, creating and removing |
| 4 (Linux 6.7) | TCP bind and connect |
| 6 (Linux 6.12) | Signals and abstract Unix sockets reaching processes outside the sandbox |
| 9 | Connecting to pathname Unix sockets |
| 10 | UDP bind, connect and send |

The sandbox is a hardening layer, not a requirement, so Kula always starts:

- Without Landlock (a kernel before 5.13, or Landlock not enabled at boot) it logs
  `Landlock not supported or disabled by kernel` and runs unconfined.
- A setting the sandbox cannot grant, such as a `web.unix_socket` directory that does not
  exist, is logged as `Warning: sandbox: <setting>: ... (left out of the sandbox)`. The
  rest is enforced, and what that setting names stays unreachable.
- When the kernel refuses the ruleset, typically under a container syscall filter that
  denies the `landlock_*` calls, Kula logs `Warning: Landlock sandbox not enforced, Kula
  runs unconfined`.

Kula's Landlock sandbox does not apply inside the snap, which is confined by snapd
instead. `kula tui` runs under a ruleset of its own: the same system reads and collector
connections, the storage directory read-only, and no writes or listeners.

The grants are decided at startup. A file or socket that does not exist yet, or a socket
in a shared directory such as `/run` that its server recreates, becomes reachable only
after Kula restarts.

> [!IMPORTANT]
> Landlock rules name ports, not destination addresses. For example, allowing a collector
> to connect to TCP port 5432 permits that port on remote hosts as well as localhost, and
> the DNS grant reaches port 53 of any host. Landlock also does not cover Multipath TCP,
> so on a kernel with MPTCP enabled a compromised process could still open connections to
> other ports. On kernels below ABI 10, UDP is not filtered at all. Use firewall egress
> rules when destination-level restrictions are required.

### Security headers and Subresource Integrity

With `web.security.headers` enabled, Kula generates a fresh CSP nonce for each request and
allows scripts and styles only from itself: no inline styles, and `base-uri` and
`form-action` are pinned to Kula's own origin. Frame protection, MIME sniffing prevention,
a restrictive permissions policy, referrer policy, and HSTS on HTTPS are enabled as
described above. Dashboard pages and API responses are sent with `Cache-Control: no-store`.

Kula also calculates [Subresource Integrity
(SRI)](https://developer.mozilla.org/en-US/docs/Web/Security/Defenses/Subresource_Integrity)
hashes at startup for every script and module the dashboard loads, over the bytes it
actually serves. A script whose contents no longer match its hash will not execute.
Browsers revalidate Kula's static files on every load, so SRI errors after an upgrade
usually mean something between Kula and the browser caches or rewrites JavaScript. A hard
refresh (`Ctrl+F5` or `Ctrl+Shift+R`) rules out the browser's own cache.

### Authentication, CSRF, and rate limiting

- Login attempts are limited over a 5-minute window by two counters: 5 per username and
  client IP, and 15 per client IP overall. An IPv6 client is counted by its /64 network.
- Each login attempt costs one Argon2id hash, so Kula also caps how many run at once
  (at most 4, fewer with a high `argon2.memory`). A login that finds them all busy for
  2 seconds gets `503` with `Retry-After`, and does not count against the limits.
- Ollama chat is limited to 10 requests per client IP per minute, with at most 4 chats
  streaming at once server-wide; Ollama metadata endpoints are limited to 60 per minute.
- WebSocket connections have the configurable global and per-IP limits shown above, plus a
  4096-byte incoming-message limit and ping/pong deadlines.
- History requests are capped at 31 days and 5000 points, and at most two are answered at
  once; further ones wait briefly and then get `503` with `Retry-After`.
- State-changing requests use Origin/Referer validation. Authenticated cookie requests also
  require a synchronizer token in `X-CSRF-Token`.
- The HTTP server applies read, write and idle timeouts of 30, 60 and 120 seconds.

These limits protect individual Kula endpoints, but they are not a replacement for global
connection and request limits at the reverse proxy or firewall.

## systemd sandboxing in Debian and RPM packages

The `.deb` and `.rpm` builders both install the same unit from
`addons/init/systemd/kula.service`:

- Debian: `/lib/systemd/system/kula.service`
- RPM: `/usr/lib/systemd/system/kula.service`

This is a second sandboxing layer independent of Landlock. The service runs as the dedicated,
unprivileged `kula:kula` user with no Linux capabilities and applies the following controls:

| Area | systemd controls |
| --- | --- |
| Privilege | `NoNewPrivileges=true`, empty `CapabilityBoundingSet` and `AmbientCapabilities`, `RestrictSUIDSGID=true` |
| Filesystem | `ProtectSystem=strict`, `ReadOnlyPaths=/etc/kula`, `ReadWritePaths=/var/lib/kula`, `PrivateTmp=true`, `PrivateDevices=true`, `UMask=0077` |
| Kernel and namespaces | `ProtectKernelTunables=true`, `ProtectKernelModules=true`, `ProtectKernelLogs=true`, `ProtectControlGroups=true`, `ProtectHostname=true`, `RestrictNamespaces=true` |
| Process behavior | `RestrictRealtime=true`, `LockPersonality=true`, `RemoveIPC=true`, `SystemCallArchitectures=native` |
| Networking | `RestrictAddressFamilies=AF_UNIX AF_INET AF_INET6 AF_NETLINK` |
| Resources | `LimitNOFILE=65536`, `MemoryMax=1G`, `Environment=GOMEMLIMIT=512MiB` |

`RuntimeDirectory=kula` creates `/run/kula` with mode `0750` for the optional web Unix
socket. `/proc` hiding (`ProtectProc` and `ProcSubset`) and a syscall allow-list are
intentionally omitted because Kula must inspect system-wide process, cgroup, device, and
socket data. `ProtectClock` is omitted as well: its filter also denies the read-only
`adjtimex()` call Kula uses to detect clock synchronization. Clock writes remain impossible
because the unit drops `CAP_SYS_TIME` with every other capability.

`MemoryMax=1G` is a backstop, not a budget: should Kula's memory ever run away, the kernel
kills Kula and systemd restarts it, instead of another process on the host suffering.
`GOMEMLIMIT=512MiB` makes Go's garbage collector work harder well before that limit. On a
host with dozens of containers, disks or interfaces, raise both with a drop-in
(`sudo systemctl edit kula.service`):

```ini
[Service]
MemoryMax=2G
Environment=GOMEMLIMIT=1GiB
```

The packaged policy is tuned for Kula's default directories and normal collectors. Like any
sandbox, it can get in the way of a customized setup—for example, a different storage path,
a Unix socket outside `/run/kula`, or an integration that needs access to another protected
path. If a feature works when Kula is started manually but not as a service, check
`journalctl -u kula` for a permission error and review the unit's restrictions.

Inspect the installed policy with:

```bash
systemctl cat kula.service
systemd-analyze security kula.service
```

The OpenRC and runit scripts in `addons/init/` run Kula as the `kula` user but add none of
these controls. There, Landlock is the only confinement beyond the user's own permissions.

### Custom paths with the packaged service

Do not edit the vendor unit directly; package upgrades may replace it. Use a drop-in when a
custom storage directory or Unix-socket parent must be writable:

> [!IMPORTANT]
> Changing `storage.directory` in `config.yaml` is not enough when using the packaged
> systemd service. `ProtectSystem=strict` leaves `/var/lib/kula` as Kula's configured
> writable storage path. A different directory must also be added with `ReadWritePaths`
> in a systemd drop-in, or Kula will receive a permission error.

```bash
sudo install -d -o kula -g kula -m 0750 /srv/kula
sudo systemctl edit kula.service
```

Add:

```ini
[Service]
ReadWritePaths=/srv/kula
```

Then set `storage.directory: /srv/kula` in `config.yaml` and restart the service:

```bash
sudo systemctl daemon-reload
sudo systemctl restart kula.service
```

Landlock derives the config file, storage directory, web socket, and enabled application
permissions from `config.yaml`, so it adjusts automatically at the next start. systemd does
not derive its writable paths from Kula's config; every custom writable path must also appear
in a service drop-in. Keep overrides as narrow as possible.

## Optional stateful egress filtering

Landlock restricts ports, not destination addresses, does not cover Multipath TCP, and
filters UDP only on kernels with Landlock ABI 10. For destination-aware outbound filtering
on any kernel, add firewall rules for the dedicated `kula` service account used by the
packages. They apply to every packet that user sends, whatever kind of socket it came from.

Rule order matters: allow replies to connections made to Kula, add only the collector
destinations you use, and put the final reject rule last. These examples modify the live
firewall and are not automatically persistent; adapt them to the existing policy and use
your distribution's firewall management tooling to save them.

### iptables

Create a dedicated IPv4 chain. Run this once:

```bash
sudo iptables -N KULA_EGRESS
```

Allow Kula to reply over established inbound connections:

```bash
sudo iptables -A KULA_EGRESS \
  -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
```

Add only the local application collectors that are enabled in `config.yaml`:

```bash
# Nginx or Apache2 status endpoint on local TCP port 80
sudo iptables -A KULA_EGRESS -o lo -p tcp --dport 80 -j ACCEPT

# PostgreSQL on local TCP port 5432
sudo iptables -A KULA_EGRESS -o lo -p tcp --dport 5432 -j ACCEPT

# MySQL on local TCP port 3306
sudo iptables -A KULA_EGRESS -o lo -p tcp --dport 3306 -j ACCEPT

# Ollama on local TCP port 11434
sudo iptables -A KULA_EGRESS -o lo -p tcp --dport 11434 -j ACCEPT
```

Ollama is always local: Kula accepts only a loopback `ollama.url`. For a status endpoint or
database on another host, allow its exact address and port instead of a broad port-only
rule. For example:

```bash
# PostgreSQL at 192.0.2.20:5432
sudo iptables -A KULA_EGRESS -p tcp \
  -d 192.0.2.20 --dport 5432 -j ACCEPT
```

DNS is unnecessary when every target is a literal address or resolves through `/etc/hosts`;
Kula then requests no DNS access from Landlock either. If a collector needs DNS, allow only
the configured resolver, over UDP and over TCP for answers too large for a datagram:

```bash
# systemd-resolved local stub
sudo iptables -A KULA_EGRESS -o lo -p udp \
  -d 127.0.0.53 --dport 53 -j ACCEPT
sudo iptables -A KULA_EGRESS -o lo -p tcp \
  -d 127.0.0.53 --dport 53 -j ACCEPT
```

After all required allow rules, reject everything else in the chain:

```bash
sudo iptables -A KULA_EGRESS -j REJECT
```

Finally, send packets owned by the `kula` user through the chain. Inserting this at the
start of `OUTPUT` prevents an earlier broad accept rule from bypassing the policy:

```bash
sudo iptables -I OUTPUT 1 -m owner --uid-owner kula -j KULA_EGRESS
```

Inspect the result and its ordering:

```bash
sudo iptables -L OUTPUT -n -v --line-numbers
sudo iptables -L KULA_EGRESS -n -v --line-numbers
```

`iptables` filters IPv4 only. If Kula's collectors can use IPv6, create an equivalent
`ip6tables` chain, or use the nftables `inet` example below to cover both address families.

### nftables

An `inet` table handles both IPv4 and IPv6. Create a dedicated table and output chain:

```bash
sudo nft add table inet kula
sudo nft 'add chain inet kula output { type filter hook output priority -10; policy accept; }'
```

Allow established replies owned by Kula:

```bash
sudo nft 'add rule inet kula output meta skuid "kula" ct state established,related accept'
```

Add only the local collectors you use:

```bash
# Nginx or Apache2 status endpoint on local TCP port 80
sudo nft 'add rule inet kula output meta skuid "kula" oifname "lo" tcp dport 80 accept'

# PostgreSQL on local TCP port 5432
sudo nft 'add rule inet kula output meta skuid "kula" oifname "lo" tcp dport 5432 accept'

# MySQL on local TCP port 3306
sudo nft 'add rule inet kula output meta skuid "kula" oifname "lo" tcp dport 3306 accept'

# Ollama on local TCP port 11434
sudo nft 'add rule inet kula output meta skuid "kula" oifname "lo" tcp dport 11434 accept'
```

Allow an exact remote collector destination when required:

```bash
# PostgreSQL at 192.0.2.20:5432
sudo nft 'add rule inet kula output meta skuid "kula" ip daddr 192.0.2.20 tcp dport 5432 accept'

# IPv6 example
sudo nft 'add rule inet kula output meta skuid "kula" ip6 daddr 2001:db8::20 tcp dport 5432 accept'
```

Optionally allow the local DNS stub:

```bash
sudo nft 'add rule inet kula output meta skuid "kula" oifname "lo" ip daddr 127.0.0.53 udp dport 53 accept'
sudo nft 'add rule inet kula output meta skuid "kula" oifname "lo" ip daddr 127.0.0.53 tcp dport 53 accept'
```

Add the reject rule last and inspect the complete ruleset:

```bash
sudo nft 'add rule inet kula output meta skuid "kula" reject'
sudo nft list table inet kula
```

Unix-socket collectors, including Docker or Podman and database Unix sockets, do not need
IP firewall exceptions. If configured TCP collectors use different ports, substitute the
actual values from `config.yaml` rather than adding the defaults shown here.
