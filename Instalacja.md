# Instalacja

Ta strona przeprowadzi Cię przez **wymagania**, **instalację** i **pierwsze uruchomienie** Steam Idle Booster – zarówno w wersji CLI, jak i GUI.

## Wymagania systemowe

- **System operacyjny**:
  - Windows 10/11,
  - Linux (dystrybucje z Pythonem 3.11+).
- **Oprogramowanie**:
  - Zainstalowany **Steam** z aktywnym kontem.
  - **Python 3.11+** (sprawdź: `python --version` lub `python3 --version`), jeśli korzystasz z wersji uruchamianej z kodu źródłowego.
- **Biblioteki Pythona** (instalowane z `requirements.txt` – tylko dla wersji z kodu):
  - `steam[client]` – klient Steam,
  - `requests`,
  - `PySide6` (GUI, dla Python `3.12.X` zgodnie z `requirements.txt`).

> ⚠️ **Bezpieczeństwo**  
> Plik `config.json` przechowuje login i hasło w **postaci jawnej**. Upewnij się, że katalog z projektem nie jest współdzielony z innymi użytkownikami.

---

## Szybki start - gotowa aplikacja GUI (.exe, Windows)

**Jeśli korzystasz z Windows – to jest rekomendowana metoda.**  
Najprostszym sposobem skorzystania z aplikacji na Windows jest użycie gotowego pliku wykonywalnego **GUI**:

1. Wejdź na stronę [Releases](https://github.com/adamejzak/steam-idle-booster/releases/).
2. Pobierz najnowszy plik `SteamIdleBooster-win.exe`.
3. Utwórz osobny folder, np. `C:\Programy\SteamIdleBooster`, i **przenieś do niego** pobrany plik `.exe`.
   - Aplikacja tworzy w swoim katalogu plik `config.json` oraz katalog `.steam_credentials`, dlatego warto trzymać ją w oddzielnym folderze.
4. Uruchom `SteamIdleBooster-win.exe`:
   - przy pierwszym uruchomieniu zobaczysz kreator wyboru języka i wprowadzenia loginu/hasła,
   - po zakończeniu kreatora przejdziesz do głównego okna GUI i możesz skonfigurować gry.

> Jeśli korzystasz z Windows i nie potrzebujesz wersji CLI ani dostępu do kodu, **nie musisz instalować Pythona** – wystarczy plik `.exe` z Releases.

Jeśli wolisz uruchamiać aplikację z kodu źródłowego (również z GUI) lub korzystasz z Linux/macOS, skorzystaj z sekcji poniżej.

---

## Instalacja z kodu źródłowego

### 1. Sklonuj repozytorium

```bash
git clone https://github.com/adamejzak/steam-idle-booster.git
cd steam-idle-booster
```

### 2. Utwórz i aktywuj wirtualne środowisko

**Windows (PowerShell)**:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

**Linux / macOS (bash)**:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Zainstaluj zależności

```bash
pip install -r requirements.txt
```

Jeśli instalacja `PySide6` nie powiedzie się (np. na Python 3.13+), możesz:

- używać tylko wersji CLI, albo
- zainstalować `PySide6` w kompatybilnej wersji Pythona (np. 3.11–3.12).

---

## Pierwsze uruchomienie – GUI (z kodu źródłowego)

> Zakładamy, że **jednorazowo wykonałeś kroki z sekcji „Instalacja z kodu źródłowego”**, w szczególności `pip install -r requirements.txt`.

1. Przejdź do katalogu projektu.
2. Upewnij się, że środowisko jest aktywne i `PySide6` jest zainstalowane.
3. Uruchom aplikację GUI:

```bash
python gui_main.py
```

4. Po starcie:

   - zobaczysz okno **Steam Idle Booster** z panelem głównym i panelem ustawień,
   - przy pierwszym uruchomieniu pojawi się okno:
     - wybór języka,
     - podanie loginu i hasła,
   - po zakończeniu kreatora przejdziesz do głównego okna.

5. Kliknij **Start**, aby uruchomić idlowanie (po wcześniejszym dodaniu gier w zakładce **Gry**).

---

## Pierwsze uruchomienie – CLI

> Tak jak w przypadku GUI, przed pierwszym użyciem CLI **musisz mieć zainstalowane zależności** (`pip install -r requirements.txt`).

1. Przejdź do katalogu projektu (jeśli jeszcze tam nie jesteś).
2. Upewnij się, że wirtualne środowisko jest aktywne.
3. Uruchom menu CLI:

```bash
python main.py
```

4. W menu:
   - ustaw dane konta (login/hasło),
   - opcjonalnie skonfiguruj `shared_secret`, `api_key`, `steam_id`,
   - dodaj AppID-y gier do listy (max. 33),
   - wybierz opcję startu idlera.

> Na pierwszym uruchomieniu możesz wybrać **język interfejsu**.

---

## Podstawowe komendy

| Cel                         | Komenda                            |
|----------------------------|-------------------------------------|
| Uruchomienie CLI           | `python main.py`                    |
| Uruchomienie GUI           | `python gui_main.py`                |
| Diagnostyka idlera         | `python -m steam_hour.steam_idler` |
| Aktywacja venv (Windows)   | `.venv\Scripts\Activate.ps1`       |
| Aktywacja venv (Linux/mac) | `source .venv/bin/activate`        |

---

## Aktualizacje

Aby zaktualizować projekt do najnowszej wersji:

```bash
git pull
pip install -r requirements.txt
```

GUI może dodatkowo poinformować Cię o dostępnej nowej wersji (komunikat o aktualizacji z odnośnikiem do repozytorium).


