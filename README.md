# VESC Adventi kihívás 2026

Interaktív adventi naptár a VESC triatlon csapatnak. A mai dátum (budapesti idő) szerint:

- **a mai doboz** megfordulva kinyílik, és megmutatja a napi két feladatot (száraz VAGY medencés),
- **a korábbi napok** dobozai nyitva maradnak, rájuk koppintva újra látszik a feladatuk,
- **a következő napok** zárva vannak („Még zárva!”),
- **december 1. előtt** „Hamarosan…” felirat látszik, **december 24-én** kinyílik a csillag.

Számítógépen és telefonon is működik. Telefonon a fa alatt nagy betűvel is megjelenik a feladat.

## Fájlok

- `index.html` – a teljes oldal (dizájn + működés)
- `vesc_logo.png` – a VESC logó
- `Audiowide-Regular.ttf` – a címek betűtípusa (Google Fonts, SIL Open Font License, szabadon használható)

## Feltöltés GitHub Pagesre

1. GitHubon hozz létre egy új, **Public** repót (pl. `vesc-advent`).
2. „Add file › Upload files”: húzd be mindhárom fájlt (és ezt a README-t), majd „Commit changes”.
3. Settings › Pages › Source: **Deploy from a branch**, Branch: **main**, mappa: **/(root)** › Save.
4. Pár perc múlva elérhető: `https://<felhasználónév>.github.io/vesc-advent/`

## Feladatok módosítása

Az `index.html`-ben keresd meg a `const TASKS = {` részt. Minden naphoz 4 szöveg tartozik:

- `dry` és `pool`: a teljes feladat (fent a kártyán),
- `d` és `p`: rövid változat a kinyitott dobozba (kb. 14 karakter).

GitHubon a fájlra kattintva, a ceruza ikonnal közvetlenül a böngészőben is szerkesztheted.

## Tesztelés

Egy adott nap megnézéséhez írd a cím végére: `?nap=5` (0 = hamarosan, 24 = szenteste).
