<div align="center">

<img width="128" alt="Kula" src="https://kula.ovh/kula.svg" />

# K U L A

**가볍고 독립적인 Linux® 서버 모니터링 도구.**

[🌏 웹사이트](https://kula.ovh) | [👀 데모](https://demo.kula.ovh/) | [🐋 Docker Hub](https://hub.docker.com/r/c0m4r/kula) | [📦 릴리스](https://github.com/c0m4r/kula/releases)

의존성 없음. 외부 데이터베이스 없음. 단일 바이너리. 배포하고 바로 실행하세요.

<img src="https://kula.ovh/dark.png" alt="Kula" />

</div>

## 📦 기능

Kula는 매초 `/proc`와 `/sys`에서 시스템 메트릭을 직접 읽어, 내장된 계층형 링 버퍼 저장
엔진에 저장하고, 실시간 웹 대시보드, 터미널 UI(TUI), Prometheus 엔드포인트로 제공합니다.

| 메트릭 | 수집 항목 |
|--------|-----------|
| **CPU** | 전체 사용률(user, system, iowait, irq, softirq, steal) + 코어 수 |
| **GPU** | 부하, 전력 소비, VRAM |
| **부하** | 1 / 5 / 15분 평균, 실행 중 및 전체 작업 수 |
| **메모리** | 전체, 여유, 사용 가능, 사용 중, 버퍼, 캐시, shmem |
| **스왑** | 전체, 여유, 사용 중 |
| **네트워크** | 인터페이스별 처리량, 초당 패킷, 오류, 드롭; TCP 통계; 소켓 |
| **디스크** | 장치별 I/O(초당 바이트, IOPS); 파일 시스템 사용량 |
| **시스템** | 가동 시간, 엔트로피, 시계 동기화, 호스트 이름, 로그인 사용자 수 |
| **프로세스** | 실행, 대기, 차단, 좀비 프로세스 수 |
| **Kula 자체** | Kula의 CPU, RSS 메모리, 열린 파일 디스크립터 |
| **온도** | CPU, GPU, 디스크 온도 |
| **배터리** | 전원 공급 장치 / 배터리 상태 |
| **컨테이너** | Docker, podman, cgroups |
| **애플리케이션** | PostgreSQL, MySQL/MariaDB, nginx, apache2 |
| **사용자 정의** | 사용자 정의 메트릭으로 무엇이든 모니터링 |

### 주요 기능

- **웹 대시보드** — 실시간 차트, 기록 이동 및 확대/축소, Min–Max 밴드, Focus 및 TV 모드,
  재배치 가능한 카드, 하드웨어 정보 페이지, 26개 언어 지원.
- **터미널 UI** — SSH를 통한 빠른 실시간 조회, 저장된 기록 차트 포함.
- **계층형 저장소** — 고정 크기 링 버퍼 파일에 1초 원본 샘플과 1분·5분 집계를 보관합니다.
  별도로 운영할 데이터베이스가 없습니다.
- **애플리케이션 모니터링** — nginx, Apache2, PostgreSQL, MySQL/MariaDB, 컨테이너 및
  사용자 정의 메트릭.
- **Prometheus 익스포터** — 기존 관측성 스택에서 Kula를 수집할 수 있습니다.
- **AI 어시스턴트** — 로컬 Ollama 모델 기반의 선택적 메트릭 채팅.
- **인증** — 선택적 Argon2id 로그인, 다중 사용자 지원.
- **백업** — 저장 데이터의 예약 스냅샷.
- **기본적으로 안전** — 엄격한 헤더, CSRF 보호, 요청 속도 제한, DNS 리바인딩 방지, 파일 및
  네트워크 접근을 제한하는 Landlock 샌드박스.

## ⚙️ 작동 방식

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

Kula는 메트릭을 링 버퍼처럼 동작하는 고정 크기 바이너리 파일에 기록합니다. 파일이 가득 차면
새 데이터가 가장 오래된 데이터를 덮어씁니다. 오래된 데이터는 다음 계층에서 집계됩니다.

- **Tier 0** — 1초 단위 원본 샘플
- **Tier 1** — 1분 단위 집계
- **Tier 2** — 5분 단위 집계

## 💾 설치

Kula는 의존성이 없는 단일 바이너리입니다. 서버에 업로드하고 실행하기만 하면 됩니다.
**amd64**, **arm64**, **riscv64** 아키텍처용 패키지가 제공됩니다.

설치 방법:

- 대화형 설치 프로그램
- 독립 실행형 바이너리(tar.gz 아카이브)
- Docker
- `.deb` 패키지(Debian / Ubuntu)
- `.rpm` 패키지(RHEL / Fedora / CentOS / Rocky / Alma)
- AUR(Arch Linux / Manjaro)
- Snap
- 소스에서 빌드(Go 필요)

최신 명령어와 체크섬은 [README](https://github.com/c0m4r/kula#-installation)와
[설치 문서](https://github.com/c0m4r/kula/blob/main/docs/user/02-installation.md)를
참고하세요. 다운로드: [Releases](https://github.com/c0m4r/kula/releases).

> 명령어를 생각 없이 터미널에 붙여 넣지 마세요. 체크섬 확인도 코드 검토를 대신할 수는
> 없습니다.

## 💻 사용법

Kula 실행:

```bash
./kula
```

대시보드 주소: http://localhost:27960

포트와 수신 주소는 `config.yaml` 또는 환경 변수 `KULA_LISTEN`, `KULA_PORT`로 변경할 수
있습니다.

터미널 UI:

```bash
./kula tui
```

선택적 로그인을 위한 비밀번호 해시 생성(출력 결과를 `config.yaml`의 `web.auth` 아래에
추가):

```bash
./kula hash-password
```

## ⚙️ 설정

모든 설정은 `config.yaml`에 있습니다.
[config.example.yaml](https://github.com/c0m4r/kula/blob/main/config.example.yaml)에는
모든 옵션과 기본값이 나와 있으며,
[설정 레퍼런스](https://github.com/c0m4r/kula/blob/main/docs/user/04-configuration.md)에서
각 옵션을 자세히 설명합니다.

## 📚 문서

전체 문서(영어): [docs](https://github.com/c0m4r/kula/blob/main/docs/README.md).

## 🔒 개인정보 보호

Kula는 전적으로 사용자의 인프라 안에서 동작합니다. 클라우드 연결이나 외부 API가 필요 없고,
폐쇄망에서도 작동하며, 외부 서버로 데이터를 보내지 않고, 광고를 표시하지 않으며, 회원 가입도
필요 없습니다.

## 📖 라이선스

[GNU Affero General Public License v3.0](https://github.com/c0m4r/kula/blob/main/LICENSE)

## 🫶 감사의 말 및 저작자 표시

- [Linux®](https://github.com/torvalds/linux)는 미국 및 기타 국가에서 Linus Torvalds의 등록 상표입니다.
- [Chart.js](https://www.chartjs.org/) 라이브러리 — 라이선스: [MIT](https://github.com/chartjs/Chart.js/blob/master/LICENSE.md)
- [Inter](https://github.com/rsms/inter) 글꼴 — 제작: Rasmus Andersson, 라이선스: [OFL-1.1](https://openfontlicense.org/)
- [Press Start 2P](https://fonts.google.com/specimen/Press+Start+2P?query=CodeMan38) 글꼴 — 제작: CodeMan38, 라이선스: [OFL-1.1](https://openfontlicense.org/)
