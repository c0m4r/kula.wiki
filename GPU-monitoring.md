# GPU Monitoring
 
Kula supports GPU monitoring for **AMD**, **Intel**, and **NVIDIA** graphics cards. AMD and Intel GPUs are supported natively via Linux sysfs with no additional setup. NVIDIA support requires a small external helper script due to how the NVIDIA driver exposes metrics.
 
## AMD and Intel GPUs
 
No setup is required. Kula reads AMD and Intel GPU metrics directly from the Linux sysfs interface:
 
| Metric | AMD (`amdgpu`) | Intel integrated (`i915`/`xe`) | Intel Arc discrete (`xe`) |
|--------|---------------|-------------------------------|--------------------------|
| Temperature | ✅ | ✅ | ✅ |
| VRAM used / total | ✅ | — | — |
| GPU load % | ✅ | — | — |
| Power draw | ✅ | ✅ (derived) | ✅ |
 
Intel integrated GPUs do not expose VRAM usage or load percentage through sysfs. Power draw on older Intel integrated GPUs (i915 driver) is derived from an energy counter rather than read directly. These limitations are driver-level and not specific to Kula.

## NVIDIA
 
Kula runs inside a **Landlock sandbox** - a Linux kernel security feature that restricts the process to only the files and network ports it actually needs. This is intentional: a monitoring tool that has unrestricted access to your entire filesystem is itself a security risk.
 
NVIDIA's closed-source driver does not expose GPU metrics (temperature, VRAM usage, load, power draw) through the standard Linux sysfs interface at `/sys/class/drm/`. Instead, metrics are only accessible via the proprietary NVML library, which communicates with the driver through device nodes like `/dev/nvidiactl` and `/dev/nvidia0`, and requires loading several NVIDIA shared libraries.
 
Granting Kula's sandboxed process access to all of those paths and libraries would mean adding dozens of Landlock exceptions — `/usr/lib`, `/usr/lib64`, `/etc/ld.so.cache`, `/etc/nvidia`, `/dev/nvidia*`, and more. The sandbox would no longer be meaningful.
 
The solution is a **thin helper script** that runs outside the sandbox, calls `nvidia-smi`, and writes the results to a file in Kula's storage directory. Kula reads that file. The sandbox stays tight, the metrics flow, and the NVIDIA driver complexity is fully isolated to a small, auditable script.
 
```
┌─────────────────────────────────┐
│  kula (Landlock sandboxed)      │
│                                 │
│  reads ──► nvidia.log           │◄──── nvidia-exporter.sh
│  (storage dir, already allowed) │          │
└─────────────────────────────────┘          ▼
                                         nvidia-smi
                                             │
                                             ▼
                                     NVIDIA kernel driver
```
 
The helper script is ~40 lines of bash. You can read it in 30 seconds and verify exactly what it does.
 
---
 
### Requirements
 
- NVIDIA driver installed (closed or open kernel module)
- `nvidia-smi` available in `PATH`
- Bash
 
To check:
```bash
which nvidia-smi && nvidia-smi --query-gpu=name --format=csv,noheader
```
 
---
 
### Setup
 
#### 1. Locate the helper script
 
The script ships with Kula at `scripts/nvidia-exporter.sh`. It is also reproduced in full at the bottom of this document.
 
#### 2. Make it executable
 
```bash
chmod +x /path/to/kula/scripts/nvidia-exporter.sh
```
 
#### 3. Run the exporter
 
The script takes two optional arguments: the Kula storage directory and the polling interval in seconds.
 
```bash
# Default: storage dir /var/lib/kula, 1 second interval
./scripts/nvidia-exporter.sh
 
# Custom storage dir (must match Kula's storage.directory in config)
./scripts/nvidia-exporter.sh /home/user/.kula 1
 
# Custom interval (e.g. every 2 seconds)
./scripts/nvidia-exporter.sh /var/lib/kula 2
```
 
The script will print its status and then run in the foreground:
 
```
Kula NVIDIA Exporter started. Writing to /var/lib/kula/nvidia.log every 1s
```
 
Keep it running in a separate terminal, a tmux session, or set it up as a service (see below).
 
#### 4. Start Kula
 
Start Kula normally. It will detect the `nvidia.log` file automatically and GPU metrics will appear in the dashboard.
 
---
 
### Running as a systemd service (recommended)
 
For a persistent setup, run the exporter as a systemd service so it starts automatically and restarts on failure.
 
Create `/etc/systemd/system/kula-nvidia-exporter.service`:
 
```ini
[Unit]
Description=Kula NVIDIA GPU Metrics Exporter
After=network.target
 
[Service]
Type=simple
ExecStart=/usr/local/share/kula/scripts/nvidia-exporter.sh /var/lib/kula 1
Restart=always
RestartSec=5
User=kula
 
[Install]
WantedBy=multi-user.target
```
 
Then enable and start it:
 
```bash
sudo systemctl daemon-reload
sudo systemctl enable --now kula-nvidia-exporter
sudo systemctl status kula-nvidia-exporter
```
 
> **Note:** The service user (`kula` in the example) must have write access to Kula's storage directory and execute access to `nvidia-smi`.
 
---
 
### How it works
 
Every second (configurable), the exporter runs:
 
```bash
nvidia-smi \
  --query-gpu=pci.bus_id,temperature.gpu,utilization.gpu,memory.used,memory.total,power.draw \
  --format=csv,noheader,nounits
```
 
The output is written atomically to `nvidia.log` in Kula's storage directory using a temporary file and `mv`, so Kula never reads a partially written file:
 
```
00000000:01:00.0, 45, 12, 2048, 16376, 89.50
```
 
Kula reads this file on every collection tick. It checks the file's modification time — if the file is older than 5× the collection interval (minimum 5 seconds), it is considered stale and metrics are silently omitted from the dashboard rather than showing outdated values.
 
Multiple GPU systems are supported: each GPU appears on its own line, and Kula correlates each line to the correct GPU using the PCI bus ID.
 
---
 
### Metrics collected
 
| Metric | Source |
|--------|--------|
| Temperature | `temperature.gpu` |
| GPU load % | `utilization.gpu` |
| VRAM used / total | `memory.used`, `memory.total` |
| Power draw (W) | `power.draw` |
 
If a metric is unavailable for your GPU model (reported as `[N/A]` by `nvidia-smi`), it is silently omitted from the dashboard — no errors are logged.
 
---
 
### Troubleshooting
 
**No GPU metrics in the dashboard**
 
Check that the exporter is running and writing to the correct directory:
 
```bash
ls -la /var/lib/kula/nvidia.log
cat /var/lib/kula/nvidia.log
```
 
The file should exist and its modification time should be within the last few seconds. If it does not exist, the exporter is not running or is writing to a different path.
 
**`nvidia-smi not found` error**
 
The NVIDIA driver is not installed or `nvidia-smi` is not in `PATH`. Verify with:
 
```bash
which nvidia-smi
nvidia-smi
```
 
**`Error: another instance is already running`**
 
A previous exporter instance did not exit cleanly. Remove the lock file:
 
```bash
rm /var/lib/kula/nvidia-exporter.lock
```
 
**Permission denied writing to storage directory**
 
The user running the exporter does not have write access to Kula's storage directory. Either run the exporter as the same user as Kula, or adjust directory permissions:
 
```bash
chmod 775 /var/lib/kula
```
 
**Metrics appear then disappear**
 
The exporter stopped or is running too slowly. Check its process status and consider increasing the staleness threshold by running `nvidia-smi` less frequently if your system is under heavy load.