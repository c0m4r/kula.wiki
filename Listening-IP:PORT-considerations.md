Default:

```yaml
# Web UI settings
web:
  enabled: true
  listen: "127.0.0.1" # use [] brackets for IPv6 addresses, e.g. "[::1]"
  port: 8080
```

Kula support both v4 and v6 and works in in various configurations:

```yaml
listen: ""           # Dual-stack, listening on all available v4 and v6 addresses (0.0.0.0 + [::])
listen: "[::]"       # all v6 or v6/v4 (kernel decides based on net.ipv6.bindv6only)
listen: "0.0.0.0"    # single tcp4 listener (v4 only)
listen: "127.0.0.1"  # single tcp4 listener bound to that address (in this case v4 localhost)
listen: "[::1]"      # single tcp6 listener bound to that address (in this case v6 localhost)
```