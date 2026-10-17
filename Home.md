# Blit386_ASCI (`blit-term`)

**Hry v [BLIT386](https://blit386.dev) přímo v terminálu, bez úprav kódu.**

`blit-term` spustí skutečný engine BLIT386 uvnitř [Bunu](https://bun.sh) a sám zastoupí prohlížeč: podstrčí enginu
`window`, `document`, `<canvas>`, `requestAnimationFrame`, načítání souborů, WebGPU i Web Audio. Hotové snímky kreslí
do terminálu barevnými půlbloky (`▀`, dva herní pixely na jeden znak), klávesnici a myš z terminálu převádí na události
prohlížeče a zvuk posílá do reproduktorů. Stejný soubor `src/game.js` dál funguje i v prohlížeči.

![Demo game-scene v terminálu 160x60](https://raw.githubusercontent.com/wiki/Luquas95/Blit386_ASCI/images/term-game-scene.png)

*Demo `game-scene` v terminálu o velikosti 160x60 znaků (hra má 320x240 px, terminál ji zmenšil na polovinu).*

## Co umí

- **Spustí nezměněnou hru**: `import { bootstrap, BT } from 'blit386'` funguje beze změny, engine se bere z
  `node_modules` hry.
- **Dva renderery**: WebGPU přes [Dawn](https://dawn.googlesource.com/dawn) (včetně CRT a dalších post-process efektů),
  nebo softwarový renderer enginu (Canvas 2D přes Skia).
- **Věrný obraz**: srovnání se snímky, které demo projekt BLIT386 pořídil v Chrome, je u většiny dem shodné pixel po
  pixelu. Viz [[Kompatibilita s demy]].
- **Palety a animace**: cyklování, prolínání, záměna a záblesk palety, sprity, bitmapové fonty, kamera, tilemapy,
  šum.
- **Klávesnice**: kitty keyboard protokol (skutečné stisknutí i puštění) a náhradní režim pro ostatní terminály
  včetně tmuxu (puštění se odhaduje z autorepeatu). České rozložení.
- **Myš**: kliknutí, tažení, pohyb i kolečko jako `PointerEvent`/`WheelEvent` v souřadnicích hry.
- **Zvuk**: zvukové efekty i hudba přes Web Audio (`node-web-audio-api`, PipeWire/PulseAudio/ALSA).
- **Headless režim** pro testy a snímky (`--headless`, `--png`, `--ansi`, `--at`).

## Ukázky

| | |
| --- | --- |
| **palette-cycling** (cyklování palety)<br><img src="https://raw.githubusercontent.com/wiki/Luquas95/Blit386_ASCI/images/term-palette-cycling.png" width="420" alt="palette-cycling"> | **tilemap** (dlaždice a kamera)<br><img src="https://raw.githubusercontent.com/wiki/Luquas95/Blit386_ASCI/images/term-tilemap.png" width="420" alt="tilemap"> |
| **crt-pipboy** (CRT efekt přes WebGPU)<br><img src="https://raw.githubusercontent.com/wiki/Luquas95/Blit386_ASCI/images/term-crt-pipboy.png" width="420" alt="crt-pipboy"> | **hello-world**<br><img src="https://raw.githubusercontent.com/wiki/Luquas95/Blit386_ASCI/images/term-hello-world.png" width="420" alt="hello-world"> |
| **nine-slice-panels** v terminálu 320x120<br><img src="https://raw.githubusercontent.com/wiki/Luquas95/Blit386_ASCI/images/full/term-nine-slice-panels.png" width="420" alt="nine-slice-panels"> | **Eyssa** v tmuxu 176x43, pálka posunutá šipkou<br><img src="https://raw.githubusercontent.com/wiki/Luquas95/Blit386_ASCI/images/term-eyssa.png" width="420" alt="Eyssa"> |

Všechny obrázky jsou skutečný výstup `blit-term` (escape sekvence převedené zpět na pixely), ne snímky canvasu.

## Rychlý start

```bash
# ve složce hry BLIT386 (např. Eyssa)
bun add -d github:Luquas95/Blit386_ASCI
bunx blit-term --status
```

Ukončení: `Ctrl+C`.

## Stránky

| Stránka | Obsah |
| --- | --- |
| [[Instalace a spuštění]] | požadavky, instalace do projektu hry, doporučené terminály, tmux, přístup ke GPU |
| [[Přepínače příkazové řádky]] | všechny volby `blit-term` s výchozími hodnotami |
| [[Jak to funguje]] | architektura, start, smyčka snímků, co všechno se podstrkuje enginu |
| [[Grafika a terminál]] | půlbloky, rozlišení a zmenšování, barvy, výkon, stavový řádek |
| [[Klávesnice a myš]] | kitty protokol, emulace držení kláves, rozložení, myš |
| [[WebGPU a softwarový renderer]] | Dawn, adaptéry, llvmpipe vs. skutečná GPU, efekty |
| [[Zvuk]] | Web Audio, odemčení zvuku, `--mute`, `--no-audio` |
| [[Kompatibilita s demy]] | pixelové srovnání všech 51 dem BLIT386 s referencí z Chrome |
| [[Vývoj a testy]] | struktura kódu, testy, srovnávací nástroje, logy |
| [[Řešení problémů]] | nejčastější potíže a co s nimi |
| [[Omezení a plány]] | co nejde a co může přijít |
