<div align="center">

<img width="128" alt="Kula" src="https://kula.ovh/kula.svg" />

# K U L A

**Lekkie, samowystarczalne narzędzie do monitorowania serwerów Linux®.**

[🌏 Strona](https://kula.ovh) | [👀 Demo](https://demo.kula.ovh/) | [🐋 Docker Hub](https://hub.docker.com/r/c0m4r/kula) | [📦 Wydania](https://github.com/c0m4r/kula/releases)

Zero zależności. Bez zewnętrznych baz danych. Jeden plik binarny. Wgraj i uruchom.

<img src="https://kula.ovh/dark.png" alt="Kula" />

</div>

## 📦 Co robi Kula

Kula co sekundę odczytuje metryki systemu bezpośrednio z `/proc` i `/sys`, zapisuje je we
wbudowanym, warstwowym silniku przechowywania opartym na buforze pierścieniowym i udostępnia
je przez panel WWW na żywo, interfejs terminalowy (TUI) oraz endpoint Prometheusa.

| Metryka | Co jest zbierane |
|---------|------------------|
| **CPU** | Całkowite użycie (user, system, iowait, irq, softirq, steal) + liczba rdzeni |
| **GPU** | Obciążenie, pobór mocy, VRAM |
| **Obciążenie** | Średnie 1 / 5 / 15 min, zadania uruchomione i wszystkie |
| **Pamięć** | Całkowita, wolna, dostępna, użyta, bufory, cache, shmem |
| **Swap** | Całkowity, wolny, użyty |
| **Sieć** | Przepustowość na interfejs, pakiety/s, błędy, odrzucenia; statystyki TCP; gniazda |
| **Dyski** | I/O na urządzenie (bajty/s, IOPS); zajętość systemów plików |
| **System** | Czas pracy, entropia, synchronizacja zegara, nazwa hosta, liczba zalogowanych użytkowników |
| **Procesy** | Liczba procesów działających, uśpionych, zablokowanych, zombie |
| **Kula** | Własne zużycie CPU, pamięci RSS i deskryptorów plików |
| **Temperatury** | CPU, GPU i dysków |
| **Bateria** | Stan zasilania i baterii |
| **Kontenery** | Docker, podman, cgroups |
| **Aplikacje** | PostgreSQL, MySQL/MariaDB, nginx, apache2 |
| **Własne metryki** | Monitoruj cokolwiek za pomocą własnych metryk |

### Najważniejsze funkcje

- **Panel WWW** — wykresy na żywo, przewijanie i przybliżanie historii, pasma Min–Max, tryby
  Focus i TV, układ kart do zmiany, strona z informacjami o sprzęcie, 26 języków.
- **Interfejs terminalowy (TUI)** — szybki podgląd przez SSH, z wykresami zapisanej historii.
- **Warstwowe przechowywanie** — pliki o stałym rozmiarze przechowują próbki 1-sekundowe oraz
  agregaty 1- i 5-minutowe. Żadnej bazy danych do utrzymania.
- **Monitorowanie aplikacji** — nginx, Apache2, PostgreSQL, MySQL/MariaDB, kontenery oraz
  własne metryki.
- **Eksporter Prometheusa** — podłącz Kulę do istniejącego stosu monitorującego.
- **Asystent AI** — opcjonalny czat o metrykach, oparty na lokalnym modelu Ollama.
- **Uwierzytelnianie** — opcjonalne logowanie (Argon2id), wielu użytkowników.
- **Kopie zapasowe** — zaplanowane migawki danych.
- **Bezpieczna domyślnie** — restrykcyjne nagłówki, ochrona CSRF, limity żądań, ochrona przed
  DNS rebinding oraz piaskownica Landlock ograniczająca dostęp do plików i sieci.

## ⚙️ Jak to działa

```
    ╭──────────────────────────────────────────────╮
    │                 Jądro Linuksa                │
    │      /proc/stat  /proc/meminfo  /sys/...     │
    ╰───────────────────────┬──────────────────────╯
                            │ Odczyt co 1 s
                            ▼
    ╭──────────────────────────────────────────────╮
    │                   Kolektory                  │
    ╰───────────────────────┬──────────────────────╯
                            │ Dane na żywo
         ╭──────────────────┼─────────────────────╮
         ▼                  ▼                     ▼
╭─────────────────╮  ╭────────────────╮  ╭─────────────────╮
│  Magazyn danych │  │   Serwer WWW   │  │       TUI       │
╰───┬─────────────╯  ╰──────┬─────────╯  ╰─────────────────╯
    ▼                       ▼
╭──────────┬──────────┬──────────╮   ╭───────────────╮
│  Tier 0  │  Tier 1  │  Tier 2  │   │   Panel WWW   │
│   1 s    │  1 min   │  5 min   │   ╰───────────────╯
╰──────────┴──────────┴──────────╯
```

Kula zapisuje metryki do plików binarnych o stałym rozmiarze, działających jak bufor
pierścieniowy: gdy plik się zapełni, nowe dane nadpisują najstarsze. Starsze dane są
uśredniane w kolejnych warstwach:

- **Tier 0** — surowe próbki co 1 sekundę
- **Tier 1** — agregaty 1-minutowe
- **Tier 2** — agregaty 5-minutowe

## 💾 Instalacja

Kula to jeden plik binarny bez zależności: wgraj go na serwer i uruchom. Paczki są dostępne
dla architektur **amd64**, **arm64** i **riscv64**.

Dostępne metody instalacji:

- instalator z przewodnikiem,
- samodzielny plik binarny (archiwum tar.gz),
- Docker,
- paczka `.deb` (Debian / Ubuntu),
- paczka `.rpm` (RHEL / Fedora / CentOS / Rocky / Alma),
- AUR (Arch Linux / Manjaro),
- Snap,
- kompilacja ze źródeł (wymaga Go).

Aktualne polecenia i sumy kontrolne znajdziesz w
[README](https://github.com/c0m4r/kula#-installation) oraz w
[dokumentacji instalacji](https://github.com/c0m4r/kula/blob/main/docs/user/02-installation.md).
Pliki do pobrania: [Releases](https://github.com/c0m4r/kula/releases).

> Nigdy nie wklejaj bezmyślnie poleceń do terminala. Nawet sprawdzenie sumy kontrolnej nie
> zastąpi przejrzenia kodu.

## 💻 Użycie

Uruchomienie Kuli:

```bash
./kula
```

Panel będzie dostępny pod adresem: http://localhost:27960

Port i adres nasłuchu można zmienić w `config.yaml` lub przez zmienne środowiskowe
`KULA_LISTEN` i `KULA_PORT`.

Interfejs terminalowy:

```bash
./kula tui
```

Wygenerowanie skrótu hasła do opcjonalnego logowania (wynik wklej do `config.yaml` w sekcji
`web.auth`):

```bash
./kula hash-password
```

## ⚙️ Konfiguracja

Wszystkie ustawienia znajdują się w `config.yaml`. Plik
[config.example.yaml](https://github.com/c0m4r/kula/blob/main/config.example.yaml) zawiera
każdą opcję z wartością domyślną, a
[opis konfiguracji](https://github.com/c0m4r/kula/blob/main/docs/user/04-configuration.md)
wyjaśnia każdą z nich.

## 📚 Dokumentacja

Pełna dokumentacja (w języku angielskim):
[docs](https://github.com/c0m4r/kula/blob/main/docs/README.md).

## 🔒 Prywatność

Kula działa w całości na Twojej infrastrukturze. Nie wymaga połączenia z chmurą ani usług
zewnętrznych, działa w sieciach odizolowanych, nigdy nie wysyła danych na zewnętrzne serwery,
nie wyświetla reklam i nie wymaga rejestracji.

## 📖 Licencja

[GNU Affero General Public License v3.0](https://github.com/c0m4r/kula/blob/main/LICENSE)

## 🫶 Podziękowania i atrybucje

- [Linux®](https://github.com/torvalds/linux) jest zastrzeżonym znakiem towarowym Linusa Torvaldsa w USA i innych krajach.
- Biblioteka [Chart.js](https://www.chartjs.org/) na licencji [MIT](https://github.com/chartjs/Chart.js/blob/master/LICENSE.md)
- Czcionka [Inter](https://github.com/rsms/inter) autorstwa Rasmusa Anderssona, na licencji [OFL-1.1](https://openfontlicense.org/)
- Czcionka [Press Start 2P](https://fonts.google.com/specimen/Press+Start+2P?query=CodeMan38) autorstwa CodeMan38, na licencji [OFL-1.1](https://openfontlicense.org/)
