# Czysty dom, szczęśliwy pies

Responsywna, jednostronicowa strona sprzedażowa polskiego e-booka PDF.

## Uruchomienie lokalne
Otwórz `index.html` w przeglądarce. Projekt nie wymaga instalacji zależności ani procesu budowania.

## Publikacja w Netlify
1. Zaimportuj repozytorium `Kubx123-design/yourdognadpets` do Netlify.
2. Wybierz gałąź `main`.
3. Polecenie build pozostaw puste.
4. Katalog publikacji ustaw na `.`.
5. Konfiguracja znajduje się w `netlify.toml`.

## Konfiguracja przed uruchomieniem sprzedaży
W `index.html` znajdź stałą:
`const CHECKOUT_URL = "";`
Wklej tam rzeczywisty link do strony płatności platformy, która po opłaceniu zamówienia dostarczy PDF. Przycisk pozostaje demonstracyjny, dopóki link nie zostanie ustawiony.

Uzupełnij:
- cenę w sekcji oferty;
- dane sprzedawcy i adres kontaktowy;
- regulamin, politykę prywatności i informacje konsumenckie;
- rzeczywisty sposób dostawy pliku i warunki sprzedaży treści cyfrowych.

Nie umieszczaj pełnego płatnego PDF w publicznym repozytorium. Przechowuj go w panelu platformy sprzedażowej z kontrolowanym dostępem po opłaceniu zamówienia.

## Uwagi
- Nie dodano fikcyjnych opinii ani ocen.
- Cena i link płatności są celowo nieuzupełnione.
- To statyczna wersja demonstracyjna; nie przetwarza płatności ani nie wysyła e-booka.
- E-book ma charakter edukacyjny i nie zastępuje konsultacji weterynaryjnej.
