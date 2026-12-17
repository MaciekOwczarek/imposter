# Kto jest imposterem? · Osjaków 2026

Świąteczna gra imprezowa po polsku i angielsku (przełącznik PL / EN).
Christmas party game in Polish and English (PL / EN switch).

- **Jeden telefon / One phone:** urządzenie wędruje z rąk do rąk.
- **Hostuj / Dołącz (Host / Join):** każdy gra na swoim telefonie. Host pokazuje kod pokoju i QR, gracze otwierają link i wpisują nick.
- **Lobby i dziennik:** host widzi, kto dołącza i wychodzi (powiadomienia + dziennik gry), może usunąć gracza.
- **Wyniki:** po każdej rundzie host zaznacza wynik: złapany (gracze +1 każdy), niezłapany (imposter +2) albo złapany, ale zgadł słowo (imposter +1). Tabela wyników jest u wszystkich.
- **Karta:** przycisk Pokaż/Schowaj, karta chowa się sama po 10 s lub po wyjściu z aplikacji.
- **Udostępnianie:** WhatsApp, menu udostępniania telefonu, kopiuj kod/link, kod QR na cały ekran (także u graczy: „Zaproś kogoś”).
- 1575 haseł PL i 1751 haseł EN w 37 kategoriach (w tym sci-fi, matematyka, programowanie, fizyka, szachy i go, kryptografia), z podpowiedziami dla impostera.

## Publikacja na GitHub Pages
1. Na github.com utwórz nowe **publiczne** repozytorium, np. `imposter`.
2. **Add file → Upload files**: przeciągnij całą zawartość tego folderu (`index.html`, `manifest.webmanifest`, foldery `img` i `js`). Zatwierdź **Commit changes**.
3. **Settings → Pages**: Source = *Deploy from a branch*, Branch = `main`, folder `/ (root)`, **Save**.
4. Po 1–2 minutach gra działa pod `https://TWOJ-LOGIN.github.io/imposter/`.

Podgląd na WhatsAppie (opcjonalnie): w `index.html` zmień `content="img/og.jpg"` na pełny adres, np. `https://TWOJ-LOGIN.github.io/imposter/img/og.jpg`.

## Jak działa gra na wielu telefonach
- Biblioteka PeerJS (WebRTC). Darmowy serwer PeerJS tylko „przedstawia” telefony sobie nawzajem; dane gry idą bezpośrednio między telefonami i są szyfrowane (DTLS).
- Host wysyła każdemu graczowi tylko jego własną kartę.
- Nic nie jest zapisywane na żadnym serwerze. Ustawienia i nick zostają tylko w przeglądarce danego telefonu.
- Najlepiej działa, gdy wszyscy są w tej samej sieci Wi-Fi. Jeśli host zamknie lub przeładuje stronę, gracze klikają „Połącz ponownie” (kod pokoju zostaje ten sam).

## Biblioteki
- PeerJS 1.5.5 (MIT) – `js/peerjs-1.5.5.min.js`
- qrcode-generator 2.0.4 (MIT) – `js/qrcode-2.0.4.js`
