# Backup

https://github.com/c0m4r/kula/blob/main/docs/user/12-backups.md

Kula can take scheduled, consistent snapshots of its storage tier files.

Backups are disabled by default. Set `backup.enabled = true` in config.yaml and restart Kula to enable them.

## Configuration

```yaml
backup:
  # Master switch for scheduled backups (default: false)
  enabled: true
  # When to run, as a standard 5-field crontab expression
  # (minute hour day-of-month month day-of-week). Default: midnight.
  cron: "0 0 * * *"
  # How many tiers to back up, counting from the raw tier (default: 3).
  # 1 = tier_0.dat only, 2 = tier_0 + tier_1, 3 = all three.
  maxtier: 3
  # How long to keep backups before pruning. Supports s, m, h, d.
  # Empty disables pruning. Default: 1d.
  retention: 1d
  # Gzip each backed-up tier file to tier_N.dat.gz (default: true).
  compress: true
```

### Options

| Option      | Default       | Description |
|-------------|---------------|-------------|
| `enabled`   | `false`       | Turns the backup scheduler on or off. |
| `cron`      | `"0 0 * * *"` | Standard 5-field crontab expression. Supports `*`, lists (`1,15`), ranges (`0-6`), and steps (`*/15`). Resolution is one minute. |
| `maxtier`   | `3`           | Number of tiers to back up, counting from the raw tier. Values larger than the number of configured tiers are clamped. |
| `retention` | `"1d"`        | How long to keep backups. Suffixes: `s`, `m`, `h`, `d`. Empty string disables pruning (keep forever). |
| `compress`  | `true`        | When true, each tier file is gzip-compressed (`tier_N.dat.gz`). |

`cron` is validated at startup — an invalid expression stops Kula with an error.

## Where backups are stored

Backups live under a `backup/` directory inside your storage directory
(`storage.directory`, default `/var/lib/kula`). Each run writes a timestamped
sub-directory named `YYYYMMDD-HHMMSS` (local time):

```
/var/lib/kula/
├── tier_0.dat
├── tier_1.dat
├── tier_2.dat
└── backup/
    ├── 20260604-000000/
    │   ├── tier_0.dat.gz
    │   ├── tier_1.dat.gz
    │   └── tier_2.dat.gz
    └── 20260605-000000/
        ├── tier_0.dat.gz
        ├── tier_1.dat.gz
        └── tier_2.dat.gz
```

A run directory is written to a temporary `*.tmp` name and renamed into place
only after every tier has been copied, so an interrupted backup never leaves a
partial run that looks complete.

## How it works

- Snapshots are taken under the storage lock, so a backup is always an internally
  consistent copy that can be reopened by Kula — no need to stop the daemon.
- With `compress: true`, the raw copy is taken under the lock and gzip runs
  afterwards (outside the lock), keeping any pause in the collection loop minimal.
- Expired backups are pruned on startup and after each run. Only directories Kula
  created (matching the `YYYYMMDD-HHMMSS` name) are touched — anything else you
  put in `backup/` is left alone.

## Inspecting a backup

`kula inspect` reads tier files in the configured storage directory. To inspect a
backup, decompress it into a scratch directory and point a minimal config at it:

```bash
mkdir -p /tmp/kula-restore
gunzip -c /var/lib/kula/backup/20260604-000000/tier_0.dat.gz > /tmp/kula-restore/tier_0.dat

cat > /tmp/inspect.yaml <<'EOF'
storage:
  directory: /tmp/kula-restore
  tiers:
    - resolution: 1s
      max_size: 250MB
web:
  enabled: false
EOF

kula -config /tmp/inspect.yaml inspect
```

## Restoring from a backup

1. Stop Kula:
   ```bash
   sudo systemctl stop kula   # or however you run it
   ```
2. Restore the tier files into the storage directory. With compression:
   ```bash
   cd /var/lib/kula/backup/20260604-000000
   for f in tier_*.dat.gz; do
     gunzip -c "$f" > "/var/lib/kula/${f%.gz}"
   done
   ```
   Without compression, just copy the `tier_*.dat` files into `/var/lib/kula/`.
3. Make sure the restored files are owned by the user Kula runs as, then start it:
   ```bash
   sudo chown kula:kula /var/lib/kula/tier_*.dat
   sudo systemctl start kula
   ```

> **Note:** restore only the tiers you backed up. If you used `maxtier: 1`, only
> `tier_0.dat` is in the backup; leave the other tier files in place or let Kula
> recreate them.
