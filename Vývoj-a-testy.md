# Vývoj a testy

## Struktura repozitáře

```text
bin/blit-term.js        příkazová řádka: přepínače, podproces kvůli stderr, výstup headless běhu
src/run.js              spojí všechno dohromady: log, prostředí, engine, hra, smyčka snímků, ukončení
src/env/                „prohlížeč“ pro engine
  dom.js                window, document, location, navigator, matchMedia, rAF (FrameClock), ...
  element.js            Node, Element, Text (style, classList, atributy, děti)
  events.js             UIEvent, KeyboardEvent, MouseEvent, PointerEvent, WheelEvent, FocusEvent, InputEvent
  canvas.js             HTMLCanvasElement, OffscreenCanvas, Image, ImageBitmap, GpuCanvasContext
  gpu.js                Dawn: navigator.gpu, getPreferredCanvasFormat, copyExternalImageToTexture
  assets.js             fetch, URL.createObjectURL, čtení souborů z public/
  audio.js              Web Audio z node-web-audio-api, ztlumená varianta
src/term/               terminál
  keys.js               parser vstupu (kitty, xterm, SGR myš, odpovědi terminálu); čisté funkce
  input.js              tokeny → události DOM, emulace držení kláves, myš, fokus, Ctrl+C
  resample.js           fitGrid, resample (average/nearest), toXterm256; čisté funkce
  screen.js             vykreslení půlbloky, rozdílové překreslování, synchronizovaný výstup, stavový řádek
test/
  keys.test.js          parser kláves a myši
  input.test.js         emulace držení, kitty režim, Ctrl+C, fokus, myš
  screen.test.js        rozložení, převzorkování, rozdílové kreslení, mapování myši, 256 barev
  compare-shots.js      pixelové srovnání s referenčními snímky dem
  ansi-to-png.js        výstup terminálu → PNG (pro kontrolu očima a pro testy)
```

## Testy

```bash
bun install
bun test
```

36 jednotkových testů, běží pod sekundu a nepotřebují GPU ani terminál.

## Headless běh

Celý řetězec (engine, Dawn, čtení snímků, terminálový výstup) se dá spustit bez terminálu:

```bash
bun bin/blit-term.js --headless --frames 60 --png snimek.png --ansi vystup.ansi ../eyssa/src/game.js
bun test/ansi-to-png.js vystup.ansi terminal.png 160 60
```

`snimek.png` je canvas v plném rozlišení, `terminal.png` to, co by viděl hráč v terminálu 160x60 (1 znak = 1x2 px).

## Pixelové srovnání s demy

Viz [[Kompatibilita s demy]], oddíl *Jak srovnání zopakovat*. Výstup vypadá takto:

```text
hello-world              start      0.00% differ (0/76800)
primitives               settled    0.71% differ (547/76800)
crt-pipboy               typed      82.15% differ (63089/76800)
```

U každé pozice zůstane v `--out` snímek PNG a log běhu (`<demo>.<pozice>.log`).

## Logy

| Soubor | Obsah |
| --- | --- |
| `~/.local/state/blit-term/last.log` | všechno z `console.*` enginu a hry, s časem a úrovní; přepíše se při každém spuštění |
| `~/.local/state/blit-term/last.stderr.log` | výstup nativních knihoven (Dawn, Mesa, zvuk); jen interaktivní režim |

Cesta jde změnit přes `--log`. Respektuje se `XDG_STATE_HOME`.

## Když nová verze BLIT386 něco rozbije

Engine se aktualizuje nezávisle (`bunx blit upgrade` ve hře). Když začne používat API prohlížeče, které `blit-term`
nemá:

1. V `last.log` bude `ReferenceError: X is not defined` nebo `TypeError: ... is not a function` s cestou do
   `blit386.js`.
2. V `node_modules/blit386/dist/blit386.js` najdi, co engine volá, a doplň to do odpovídajícího modulu v `src/env/`
   (globální objekty do `dom.js`, canvas do `canvas.js`, WebGPU do `gpu.js`).
3. Ověř to headless během hry a srovnáním s demy.

Dobrá kontrola, na co engine sahá:

```bash
grep -oE "document\.[a-zA-Z]+|window\.[a-zA-Z]+|navigator\.[a-zA-Z]+|new [A-Z][A-Za-z]+\(" \
  node_modules/blit386/dist/blit386.js | sort | uniq -c | sort -rn
```

## Pravidla repozitáře

- Změny jdou přímo do `main` (dohoda s vlastníkem repozitáře).
- Kód a komentáře anglicky, wiki česky.
- Bez emoji v kódu.
