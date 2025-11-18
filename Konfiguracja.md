# Opis

Ta strona opisuje **konfigurację Steam Idle Booster**:

- przez **CLI (menu tekstowe)**,
- przez **GUI**,
- bezpośrednio w pliku `config.json` oraz powiązanych plikach.

---

## Lokalizacja plików konfiguracyjnych

Niezależnie od tego, czy używasz wersji **.exe na Windows**, czy uruchamiasz aplikację przez Pythona, konfiguracja przechowywana jest lokalnie obok programu.

Domyślnie projekt korzysta z następujących plików:

| Plik / katalog                        | Opis                                                                 |
|---------------------------------------|----------------------------------------------------------------------|
| `config.json`                         | Główna konfiguracja aplikacji (konto, lista gier, język).           |
| `config.example.json`                 | Przykładowa konfiguracja z komentarzami / strukturą pól.            |                       |

W zależności od sposobu uruchomienia:

- przy użyciu **`SteamIdleBooster-win.exe` (Windows)** – `config.json` znajdująe się w **tym samym folderze**, w którym leży plik `.exe`,
- przy uruchamianiu z kodu (`python main.py` / `python gui_main.py`) – pliki tworzone są w katalogu, z którego uruchamiasz skrypt.

Jeśli `config.json` nie istnieje, zostaje utworzony automatycznie z domyślnymi wartościami.

---

## Struktura pliku `config.json`

Przykładowa struktura (uproszczona):

```json
{
  "account": {
    "username": "twoj_login",
    "password": "twoje_haslo",
    "shared_secret": "BASE64_TUTAJ_LUB_NIC",
    "api_key": "STEAM_WEB_API_KEY_LUB_NIC",
    "steam_id": "STEAMID64_LUB_NIC"
  },
  "games": [730, 570, 440],
  "language": "pl"
}
```

### Sekcja `account`

| Klucz           | Typ          | Opis                                                                                     |
|-----------------|-------------|------------------------------------------------------------------------------------------|
| `username`      | string      | Login do konta Steam.                                                                    |
| `password`      | string      | Hasło do konta Steam (przechowywane w postaci jawnej).                                   |
| `shared_secret` | string\|null | Opcjonalny `shared_secret` z mobilnego Guard, do generowania kodów 2FA.             |
| `api_key`       | string\|null | Klucz API do `https://steamcommunity.com/dev/apikey` – używany do pobierania gier. |
| `steam_id`      | string\|null | Identyfikator konta Steam w formacie SteamID64.                                      |

### Pola główne

| Klucz      | Typ      | Opis                                                                                               |
|------------|----------|----------------------------------------------------------------------------------------------------|
| `games`    | int[]    | Lista AppID-ów gier do idlowania (unikalne, dodatnie, max. 33).                                    |
| `language` | string   | Kod języka interfejsu, np. `"pl"` lub `"en"`.                                                      |

Walidacja w `AppConfig.validate()` sprawdza m.in., czy:

- ustawiono `username` i `password`,
- lista `games` nie jest pusta.

---

## Konfiguracja w CLI

Po uruchomieniu:

```bash
python main.py
```

zobaczysz **menu główne**. Kluczowe opcje:

1. **Konfiguracja konta** – konfiguracja danych logowania:
   - podgląd aktualnej konfiguracji,
   - zmiana loginu,
   - zmiana hasła (ukryty input),
   - ustawienie / usunięcie `shared_secret`,
   - konfiguracja `api_key` i `steam_id`,
   - reset całej konfiguracji (powrót do domyślnej).
2. **Konfiguracja gier** – zarządzanie listą AppID-ów:
   - wyświetlenie listy (`games.option.list`),
   - dodanie AppID (z walidacją, czy jest dodatni i nie powtarza się),
   - usunięcie wybranego AppID,
   - wyczyszczenie całej listy,
   - **dodanie gier z biblioteki Steam**:
     - wymaga ustawionego `api_key`,
     - jeśli `steam_id` nie jest ustawione, aplikacja zapyta o „vanity URL” i spróbuje go rozwiązać,
     - pokaże siatkę gier do wyboru, gdzie możesz wskazać wiele pozycji naraz.
3. **Wybór języka**:
   - lista obsługiwanych języków (np. PL/EN),
   - wybór języka przez numer,
   - zapis wyboru w `config.json`.
4. **Uruchom** – start idlera:
   - sprawdzane są wymagane pola (login, hasło, lista gier),
   - uruchamiany jest `SteamIdler`, który loguje się do Steam i zgłasza gry jako uruchomione.

---

## Konfiguracja w GUI

Zobaczysz okno z dwiema głównymi sekcjami:

- **Panel główny** – status konta, status gier, licznik sesji, logi.
- **Panel ustawień** – zakładki **Account** i **Games**.

### Zakładka „Konto”

Pola podzielone są na dwie grupy:

- **Dane wymagane**:
  - **Login** – login do konta Steam.
  - **Hasło** – hasło (pole typu Password).
  - **Język** – lista rozwijana z dostępnymi językami.

- **Dane opcjonalne**:
  - **Steam Web API Key** – klucz API do pobierania biblioteki gier.
  - **SteamID64** – ID Twojego konta.
  - **Shared secret** – klucz do generowania kodów 2FA.


### Zakładka „Gry”

- Lista aktualnie skonfigurowanych AppID-ów (maksymalnie 33).
- Pole do ręcznego wpisania AppID i przycisk **Add**.
- Przyciski:
  - **Usuń** – usuwa zaznaczone AppID-y,
  - **Wyczyść** – czyści całą listę,
  - **Dodaj z biblioteki Steam** – otwiera okno importu gier z biblioteki Steam:
    - wymaga ustawionego `api_key`,
    - opcjonalnie rozwiązuje „vanity URL” do `steam_id`,
    - pozwala zaznaczyć wiele gier z listy i dodać je do konfiguracji.



## Dodatkowe wskazówki

- **AppID-y gier** możesz podejrzeć w adresie URL sklepu, np.  
  `https://store.steampowered.com/app/730` ⇒ `730`.
- W razie wątpliwości użyj `config.example.json` jako wzoru struktury konfiguracji.


