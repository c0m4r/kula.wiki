## Recommendations

For a read-only monitoring dashboard some Kula's security features may seem overkill, but they are available to those interested.

It's best to hide the dashboard behind a firewall or VPN. If you want to expose it publicly, I recommend using a reverse proxy with HTTPS like nginx.

## Security features

#### Landlock

We use [Landlock](https://landlock.io/) for sandboxing to limit potential attack vectors i.e. against supply chain attacks.

```bash
2026/03/07 12:02:18 Landlock sandbox enforced (paths: /proc[ro] /sys[ro] /home/kula/config.yaml[ro] /var/lib/kula[rw], net: bind TCP/27960)
```

To use the full potential of Landlock, ABI v4 is required, which is available in Linux kernel version 6.7+.

#### Security headers

Strict Content-Security-Policy with no external JS sources to prevent XSS attacks.

#### Rate limiting

Rate-limiting is also present as a way of DoS / resource exhaustion attacks mitigation.

#### Authentication

Kula uses Argon2id for password hashing. If you enable authentication, it is highly recommended to [tune the Argon2 parameters](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) (`time`, `memory`, `threads`) in `config.yaml` based on your hardware capabilities to increase resistance against cracking.

Important: Your `config.yaml` file contains the plaintext `password_salt` and the generated `password_hash`. Ensure the configuration file is protected from unauthorized access on the server:

```bash
chmod 600 /path/to/kula/config.yaml
```