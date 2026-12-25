# jarvis

J.A.R.V.I.S HUD: przeglądarkowy interfejs z kafelkami sterowanymi dłońmi (MediaPipe Hands) i czatem AI.
Cała aplikacja to jeden plik, `index.html`, bez kroku budowania. GitHub Pages publikuje ją z gałęzi `main`.

## Sterowanie

- **Dłonie:** uszczypnięcie nad kafelkiem chwyta go, rozstaw palców drugiej dłoni zmienia skalę.
- **Dotyk:** przesuwanie palcem góra-dół po kafelku przewija tekst.
- **Mysz:** przeciąganie przesuwa kafelek, kółko przewija tekst.

Kamera wymaga HTTPS albo `localhost`. Bez kamery lub MediaPipe kafelki i czat nadal działają.

## Worker AI

Adres ustawia przycisk **URL**. Aplikacja wysyła `POST` z JSON-em:

```json
{ "prompt": "tekst", "tileId": 0, "history": [{ "role": "user", "text": "..." }] }
```

i oczekuje odpowiedzi `{ "reply": "tekst", "title": "opcjonalny tytuł" }`.

Adres Workera jest publiczny, więc limit zapytań i długości promptu trzeba egzekwować w samym Workerze.

## Dane

Ostatnie wiadomości każdego kafelka są zapisywane w `localStorage` przeglądarki.
Usuwa je **Wyczyść wątek** (jeden kafelek) lub **Reset kafelków** (wszystkie).

## Model domu

`dom.html` to osobna strona z modelem 3D domu (Three.js) i tym samym sterowaniem dłońmi.
Kolory, meble i warianty A/B/C zapisują się w `localStorage` przeglądarki.

Przycisk **Głos** włącza polecenia po polsku, np. „Jarvis, zdejmij dach” albo „pomaluj dach na czerwono”.
Pełną listę przykładów podaje polecenie „pomoc”. Rozpoznawanie mowy zapewnia przeglądarka,
więc dźwięk może trafiać na serwery jej producenta. Kod nie wysyła go nigdzie indziej.
