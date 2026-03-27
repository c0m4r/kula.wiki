## Recommendations

For a read-only monitoring dashboard some Kula's security features may seem overkill, but they are available to those interested.

It's best to hide the dashboard behind a firewall or VPN. If you want to expose it publicly, I recommend using a [reverse proxy](https://github.com/c0m4r/kula/wiki/Running-behind-reverse-proxy-(nginx)) with HTTPS like nginx.

## Security features

#### Landlock

We use [Landlock](https://landlock.io/) for sandboxing to limit potential attack vectors i.e. against supply chain attacks.

```bash
2026/03/07 12:02:18 Landlock sandbox enforced (paths: /proc[ro] /sys[ro] /home/kula/config.yaml[ro] /var/lib/kula[rw], net: bind TCP/27960)
```

To use the full potential of Landlock, ABI v4 is required, which is available in Linux kernel version 6.7+.

> [!IMPORTANT]
> When using application monitoring, i.e. nginx or postgres Landlock sandbox will open connections to TCP ports that these application use, however Landlock cannot distinguish between localhost and remote addresses, thus it will open  connections to **any** service listening on these ports, also external ones. You might want to supplement it with [firewall rules](#stateful-egress-filtering).

#### Security headers

Kula has a built-in strict Content-Security-Policy with no external JS sources to prevent XSS attacks. We also use [nonces](https://developer.mozilla.org/en-US/docs/Glossary/Nonce) for all JS files.

#### Subresource Integrity

Kula calculates [SRI](https://developer.mozilla.org/en-US/docs/Web/Security/Defenses/Subresource_Integrity) checksums for each JS files loaded by the dashboard in order to prevent manipulation of scripts.

A side effect of using SRI may be problems loading the dashboard after updates, as checksums are stored in the cache. Therefore, if the dashboard doesn't load and you see SRI-related errors in the console, you should clear the cache (hit CTRL+F5 or CTRL+SHIT+R once and if it doesn't work, hit F5 after that).

#### Rate limiting

Rate-limiting for API endpoints is also present as a way of DoS / resource exhaustion attacks mitigation.

However, Kula should also be secured with external, global rate-limiting mechanisms.

You must experiment with the vaules but what should be enough:

* 10 req/s with burst 20
* 20 req/s
* 100 req / 10s
* connections/IP: 5

#### Authentication

Kula uses Argon2id for password hashing. If you enable authentication, it is highly recommended to [tune the Argon2 parameters](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) (`time`, `memory`, `threads`) in `config.yaml` based on your hardware capabilities to increase resistance against cracking.

Important: Your `config.yaml` file contains the plaintext `password_salt` and the generated `password_hash`. Ensure the configuration file is protected from unauthorized access on the server:

```bash
chmod 600 /path/to/kula/config.yaml
```

## Hardening

### Stateful Egress Filtering

You might want to block Kula from making outbound connections, as an additional measure against supply chain attacks.

This can be achieved using firewall rules. You must however run kula on a separate user account first, as firewall rules are based on user's UID.

#### iptables

If you use applications monitoring you might want to allow Kula connecting to them first:

```bash
# (Optional) Allow localhost HTTP (80) for Nginx monitoring
sudo iptables -I OUTPUT -o lo -p tcp -m owner --uid-owner kula --dports 80 -j ACCEPT

# (Optional) Allow localhost PostgreSQL (5432)
sudo iptables -I OUTPUT -o -p tcp -m owner --uid-owner kula --dport 5432 -j ACCEPT
```

Then you must allow Kula to respond to incoming traffic and likely to the DNS resolver, then block all of the rest.

```bash
# 1. First Allow Kula to respond to existing connections
sudo iptables -A OUTPUT -m owner --uid-owner kula -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT

# 2. Block Kula from starting ANY new outbound connections
sudo iptables -A OUTPUT -m owner --uid-owner kula -m conntrack --ctstate NEW -j DROP

# 3. Allow Kula connecting to localhost DNS (UDP 53)
sudo iptables -A OUTPUT -o lo -p udp -m owner --uid-owner kula --dport 53 -j ACCEPT
# or explicitly set the destination IP
sudo iptables -A OUTPUT -d 1.1.1.1 -p udp -m owner --uid-owner kula --dport 53 -j ACCEPT

# 4. Drop everything else that originates from Kula
sudo iptables -A OUTPUT -m owner --uid-owner kula -j REJECT
```

#### nftables

Example rules:

```bash
# First Allow Kula to respond to existing connections
sudo nft add rule ip filter OUTPUT skuid "kula" ct state { established, related } accept

# Block Kula from starting ANY new outbound connections
sudo nft add rule ip filter OUTPUT skuid "kula" ct state new drop

# Allow localhost HTTP (80) and PostgreSQL (5432) if used
sudo nft add rule ip filter OUTPUT skuid "kula" oifname "lo" tcp dport { 80, 5432 } accept

# Allow DNS ONLY if talking to a local resolver
sudo nft add rule ip filter OUTPUT skuid "kula" oifname "lo" udp dport 53 accept
# or explicitly set the destination IP
sudo nft add rule ip filter OUTPUT skuid "kula" ip daddr 1.1.1.1 udp dport 53 accept

# Drop everything else for this user on ALL interfaces
sudo nft add rule ip filter OUTPUT skuid "kula" drop
```