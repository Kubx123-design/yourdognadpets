# Czysty dom, szczęśliwy pies

Responsywna, jednostronicowa strona sprzedażowa polskiego e-booka PDF.

## Struktura projektu

- `index.html` — kompletna strona: polskie treści, responsywne style CSS, JavaScript, animacje i grafika osadzona w HTML jako data URI.
- `netlify.toml` — konfiguracja publikacji statycznej strony.

Projekt nie wymaga Node.js, npm ani procesu kompilacji. Pełny, płatny PDF nie znajduje się w publicznym repozytorium.

## Podgląd lokalny

Otwórz `index.html` bezpośrednio w przeglądarce albo uruchom prosty serwer:

```bash
python -m http.server 8000
```

Otwórz następnie http://localhost:8000.

## Połączenie GitHub z Netlify

1. Zaloguj się do Netlify.
2. Wybierz **Add new site** → **Import an existing project**.
3. Wybierz **GitHub** i zatwierdź dostęp Netlify do repozytorium, jeśli pojawi się prośba o autoryzację.
4. Wybierz repozytorium **Kubx123-design/yourdognadpets**.
5. Ustaw gałąź produkcyjną na `main`.
6. Ustaw katalog publikacji na `.` (katalog główny repozytorium).
7. Polecenie build pozostaw puste — projekt jest gotowym statycznym HTML.
8. Kliknij **Deploy site**.

Ustawienia publikacji są zapisane również w `netlify.toml`. Po połączeniu repozytorium Netlify będzie automatycznie budował i publikował stronę po każdym nowym commicie wypchniętym na `main`. Zmiany zapisane w Codexie zostaną opublikowane po ich commitowaniu i wypchnięciu do tego repozytorium.

## Podłączenie płatności

W pliku `index.html` znajdź:

```js
const CHECKOUT_URL = "";
```

Wklej pomiędzy cudzysłowy prawdziwy adres koszyka/checkoutu z Naffy, Easycart lub innej platformy sprzedażowej. Aktualna strona jest wersją demonstracyjną: nie pobiera płatności i nie wysyła PDF.

Pełny e-book powinien być przechowywany na platformie sprzedażowej i dostarczany kupującemu po opłaceniu zamówienia. Nie dodawaj go do publicznego repozytorium ani katalogu publikowanego przez Netlify.

## Przed rozpoczęciem sprzedaży

Uzupełnij cenę, dane sprzedawcy, kontakt, regulamin, politykę prywatności, informacje konsumenckie oraz faktyczny sposób dostarczenia pliku. Zweryfikuj konfigurację płatności i dostawy testowym zamówieniem w panelu platformy.
