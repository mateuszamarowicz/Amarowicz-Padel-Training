# Amarowicz Padel Training

Jednostronicowa wizytówka — czysty HTML/CSS/JS w jednym pliku, bez budowania, bez zależności do instalowania (GSAP, ScrollTrigger i Lenis ładują się z CDN).

## Jak otworzyć lokalnie

Po prostu kliknij dwukrotnie `index.html` — strona działa z pliku, bez serwera.

## Gdzie co edytować (wszystko w `index.html`)

| Co | Gdzie szukać |
|---|---|
| Teksty sekcji | szukaj nagłówków `<!-- ============ historia ============ -->` itd. |
| Opinie uczniów | sekcja `id="opinie"` — podmień treść `<blockquote>` i podpisy |
| Lista klubów | sekcja `id="rezerwacja"` — fraza `[lista klubów do uzupełnienia]` |
| Certyfikaty / ranking | notka `certyfikaty i ranking — uzupełnię po 19.06.2026` |
| Zdjęcia | adresy `images.unsplash.com` w atrybutach `src` — podmień na własne |
| Kolory | blok `:root{ ... }` na górze sekcji `<style>` |
| Kontakt (e-mail, telefon, IG) | sekcja `id="rezerwacja"` i stopka |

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
