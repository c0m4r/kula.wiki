```mermaid
flowchart TD
    subgraph Sources["🐧 Data Sources"]
        kernel["Linux Kernel<br/>/proc, /sys, statfs, adjtimex"]
        apps["Applications<br/>nginx, Apache2, PostgreSQL, MySQL<br/>Docker / Podman, nvidia.log"]
        custom["Custom Metrics<br/>JSON pushed to kula.sock"]
    end

    subgraph Serve["⚙️ kula serve (single binary, Landlock sandbox)"]
        collectors["📊 Collectors<br/>CPU, Mem, Net, Disk, System, Processes, Self<br/>GPU, PSU, Containers, Applications, Custom"]
        sysinfo["🧾 System Info<br/>hardware inventory"]
        storage["💽 Storage Engine<br/>positional codec + CRC-32, aggregation<br/>seek index, query planner"]
        backup["🗄️ Backup Scheduler<br/>cron"]

        subgraph Web["🌐 Web Server (auth, CSRF, CSP, SRI)"]
            ws["WebSocket /ws"]
            api["REST API<br/>/api/current, /api/history<br/>/api/system-info, /api/config"]
            prom["/metrics"]
            ai["AI proxy<br/>/api/ollama/*"]
        end
    end

    subgraph Tiers["📦 Tiered Ring-Buffer Files (fixed size)"]
        tier0[("Tier 0 - tier_0.dat<br/>1s raw samples<br/>250 MB")]
        tier1[("Tier 1 - tier_1.dat<br/>1m rollups<br/>150 MB")]
        tier2[("Tier 2 - tier_2.dat<br/>5m rollups<br/>50 MB")]
    end

    snapshots[("backup/TIMESTAMP/<br/>tier_N.dat.gz")]

    subgraph Clients["👥 Consumers"]
        dashboard["📈 Web Dashboard<br/>embedded SPA + Chart.js"]
        prometheus["🔥 Prometheus"]
        ollama["🤖 Ollama"]
    end

    subgraph TUI["💻 kula tui (separate process, own sandbox)"]
        tuicoll["📊 Collectors<br/>(no custom socket)"]
        tuiview["Terminal UI<br/>live view + history"]
    end

    %% Collection
    kernel -- "read every 1s" --> collectors
    apps -- "polled off the tick" --> collectors
    custom -- "push" --> collectors
    kernel --> sysinfo

    %% Sample fan-out, once per tick
    collectors -- "WriteSample" --> storage
    collectors -- "BroadcastSample" --> ws
    collectors -- "latest sample" --> api
    sysinfo --> api

    %% Storage
    storage -- "every sample" --> tier0
    storage -- "1m window closes" --> tier1
    storage -- "5m window closes<br/>(built from 1m rollups)" --> tier2
    storage -- "history query" --> api
    storage -- "latest sample" --> prom
    storage -- "latest sample + chart ranges" --> ai

    %% Backups
    Tiers -. "snapshot without<br/>stalling writes" .-> backup
    backup --> snapshots

    %% Consumers
    ws -- "live stream" --> dashboard
    api -- "JSON" --> dashboard
    dashboard -- "chat" --> ai
    ai <--> ollama
    prometheus -- "scrape" --> prom

    %% TUI
    kernel -- "read every 1s" --> tuicoll
    apps -- "polled" --> tuicoll
    tuicoll -- "live data" --> tuiview
    Tiers -. "read-only" .-> tuiview
```