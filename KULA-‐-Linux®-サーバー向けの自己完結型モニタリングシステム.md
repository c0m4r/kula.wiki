<div align="center">

<img width="128" alt="Kula" src="https://kula.ovh/kula.svg" />

# K U L A

**軽量で自己完結型の Linux® サーバー監視ツール。**

[🌏 ウェブサイト](https://kula.ovh) | [👀 デモ](https://demo.kula.ovh/) | [🐋 Docker Hub](https://hub.docker.com/r/c0m4r/kula) | [📦 リリース](https://github.com/c0m4r/kula/releases)

依存関係ゼロ。外部データベース不要。単一バイナリ。置いて実行するだけ。

<img src="https://kula.ovh/dark.png" alt="Kula" />

</div>

## 📦 できること

Kula は毎秒 `/proc` と `/sys` からシステムメトリクスを直接読み取り、内蔵の階層型リングバッファストレージエンジンに保存し、リアルタイムの Web ダッシュボード、ターミナル UI(TUI)、Prometheus エンドポイントで提供します。

| メトリクス | 収集内容 |
|------------|----------|
| **CPU** | 全体の使用率(user、system、iowait、irq、softirq、steal)+ コア数 |
| **GPU** | 負荷、消費電力、VRAM |
| **ロード** | 1 / 5 / 15 分平均、実行中および全タスク数 |
| **メモリ** | 合計、空き、利用可能、使用中、バッファ、キャッシュ、shmem |
| **スワップ** | 合計、空き、使用中 |
| **ネットワーク** | インターフェースごとのスループット、パケット/秒、エラー、ドロップ、TCP 統計、ソケット |
| **ディスク** | デバイスごとの I/O(バイト/秒、IOPS)、ファイルシステム使用量 |
| **システム** | 稼働時間、エントロピー、時刻同期、ホスト名、ログインユーザー数 |
| **プロセス** | 実行中、スリープ、ブロック、ゾンビの数 |
| **Kula 自身** | Kula の CPU、RSS メモリ、オープンファイルディスクリプタ |
| **温度** | CPU、GPU、ディスクの温度 |
| **バッテリー** | 電源 / バッテリーの状態 |
| **コンテナ** | Docker、podman、cgroups |
| **アプリケーション** | PostgreSQL、MySQL/MariaDB、nginx、apache2 |
| **カスタム** | カスタムメトリクスで何でも監視 |

### 主な機能

- **Web ダッシュボード** — ライブチャート、履歴のパンとズーム、Min–Max バンド、Focus モードとTV モード、並べ替え可能なカード、ハードウェア情報ページ、26 言語対応。
- **ターミナル UI** — SSH 越しにすばやく確認でき、保存済み履歴のチャートも表示。
- **階層型ストレージ** — 固定サイズのリングバッファファイルに 1 秒の生データと 1 分・5 分の集計を保存。運用するデータベースは不要。
- **アプリケーション監視** — nginx、Apache2、PostgreSQL、MySQL/MariaDB、コンテナ、そしてカスタムメトリクス。
- **Prometheus エクスポーター** — 既存の監視基盤から Kula をスクレイプできます。
- **AI アシスタント** — ローカルの Ollama モデルによる、メトリクスについてのオプションのチャット。
- **認証** — オプションの Argon2id ログイン、複数ユーザー対応。
- **バックアップ** — ストレージのスケジュールされたスナップショット。
- **デフォルトで安全** — 厳格なヘッダー、CSRF 対策、レート制限、DNS リバインディング対策、ファイルとネットワークへのアクセスを制限する Landlock サンドボックス。

## ⚙️ 仕組み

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

Kula はメトリクスを、リングバッファとして動作する固定サイズのバイナリファイルに書き込みます。ファイルがいっぱいになると、新しいデータが最も古いデータを上書きします。古いデータは次の階層で集計されます。

- **Tier 0** — 1 秒ごとの生サンプル
- **Tier 1** — 1 分ごとの集計
- **Tier 2** — 5 分ごとの集計

## 💾 インストール

Kula は依存関係のない単一バイナリです。サーバーにアップロードして実行するだけです。**amd64**、**arm64**、**riscv64** 向けのパッケージが用意されています。

インストール方法:

- 対話式インストーラー
- スタンドアロンバイナリ(tar.gz アーカイブ)
- Docker
- `.deb` パッケージ(Debian / Ubuntu)
- `.rpm` パッケージ(RHEL / Fedora / CentOS / Rocky / Alma)
- AUR(Arch Linux / Manjaro)
- Snap
- ソースからビルド(Go が必要)

最新のコマンドとチェックサムは [README](https://github.com/c0m4r/kula#-installation) と [インストールドキュメント](https://github.com/c0m4r/kula/blob/main/docs/user/02-installation.md)を参照してください。ダウンロード: [Releases](https://github.com/c0m4r/kula/releases)。

> コマンドを安易にターミナルに貼り付けないでください。チェックサムの確認も、コードを確認することの代わりにはなりません。

## 💻 使い方

Kula の起動:

```bash
./kula
```

ダッシュボードのアドレス: http://localhost:27960

ポートと待ち受けアドレスは `config.yaml` または環境変数 `KULA_LISTEN`、`KULA_PORT` で変更できます。

ターミナル UI:

```bash
./kula tui
```

オプションのログイン用パスワードハッシュの生成(出力を `config.yaml` の `web.auth` に追加):

```bash
./kula hash-password
```

## ⚙️ 設定

すべての設定は `config.yaml` にあります。[config.example.yaml](https://github.com/c0m4r/kula/blob/main/config.example.yaml) にはすべてのオプションとデフォルト値が記載されており、[設定リファレンス](https://github.com/c0m4r/kula/blob/main/docs/user/04-configuration.md)で各オプションを説明しています。

## 📚 ドキュメント

完全なドキュメント(英語): [docs](https://github.com/c0m4r/kula/blob/main/docs/README.md)。

## 🔒 プライバシー

Kula は完全にあなたのインフラ内で動作します。クラウド接続や外部 API は不要で、エアギャップ環境でも動作し、外部サーバーにデータを送信せず、広告を表示せず、ユーザー登録も必要ありません。

## 📖 ライセンス

[GNU Affero General Public License v3.0](https://github.com/c0m4r/kula/blob/main/LICENSE)

## 🫶 謝辞・帰属表示

- [Linux®](https://github.com/torvalds/linux) は米国およびその他の国における Linus Torvalds の登録商標です。
- [Chart.js](https://www.chartjs.org/) ライブラリ — ライセンス: [MIT](https://github.com/chartjs/Chart.js/blob/master/LICENSE.md)
- [Inter](https://github.com/rsms/inter) フォント — 作者: Rasmus Andersson、ライセンス: [OFL-1.1](https://openfontlicense.org/)
- [Press Start 2P](https://fonts.google.com/specimen/Press+Start+2P?query=CodeMan38) フォント — 作者: CodeMan38、ライセンス: [OFL-1.1](https://openfontlicense.org/)
