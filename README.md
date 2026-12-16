# Kto jest imposterem? · Osjaków 2026

Świąteczna gra imprezowa w trybie jednego telefonu. Statyczna strona: bez serwera, bez kont, bez zbierania danych.

## Publikacja na GitHub Pages
1. Na github.com utwórz nowe repozytorium **publiczne**, np. `imposter`.
2. **Add file → Upload files** i przeciągnij całą zawartość tego folderu (`index.html`, `manifest.webmanifest`, `.nojekyll`, `README.md` i folder `img`). Zatwierdź przyciskiem **Commit changes**.
3. **Settings → Pages → Build and deployment**: Source = *Deploy from a branch*, Branch = `main`, folder `/ (root)`, potem **Save**.
4. Po 1–2 minutach gra działa pod adresem `https://TWOJ-LOGIN.github.io/imposter/`. Ten link wysyłasz rodzinie na WhatsAppie.

## Podgląd linku na WhatsAppie (opcjonalnie)
WhatsApp potrzebuje pełnego adresu obrazka. W `index.html` zamień
`<meta property="og:image" content="img/og.jpg">` na
`<meta property="og:image" content="https://TWOJ-LOGIN.github.io/imposter/img/og.jpg">`.

## Ikona na ekranie głównym
iPhone/iPad: Safari → Udostępnij → *Do ekranu początkowego*. Android: Chrome → menu ⋮ → *Dodaj do ekranu głównego*.
