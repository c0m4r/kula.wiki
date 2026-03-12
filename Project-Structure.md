## Project Structure

```
kula/
├── cmd/
│   ├── kula/
│   │   ├── main.go             # CLI entry point, flag parsing, commands
│   │   └── system_info.go      # getOSName and getKernelVersion home
│   └── gen-mock-data/
│       └── main.go             # Mock data generator utility
├── internal/
│   ├── collector/              # Metric collectors (/proc, /sys readers)
│   │   ├── collector.go        #   Orchestrator — gathers all metrics
│   │   ├── types.go            #   Sample struct (CPU, mem, net, disk...)
│   │   ├── cpu.go              #   /proc/stat parser
│   │   ├── memory.go           #   /proc/meminfo parser
│   │   ├── network.go          #   /proc/net/* parser
│   │   ├── disk.go             #   /proc/diskstats + /proc/mounts
│   │   └── system.go           #   Uptime, entropy, hostname
│   ├── config/                 # YAML config loader with defaults
│   ├── sandbox/                # Linux Landlock sandboxing
│   ├── storage/                # Tiered ring-buffer engine
│   │   ├── store.go            #   Multi-tier coordinator + aggregation
│   │   ├── tier.go             #   Single ring-buffer file
│   │   └── codec.go            #   JSON encode/decode for samples
│   ├── testdata/               # Sample data for unit tests
│   ├── tui/                    # Terminal UI (bubbletea + lipgloss)
│   └── web/                    # HTTP/WebSocket server
│       ├── server.go           #   Routes, API handlers, startup
│       ├── websocket.go        #   Live streaming hub + client mgmt
│       ├── auth.go             #   Argon2id auth, sessions, middleware
│       └── static/             #   Embedded SPA (served from binary)
│           ├── index.html      #     Dashboard markup
│           ├── app.js          #     Charts, WebSocket, UI logic
│           └── style.css       #     Dark theme, glassmorphism
├── addons/
│   ├── inspect_tier.py         # Standalone Python script for reading tiers
│   ├── benchmark.sh            # Storage engine benchmark suite (formatted output)
│   ├── build.sh                # Cross-compile (amd64/arm64/riscv64)
│   ├── build_aur.sh            # Arch AUR PKGBUILD generator
│   ├── build_deb.sh            # Debian package builder
│   ├── build_rpm.sh            # RHEL package builder
│   ├── check.sh                # Linting + testing
│   ├── install.sh              # Guided installation wizard
│   ├── man/kula.1              # Man page
│   ├── gen-mock-data.sh        # Build mock data generator
│   ├── go_modules_updates.py   # Check for go modules updates
│   ├── update.sh               # Check for Kula updates
│   ├── release.sh              # CI packaging wrapper
│   ├── bash-completion/        # Bash completion script
│   ├── docker/                 # Dockerfile + compose
│   └── init/                   # Service files (systemd/openrc/runit)
├── reviews/                    # Code reviews, security audits done by various LLMs
├── config.example.yaml         # Sample configuration file
├── VERSION                     # Single source of truth for version
├── CHANGELOG.md                # Changelog (well thank you captain obvious)
└── LICENSE                     # AGPL-3.0
```