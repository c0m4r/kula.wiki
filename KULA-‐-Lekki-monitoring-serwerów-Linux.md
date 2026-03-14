# K U L A

**Samowystarczalny system monitorowania serwerów Linux®.**

[🌏 Strona domowa](https://kula.ovh/?lang=pl) | [👀 Demo](https://demo.kula.ovh/) | [🐋 Docker Hub](https://hub.docker.com/r/c0m4r/kula)

Zero zależności. Bez zewnętrznych baz danych. Wszystko w jednym pliku. Wrzucasz i odpalasz.

---

## 📦 Jak to działa?

Kula zbiera metryki systemowe co sekundę, czytając dane bezpośrednio z `/proc` oraz `/sys`. Przechowuje je we wbudowanym, warstwowym silniku pamięci typu "ring-buffer" i udostępnia je poprzez panel WWW w czasie rzeczywistym oraz interfejs terminalowy (TUI).

| Metryka | Co jest zbierane |
| :--- | :--- |
| **CPU** | Całkowite użycie (user, system, iowait, irq, softirq, steal) + liczba rdzeni |
| **Load** | Średnie obciążenie z 1 / 5 / 15 min, liczba zadań aktywnych i całkowitych |
| **Pamięć** | Całkowita, wolna, dostępna, użyta, bufory, cache, shmem |
| **Swap** | Całkowity, wolny, użyty |
| **Sieć** | Przepustowość na interfejs (Mbps), pakiety/s, błędy, odrzucenia; błędy TCP/s, resety/s, nawiązane połączenia; liczba socketów |
| **Dyski** | I/O na urządzenie (odczyt/zapis bajtów/s, IOPS); użycie systemów plików |
| **System** | Uptime, entropia, synchronizacja czasu, hostname, liczba zalogowanych użytkowników |
| **Procesy** | Liczba procesów: uruchomione, uśpione, zablokowane, zombie |
| **Self** | Użycie CPU przez Kulę, pamięć RSS, liczba otwartych deskryptorów plików |
| **Temperatura** | Temperatury procesora (CPU) i dysków |

---

## 🪩 Jak to działa?

### Archiwum (Storage Engine)

Samonadpisujące się archiwum z przewidywalnym zużyciem dysku. Sampling 1s, 1m i 5m - odpalasz i zapominasz.

Dane są zapisywane w **wstępnie alokowanych plikach ring-buffer** dla każdej warstwy. Każdy plik ma stały maksymalny rozmiar — gdy się zapełni, nowe dane nadpisują najstarsze wpisy. Zapewnia to przewidywalne, ograniczone zużycie dysku bez potrzeby ręcznego czyszczenia logów.

- **Warstwa 1 (Tier 1)** — Surowe próbki 1-sekundowe (domyślnie 250 MB)
- **Warstwa 2 (Tier 2)** — Agregacja minutowa (Średnia/Min/Max) (domyślnie 150 MB)
- **Warstwa 3 (Tier 3)** — Agregacja 5-minutowa (Średnia/Min/Max) (domyślnie 50 MB)

### Serwer HTTP

Serwer HTTP na backendzie udostępnia API REST oraz endpoint WebSocket do strumieniowania danych na żywo. Autentykacja jest opcjonalna — po włączeniu używa hashowania Argon2id z solą oraz sesyjnych plików cookie. Warto podkreślić, że Kula w pełni szanuje Twoją prywatność: działa w sieciach zamkniętych i nie wykonuje żadnych połączeń do zewnętrznych usług.

### Panel kontrolny (Dashboard)

Wykresy w czasie rzeczywistym (po WebSockecie) z Chart.js. Interaktywny zoom, tryb skupienia oraz motywy jasny/ciemny.

Frontend to jednostronicowa aplikacja (SPA) osadzona bezpośrednio w pliku binarnym. Zbudowana w oparciu o Chart.js z customowymi wskaźnikami SVG. Łączy się przez WebSocket, aby aktualizować dane na żywo, a w przypadku dłuższych zakresów czasu korzysta z API historycznego. Funkcje obejmują:

- Interaktywny zoom (automatycznie pauzuje strumień na żywo)
- Tryb skupienia (Focus mode) do wyświetlania tylko wybranych wykresów
- Konfigurowalne granice osi Y (limity ręczne lub autodetekcja)
- Selektory dla konkretnych urządzeń sieciowych, dyskowych i czujników temperatury
- Przełącznik układu: siatka vs czytelna lista pionowa
- System alertów (brak synchronizacji czasu, niska entropia, przeciążenie systemu)
- Nowoczesna estetyka z obsługą motywów jasnego i ciemnego

---

## 💾 Instalacja

Kula została zaprojektowana tak, aby wszystko mieć wbudowane w jednym pliku. Możesz po prostu wgrać ją na serwer i nie martwić się o instalowanie czegokolwiek innego — nie ma żadnych zewnętrznych zależności.

Poza panelem WWW, Kula oferuje także interaktywny interfejs terminalowy (TUI) do szybkiego podglądu stanu systemu bez.

```bash
sh -c "$(curl -fsSL https://raw.githubusercontent.com/c0m4r/kula/refs/heads/main/addons/install.sh)"
```

---

## ⚙️ Konfiguracja

Wszystkie ustawienia znajdują się w pliku `config.yaml`. Opis konfiguracji znajdziesz w pliku [config.example.yaml](config.example.yaml).

---

## 🔒 Prywatność

Nie chcę dostać kociej mordy, dlatego Kula serio szanuje Twoją prywatność. Działa offline i nie wykonuje żadnych połączeń z usługami zewnętrznymi.

---

## 📖 Licencja

Za darmo to uczciwa cena. Kula jest i pozostanie darmowa.

[GNU Affero General Public License v3.0](LICENSE)

---

## 🫶 Podziękowania i atrybucja

- [Linux®](https://github.com/torvalds/linux) jest zastrzeżonym znakiem towarowym Linusa Torvaldsa.
- Biblioteka [Chart.js](https://www.chartjs.org/) na licencji MIT.
- Czcionka [Inter](https://github.com/rsms/inter) autorstwa Rasmusa Anderssona na licencji OFL-1.1.
- Czcionka [Press Start 2P](https://fonts.google.com/specimen/Press+Start+2P?query=CodeMan38) autorstwa CodeMan38 na licencji OFL-1.1.
