# Trening 2027

Aplikacja webowa (PWA) na iPhone'a: plan treningowy z edycją, dziennik serii, waga i jadłospis.
Działa offline, dane zostają w telefonie.

## Pliki

| Plik | Do czego |
|---|---|
| `index.html` | cała aplikacja — układ, logika, dane |
| `manifest.json` | nazwa, ikony, tryb pełnoekranowy |
| `sw.js` | service worker — działanie bez internetu |
| `icon-180.png` | ikona na ekranie głównym iOS |
| `icon-192.png`, `icon-512.png` | ikony dla manifestu |

Wszystkie pliki muszą leżeć w **jednym katalogu**.

## Instalacja przez GitHub Pages

PWA wymaga HTTPS, więc pliku nie da się po prostu otworzyć z dysku iPhone'a.
GitHub Pages jest darmowy i wystarczający.

1. Załóż nowe repozytorium na GitHubie, np. `trening`. Może być publiczne lub prywatne
   (przy prywatnym Pages wymaga płatnego planu — na start wybierz publiczne).
2. Wgraj wszystkie pliki do głównego katalogu repozytorium
   (*Add file → Upload files*, przeciągnij komplet, *Commit changes*).
3. Wejdź w *Settings → Pages*. W sekcji **Build and deployment** ustaw
   *Source: Deploy from a branch*, *Branch: main*, folder `/ (root)`. Zapisz.
4. Po 1-2 minutach adres pojawi się na tej samej stronie:
   `https://TWOJA-NAZWA.github.io/trening/`

## Dodanie do ekranu głównego iPhone'a

1. Otwórz ten adres **w Safari** (nie w Chrome — na iOS tylko Safari potrafi zainstalować PWA).
2. Przycisk *Udostępnij* (kwadrat ze strzałką) → **Dodaj do ekranu początkowego**.
3. Uruchom z ikony. Aplikacja startuje bez paska adresu i działa bez internetu.

## Aktualizacja

Wgraj zmieniony plik do repozytorium i podnieś numer wersji w pierwszej linii `sw.js`
(`trening-v1` → `trening-v2`). Bez tego iPhone będzie serwował starą wersję z pamięci podręcznej.

## Dane i kopia zapasowa

Dane leżą w pamięci przeglądarki tego jednego telefonu. Nie synchronizują się i **znikną, jeśli
usuniesz aplikację z ekranu głównego lub wyczyścisz dane Safari**.

Zakładka *Plan → Kopia danych* pozwala zapisać wszystko do pliku JSON i wczytać z powrotem.
Warto to robić raz w miesiącu.

## Co jest w środku

- **Dziś** — podpowiada następny trening (naprzemiennie A i B), licznik treningów i aktualna waga.
- **Plan** — edycja ćwiczeń: nazwa, serie, powtórzenia, przerwa, wskazówka techniczna.
  Dodawanie, usuwanie, zmiana kolejności. Przycisk przywrócenia planu domyślnego.
- **Dziennik** — historia sesji z objętością (ciężar × powtórzenia); dotknięcie rozwija szczegóły.
- **Waga** — pomiary z obwodem pasa, wykres i odległość od celu.
- **Dieta** — dzień wzorcowy, rotacja kolacji, zasady.

W trakcie treningu aplikacja pokazuje przy każdym ćwiczeniu wynik z poprzedniego razu
i podpowiada ciężar. Po zatwierdzeniu serii sama startuje odliczanie przerwy.
