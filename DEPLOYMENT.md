# Moodly — wersja Full-Stack bez natywnych modułów

## Dlaczego poprzednia wersja nie działała?
`better-sqlite3` jest modułem natywnym. Na Twoim Node.js 24 nie było gotowego prebuilda, więc npm próbował go kompilować przez `node-gyp`, a ten wymagał poprawnie działającego Pythona. To nie jest błąd Twojego projektu jako takiego — instalacja zatrzymała się na tej zależności.

## Ta wersja
Usuwa `better-sqlite3` całkowicie. Backend nie wymaga Pythona ani Visual Studio Build Tools do uruchomienia demonstracyjnej wersji. Dane są zapisywane w `server/db/moodly.json`.

## Windows — uruchomienie
W głównym folderze projektu:

```bat
npm run install:all
npm start
```

Potem otwórz:

`http://localhost:3000`

Jeżeli masz starą instalację po poprzedniej próbie, możesz najpierw usunąć folder:

`server\node_modules`

i ponownie wykonać:

```bat
npm run install:all
```

## Funkcje backendu
- rejestracja
- logowanie
- wylogowanie
- hashowanie haseł bcrypt
- HttpOnly cookie z JWT
- profil
- ustawienia
- CRUD zadań
- walidacja Zod
- rate limiting
- security headers
- endpoint `/api/health`

## Przed prawdziwym wdrożeniem publicznym
JSON jest rozwiązaniem demonstracyjnym, nie docelową bazą dla dużej aplikacji. Przy publikacji należy przejść na PostgreSQL lub inną produkcyjną bazę, dodać HTTPS, reset/weryfikację e-mail, backupy, monitoring, bezpieczne sekrety oraz odpowiednie rozwiązania prywatności i ochrony danych użytkowników, w szczególności osób małoletnich.
