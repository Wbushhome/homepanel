# Centrum Aplikacji — instrukcja

Launcher z ekranem logowania do uruchamiania aplikacji:
- Refundacje
- Porównywarka
- Druk Rezerwacji

---

## 🔑 Domyślne dane logowania

| Pole   | Wartość    |
|--------|------------|
| Login  | `admin`    |
| Hasło  | `admin123` |

> ⚠️ **Zmień je natychmiast po wdrożeniu!** Instrukcja poniżej.

---

## ✏️ Jak zmienić login i hasło

### Krok 1 — wygeneruj hash nowego hasła

1. Otwórz swoją stronę z launcherem w przeglądarce (np. `https://wbushhome.github.io/twoj-launcher/`).
2. Naciśnij **F12** (lub kliknij prawym → "Zbadaj"), żeby otworzyć **narzędzia deweloperskie**.
3. Przejdź do zakładki **Console** (Konsola).
4. Wpisz polecenie i wciśnij Enter:

   ```js
   await sha256('moje_nowe_haslo')
   ```

   Zamień `moje_nowe_haslo` na hasło, które chcesz ustawić.

5. W konsoli pojawi się długi ciąg znaków, np.:

   ```
   '5e884898da28047151d0e56f8dc6292773603d0d6aabbdd62a11ef721d1542d8'
   ```

6. **Skopiuj ten ciąg** (bez cudzysłowów).

### Krok 2 — podmień hash w pliku `index.html`

1. Otwórz plik `index.html` w dowolnym edytorze (Notatnik, VS Code, edytor GitHuba).
2. Znajdź sekcję **KONFIGURACJA LOGOWANIA** (na dole pliku, w tagu `<script>`).
3. Zobaczysz dwie linijki:

   ```js
   const USERNAME = "admin";
   const PASSWORD_HASH = "240be518fabd2724ddb6f04eeb1da5967448d7e831c08c8fa822809f74c720a9";
   ```

4. **Zmień login** — wpisz swój zamiast `admin`:
   ```js
   const USERNAME = "kowalski";
   ```

5. **Wklej skopiowany hash** w miejsce starego (zachowaj cudzysłowy):
   ```js
   const PASSWORD_HASH = "5e884898da28047151d0e56f8dc6292773603d0d6aabbdd62a11ef721d1542d8";
   ```

6. **Zapisz plik** i wgraj nową wersję na GitHub.

### Krok 3 — sprawdź

Odśwież stronę i zaloguj się nowymi danymi. Stare hasło już nie działa. ✅

---

## 🚀 Jak wgrać na GitHub Pages

### Jeśli to nowe repozytorium:

1. Wejdź na [github.com](https://github.com) i utwórz nowe repozytorium (np. `launcher`).
2. Wgraj plik `index.html` do repozytorium (przycisk **Add file → Upload files**).
3. Wejdź w **Settings → Pages**.
4. W sekcji **Source** wybierz **Deploy from a branch**, gałąź `main`, folder `/ (root)`.
5. Kliknij **Save**.
6. Po chwili strona będzie dostępna pod adresem:
   ```
   https://twoj-login.github.io/launcher/
   ```

### Jeśli aktualizujesz istniejący launcher:

Po prostu podmień plik `index.html` w repozytorium. GitHub Pages zaktualizuje stronę w ciągu 1–2 minut.

---

## 📱 Działanie na urządzeniach

Launcher jest w pełni responsywny:
- **Desktop / tablet poziomo** — 3 kafelki w rzędzie
- **Telefon / tablet pionowo** — 1 kafelek w rzędzie
- **iOS / Android** — można dodać do ekranu głównego jako aplikację (Chrome → trzy kropki → "Dodaj do ekranu głównego")

---

## ➕ Jak dodać kolejną aplikację

1. Otwórz `index.html`.
2. Znajdź sekcję `<div class="tiles">` (znajduje się tam już 3 kafelki — szukaj `<a class="tile ...">`).
3. Skopiuj cały blok jednego kafelka, np. tego z klasą `t-amber`.
4. Wklej go po ostatnim kafelku.
5. Zmień:
   - **`href="..."`** — adres nowej aplikacji
   - **`class="tile t-amber ..."`** — wybierz kolor: `t-amber`, `t-blue` lub `t-violet` (lub dodaj własny w sekcji CSS `.tile.t-...`)
   - **`<h3 class="tile-name">...</h3>`** — nazwę aplikacji
   - **`<p class="tile-desc">...</p>`** — opis aplikacji
   - **`Aplikacja · 0X`** — numer kolejny
   - **`<svg>...</svg>`** wewnątrz `tile-icon` — ikonę (możesz wziąć z [lucide.dev](https://lucide.dev) lub [heroicons.com](https://heroicons.com))

---

## ⚠️ Ważne — o bezpieczeństwie

Logowanie po stronie przeglądarki **nie jest prawdziwym zabezpieczeniem**:

1. Hash hasła jest widoczny w kodzie źródłowym strony — można go wydobyć i próbować łamać siłowo. **Używaj długich, unikalnych haseł** (min. 16 znaków, mieszanka liter, cyfr i znaków specjalnych).
2. Aplikacje docelowe (`/refundacjetest/`, `/por/`, `/druk/`) są publicznie dostępne — kto zna ich URL-e, otworzy je z pominięciem launchera.

**Jeśli aplikacje zawierają wrażliwe dane** (np. dane klientów, ceny zakupowe), rozważ:

- **Cloudflare Pages + Cloudflare Access** — darmowe dla małych zespołów (do 50 osób), prawdziwe logowanie na poziomie sieci
- **Netlify** z opcją Password Protection (płatny plan, ale prosty)
- **Vercel** z opcją Password Protection (płatny plan)
- Przeniesienie wszystkich aplikacji do **prywatnego repo** + hosting z autoryzacją

---

## 📂 Pliki w projekcie

| Plik         | Opis                                |
|--------------|-------------------------------------|
| `index.html` | Cały launcher (HTML + CSS + JS)     |
| `README.md`  | Ten plik z instrukcją               |

To wszystko — wystarczą te dwa pliki. Brak zależności, brak instalacji.
