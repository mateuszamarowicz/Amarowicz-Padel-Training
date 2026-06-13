# Amarowicz Padel Training

Jednostronicowa wizytówka — czysty HTML/CSS/JS w jednym pliku, bez budowania, bez zależności do instalowania (GSAP, ScrollTrigger i Lenis ładują się z CDN).

## Jak otworzyć lokalnie

Po prostu kliknij dwukrotnie `index.html` — strona działa z pliku, bez serwera.

## Gdzie co edytować (wszystko w `index.html`)

| Co | Gdzie szukać |
|---|---|
| Teksty we wszystkich językach | obiekt `I18N` w `<script>` — każdy tekst ma 3 wersje: `pl`, `fr`, `en` (szukaj `var I18N`) |
| Zdjęcie „o mnie" | sekcja `id="o-mnie"` — podmień `src` zdjęcia i usuń notkę `about.photonote` |
| Opinie uczniów | klucze `rev.1.q` … `rev.3.c` w obiekcie `I18N` (3 języki) |
| Lista klubów | klucz `book.clubs` w `I18N` |
| Certyfikaty / ranking | klucz `book.certnote` w `I18N` |
| Zdjęcia | adresy `images.unsplash.com` w atrybutach `src` — podmień na własne |
| Kolory | blok `:root{ ... }` na górze sekcji `<style>` |
| Kontakt (e-mail, telefon, IG) | sekcja `id="rezerwacja"` i stopka |

> **Ważne o tłumaczeniach:** teksty widoczne na stronie są podmieniane przez przełącznik języka, więc edytuj je w obiekcie `I18N` (3 wersje), a nie tylko w treści HTML. Tekst w HTML to wersja awaryjna (gdyby JS się nie załadował) — warto go też zaktualizować, ale liczy się `I18N`.

## Przełącznik języka (PL / FR / EN)

Działa od razu. Pierwsza wizyta wykrywa język przeglądarki; wybór zapisuje się w przeglądarce (localStorage), więc przy powrocie zostaje ten sam. Żeby dodać/zmienić tekst — znajdź jego klucz `data-i18n="..."` w HTML i edytuj trzy wersje w obiekcie `I18N`.

## Rezerwacja online (Google Calendar)

Sekcja „Zarezerwuj trening" ma dwie zakładki: **Kalendarz** i **Napisz wiadomość**. Formularz działa od razu (otwiera e-mail). Kalendarz wymaga jednorazowego podpięcia Twojego Google Calendar:

1. Wejdź w **Google Calendar → Utwórz → Harmonogram terminów** (Appointment schedule). To darmowa funkcja konta Google (pełna wersja wymaga Google Workspace, ale podstawowa wystarcza).
2. Ustaw długość spotkania, dostępne godziny i dane (terminy automatycznie omijają zajęte sloty z Twojego kalendarza).
3. Kliknij **Udostępnij → Otwórz stronę rezerwacji** i skopiuj link (zaczyna się od `https://calendar.google.com/calendar/appointments/schedules/...`).
4. W `index.html` znajdź na górze `<script>` linijkę:
   ```js
   var BOOKING_URL = "";
   ```
   i wklej swój link między cudzysłowy. Zapisz.

Gdy `BOOKING_URL` jest uzupełniony, w zakładce „Kalendarz" pojawi się osadzony kalendarz + działający przycisk. Gdy jest pusty, przycisk grzecznie przełącza gościa na formularz.

**Alternatywy** (jeśli wolisz): [Cal.com](https://cal.com) (darmowy, open-source) albo [Calendly](https://calendly.com) — oba też synchronizują się z Google Calendar i dają link, który wklejasz w to samo miejsce.

## Publikacja na GitHub Pages (darmowy hosting)

1. Załóż repozytorium na github.com (przycisk **New repository**, nazwa np. `padel-training`, Public).
2. W terminalu:
   ```sh
   cd ~/padel-amarowicz
   git remote add origin https://github.com/TWOJ-LOGIN/padel-training.git
   git push -u origin main
   ```
3. Na GitHubie: **Settings → Pages → Source: Deploy from a branch → main / root → Save**.
4. Po ~minucie strona działa pod `https://twoj-login.github.io/padel-training/`.

## Codzienna edycja

```sh
cd ~/padel-amarowicz
# ...edytujesz index.html w dowolnym edytorze...
git add -A
git commit -m "Opis zmiany"
git push
```

Po `git push` GitHub Pages sam przebuduje stronę. Możesz też edytować plik bezpośrednio na github.com (ikona ołówka) — efekt ten sam.
