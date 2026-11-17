<div align="center">

<img width="128" alt="Kula" src="https://kula.ovh/kula.svg" />

# K U L A

**轻量、自包含的 Linux® 服务器监控工具。**

[🌏 官网](https://kula.ovh) | [👀 演示](https://demo.kula.ovh/) | [🐋 Docker Hub](https://hub.docker.com/r/c0m4r/kula) | [📦 发布版本](https://github.com/c0m4r/kula/releases)

零依赖。无需外部数据库。单个二进制文件。部署即用。

<img src="https://kula.ovh/dark.png" alt="Kula" />

</div>

## 📦 功能

Kula 每秒直接从 `/proc` 和 `/sys` 读取系统指标,将其存入内置的分层环形缓冲区存储引擎,并通过实时 Web 仪表盘、终端界面(TUI)和 Prometheus 端点提供数据。

| 指标 | 采集内容 |
|------|----------|
| **CPU** | 总使用率(user、system、iowait、irq、softirq、steal)+ 核心数 |
| **GPU** | 负载、功耗、显存 |
| **负载** | 1 / 5 / 15 分钟平均值,运行中及总任务数 |
| **内存** | 总量、空闲、可用、已用、buffers、cached、shmem |
| **交换空间** | 总量、空闲、已用 |
| **网络** | 每个接口的吞吐量、每秒包数、错误、丢包;TCP 统计;套接字 |
| **磁盘** | 每个设备的 I/O(字节/秒、IOPS);文件系统使用情况 |
| **系统** | 运行时间、熵、时钟同步、主机名、登录用户数 |
| **进程** | 运行、睡眠、阻塞、僵尸进程数 |
| **Kula 自身** | Kula 的 CPU、RSS 内存、打开的文件描述符 |
| **温度** | CPU、GPU 和磁盘温度 |
| **电池** | 电源 / 电池状态 |
| **容器** | Docker、podman、cgroups |
| **应用** | PostgreSQL、MySQL/MariaDB、nginx、apache2 |
| **自定义** | 通过自定义指标监控任何内容 |

### 主要特性

- **Web 仪表盘** — 实时图表、历史数据平移与缩放、Min–Max 区间带、Focus 和 TV 模式、可重新排列的卡片、硬件信息页面,支持 26 种语言。
- **终端界面** — 通过 SSH 快速实时查看,包含已存储历史数据的图表。
- **分层存储** — 固定大小的环形缓冲区文件保存 1 秒原始样本以及 1 分钟和 5 分钟聚合数据。无需运维数据库。
- **应用监控** — nginx、Apache2、PostgreSQL、MySQL/MariaDB、容器,以及自定义指标。
- **Prometheus 导出器** — 将 Kula 接入现有的可观测性体系。
- **AI 助手** — 可选的指标对话功能,由本地 Ollama 模型驱动。
- **身份验证** — 可选的 Argon2id 登录,支持多用户。
- **备份** — 定时生成存储数据快照。
- **默认安全** — 严格的响应头、CSRF 防护、速率限制、DNS 重绑定防护,以及限制文件和网络访问的Landlock 沙箱。

## ⚙️ 工作原理

```
    ╭──────────────────────────────────────────────╮
    │                  Linux Kernel                │
    │      /proc/stat  /proc/meminfo  /sys/...     │
    ╰───────────────────────┬──────────────────────╯
                            │ Read every 1s
                            ▼
    ╭──────────────────────────────────────────────╮
    │                   Collectors                 │
    ╰───────────────────────┬──────────────────────╯
                            │ Live Data
         ╭──────────────────┼─────────────────────╮
         ▼                  ▼                     ▼
╭─────────────────╮  ╭────────────────╮  ╭─────────────────╮
│ Storage Engine  │  │   Web Server   │  │   TUI Terminal  │
╰───┬─────────────╯  ╰──────┬─────────╯  ╰─────────────────╯
    ▼                       ▼
╭──────────┬──────────┬──────────╮   ╭───────────────╮
│  Tier 0  │  Tier 1  │  Tier 2  │   │   Dashboard   │
│    1s    │    1m    │    5m    │   ╰───────────────╯
╰──────────┴──────────┴──────────╯
```

Kula 将指标写入固定大小的二进制文件,这些文件以环形缓冲区的方式工作:文件写满后,新数据会覆盖最旧的数据。较旧的数据会在下一层中聚合:

- **Tier 0** — 每秒原始样本
- **Tier 1** — 每分钟聚合
- **Tier 2** — 每 5 分钟聚合

## 💾 安装

Kula 是一个无依赖的单一二进制文件:上传到服务器并运行即可。提供 **amd64**、**arm64** 和 **riscv64** 架构的软件包。

安装方式:

- 引导式安装程序
- 独立二进制文件(tar.gz 压缩包)
- Docker
- `.deb` 软件包(Debian / Ubuntu)
- `.rpm` 软件包(RHEL / Fedora / CentOS / Rocky / Alma)
- AUR(Arch Linux / Manjaro)
- Snap
- 从源码构建(需要 Go)

最新的命令和校验和请参阅 [README](https://github.com/c0m4r/kula#-installation) 和 [安装文档](https://github.com/c0m4r/kula/blob/main/docs/user/02-installation.md)。下载地址:[Releases](https://github.com/c0m4r/kula/releases)。

> 切勿不加思考地将命令粘贴到终端中。即使校验了校验和,也无法替代审查代码。

## 💻 使用

启动 Kula:

```bash
./kula
```

仪表盘地址:http://localhost:27960

可以在 `config.yaml` 中或通过环境变量 `KULA_LISTEN` 和 `KULA_PORT` 修改端口和监听地址。

终端界面:

```bash
./kula tui
```

为可选的登录功能生成密码哈希(将输出添加到 `config.yaml` 的 `web.auth` 下):

```bash
./kula hash-password
```

## ⚙️ 配置

所有设置都在 `config.yaml` 中。[config.example.yaml](https://github.com/c0m4r/kula/blob/main/config.example.yaml)列出了每个选项及其默认值,[配置参考](https://github.com/c0m4r/kula/blob/main/docs/user/04-configuration.md)对每个选项进行了说明。

## 📚 文档

完整文档(英文):[docs](https://github.com/c0m4r/kula/blob/main/docs/README.md)。

## 🔒 隐私

Kula 完全运行在你自己的基础设施上。无需云连接或第三方 API,可在隔离网络中运行,从不向外部服务器发送数据,不展示广告,也无需注册。

## 📖 许可证

[GNU Affero General Public License v3.0](https://github.com/c0m4r/kula/blob/main/LICENSE)

## 🫶 致谢与署名

- [Linux®](https://github.com/torvalds/linux) 是 Linus Torvalds 在美国和其他国家的注册商标。
- [Chart.js](https://www.chartjs.org/) 库 — 许可证: [MIT](https://github.com/chartjs/Chart.js/blob/master/LICENSE.md)
- [Inter](https://github.com/rsms/inter) 字体 — 作者: Rasmus Andersson，许可证: [OFL-1.1](https://openfontlicense.org/)
- [Press Start 2P](https://fonts.google.com/specimen/Press+Start+2P?query=CodeMan38) 字体 — 作者: CodeMan38，许可证: [OFL-1.1](https://openfontlicense.org/)
