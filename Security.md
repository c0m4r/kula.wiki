# Security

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
```

Alternatively, remove the TCP listener entirely and use a Unix socket:

```yaml
web:
  unix_socket: /run/kula/kula.sock
  unix_socket_mode: "0660"
```

The packaged systemd unit creates `/run/kula` at startup. Grant the reverse-proxy user
access to the `kula` group if it needs to connect to this socket.

## Security configuration

All settings below belong in `/etc/kula/config.yaml` for a packaged installation.
Restart Kula after making changes:

```bash
sudo systemctl restart kula
sudo journalctl -u kula -n 50 --no-pager
```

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
- `trust_proxy` makes Kula trust proxy-provided client and scheme information. Enable it
  only when clients cannot bypass the trusted proxy. It affects client-IP rate limits and
  logging, plus the `Secure` cookie flag and HSTS through `X-Forwarded-Proto`.
- Prometheus authentication is separate from dashboard authentication. If
  `prometheus_metrics.enabled` is true and `token` is empty, `/metrics` is available
  without authentication. Set a strong bearer token unless network policy already
  protects the endpoint.

You can also reduce information disclosure in the dashboard and API:

```yaml
global:
  show_system_info: false
  show_version: false
```

Disable application collectors you do not use. Each enabled HTTP/database collector adds
the corresponding Landlock connection permission, while container monitoring may open a
Docker or Podman socket. Database collectors should always use dedicated, least-privilege
monitoring accounts.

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
```

| Option | Effect |
| --- | --- |
| `headers` | Emits CSP, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`, and HSTS on HTTPS requests. Disabling it also disables the CSP and frame response headers. |
| `frame_protection` | Sends `X-Frame-Options: DENY` and CSP `frame-ancestors 'none'`. Set it to `false` only when Kula must be embedded in an iframe. |
| `origin_validation` | Requires a same-host or explicitly allowed `Origin`/`Referer` on state-changing requests and validates browser WebSocket origins. Keep it enabled unless an equivalent control is enforced elsewhere. |
| `allowed_origins` | Allows exact cross-origin browser origins and emits credentialed CORS headers for them. Values must include the scheme and host, plus the port when non-default; wildcards and paths are not supported. |

When `allowed_origins` is non-empty, session cookies use `SameSite=None; Secure`.
Cross-origin authentication therefore requires HTTPS, either directly or through a trusted
proxy with `trust_proxy: true`. Allow only origins you control. Disabling origin validation
is particularly unsafe when authentication is also disabled.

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

Sessions have sliding expiration controlled by `session_timeout`. Session tokens are random,
stored only as SHA-256 hashes in `sessions.json`, and accepted through an `HttpOnly` cookie or
an `Authorization: Bearer` header. Cookie-authenticated state changes also require a
constant-time-checked CSRF synchronizer token.

The config may contain database passwords, the Prometheus token, and password verifiers.
Restrict it to the service account:

```bash
sudo chmod 600 /etc/kula/config.yaml
```

## Built-in security features

### Landlock

Kula confines itself with [Landlock](https://landlock.io/) after loading its configuration
and opening storage. Typical startup output looks like this:

```text
Landlock sandbox enforced (ABI v4, paths: /proc[ro] /sys[ro] /etc/kula/config.yaml[ro] /var/lib/kula[rw], net: bind TCP/27960)
```

The sandbox grants read-only access to `/proc`, `/sys`, the config file, and resolver files;
read-write access to the storage directory and configured Unix-socket locations; and only
the application-specific access needed by enabled collectors.

Landlock filesystem restrictions require Linux 5.13 or newer. TCP port restrictions require
Landlock ABI v4, available in Linux 6.7 or newer. Kula uses best-effort enforcement: on an
older kernel it applies the supported subset, and if Landlock is unavailable it logs a
warning and continues without this layer.

> [!IMPORTANT]
> Landlock TCP rules are port-based, not destination-address-based. For example, allowing a
> collector to connect to TCP port 5432 permits that port on remote hosts as well as
> localhost. Landlock also does not filter UDP traffic. Use firewall egress rules when
> destination-level restrictions are required.

### Security headers and Subresource Integrity

With `web.security.headers` enabled, Kula generates a fresh CSP nonce for each request and
allows scripts only from itself. Frame protection, MIME sniffing prevention, a restrictive
permissions policy, referrer policy, and HSTS on HTTPS are enabled as described above.

Kula also calculates [Subresource Integrity
(SRI)](https://developer.mozilla.org/en-US/docs/Web/Security/Defenses/Subresource_Integrity)
hashes for dashboard JavaScript at startup. A script whose contents no longer match its hash
will not execute. If the dashboard fails to load immediately after an upgrade and the browser
reports SRI errors, perform a hard refresh (`Ctrl+F5` or `Ctrl+Shift+R`).

### Authentication, CSRF, and rate limiting

- Login attempts are limited to 5 per 5 minutes, independently per client IP and per
  username.
- Ollama chat is limited to 10 requests per client IP per minute; Ollama metadata endpoints
  are limited to 60 per minute.
- WebSocket connections have the configurable global and per-IP limits shown above, plus a
  4096-byte incoming-message limit and ping/pong deadlines.
- State-changing requests use Origin/Referer validation. Authenticated cookie requests also
  require a synchronizer token in `X-CSRF-Token`.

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
| Kernel and namespaces | `ProtectKernelTunables=true`, `ProtectKernelModules=true`, `ProtectKernelLogs=true`, `ProtectControlGroups=true`, `ProtectClock=true`, `ProtectHostname=true`, `RestrictNamespaces=true` |
| Process behavior | `RestrictRealtime=true`, `LockPersonality=true`, `RemoveIPC=true`, `SystemCallArchitectures=native` |
| Networking | `RestrictAddressFamilies=AF_UNIX AF_INET AF_INET6 AF_NETLINK` |

`RuntimeDirectory=kula` creates `/run/kula` with mode `0750` for the optional web Unix
socket. `LimitNOFILE=65536` bounds file descriptors. `/proc` hiding (`ProtectProc` and
`ProcSubset`) and a syscall allow-list are intentionally omitted because Kula must inspect
system-wide process, cgroup, device, and socket data.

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

Landlock restricts TCP ports but cannot restrict destination addresses, and it does not
filter UDP. For destination-aware outbound filtering, add firewall rules for the dedicated
`kula` service account used by the packages.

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

For an application on another host, allow its exact address and port instead of a broad
port-only rule. For example:

```bash
# PostgreSQL at 192.0.2.20:5432
sudo iptables -A KULA_EGRESS -p tcp \
  -d 192.0.2.20 --dport 5432 -j ACCEPT
```

DNS is unnecessary when every target is a literal address or resolves through `/etc/hosts`.
If a collector needs DNS, allow only the configured resolver:

```bash
# systemd-resolved local stub
sudo iptables -A KULA_EGRESS -o lo -p udp \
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
```

Add the reject rule last and inspect the complete ruleset:

```bash
sudo nft 'add rule inet kula output meta skuid "kula" reject'
sudo nft list table inet kula
```

Unix-socket collectors, including Docker or Podman and database Unix sockets, do not need
IP firewall exceptions. If configured TCP collectors use different ports, substitute the
actual values from `config.yaml` rather than adding the defaults shown here.
