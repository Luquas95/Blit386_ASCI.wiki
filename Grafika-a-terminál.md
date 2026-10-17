# Grafika a terminál

## Půlbloky

Každý znak terminálu je obdélník zhruba dvakrát vyšší než širší. `blit-term` do něj kreslí znak `▀` (U+2580, horní
polovina bloku): **barva písma** je horní pixel, **barva pozadí** dolní pixel. Jeden znak = 1x2 herní pixely, které
vyjdou zhruba čtvercové. Když jsou oba pixely stejné, pošle se místo `▀` mezera s barvou pozadí, což je kratší.

![palette-animation 1:1 v terminálu 320x120](https://raw.githubusercontent.com/wiki/Luquas95/Blit386_ASCI/images/full/term-palette-animation.png)

*Demo `palette-animation` (520x390 px) v terminálu 320x120: obraz se zmenšil na 320x240 px.*

## Rozlišení: kolik terminálu hra potřebuje

| Hra (`displaySize`) | Terminál pro 1:1 | V terminálu 160x50 | V terminálu 400x150 |
| --- | --- | --- | --- |
| 160x120 | 160 x 60 | zmenšeno na 0,83 → 133x100 px | **2x** → 320x240 px |
| 320x240 | 320 x 120 | zmenšeno na 0,41 → 133x100 px | **1x** → 320x240 px |
| 640x480 | 640 x 240 | zmenšeno na 0,2 → 133x100 px | zmenšeno na 0,62 → 400x300 px |

Pravidlo (`--zoom auto`):

1. Dostupná plocha je `sloupce x (řádky × 2)` pixelů (s `--status` o jeden řádek méně).
2. Pokud se tam hra vejde aspoň jednou, použije se **největší celočíselný násobek** (ostré pixely).
3. Jinak se hra **proporcionálně zmenší** (`--scale`).
4. Obraz se vystředí. Okraje zůstanou v barvě pozadí terminálu.

Změna velikosti okna se projeví hned v dalším snímku (událost `resize` → celé překreslení).

Hry, které chceš hrát hlavně v terminálu, je dobré navrhovat v menším rozlišení (např. `displaySize: new Vector2i(160,
120)` v `configure()`). Pak se vejdou do běžného okna 1:1 nebo i 2x.

## Zmenšování: `--scale`

![Srovnání average (vlevo) a nearest (vpravo)](https://raw.githubusercontent.com/wiki/Luquas95/Blit386_ASCI/images/compare-scale.png)

*Demo `sprites` (640x400 px) v terminálu 160x60, zmenšené na čtvrtinu: vlevo `--scale average`, vpravo `--scale nearest`. Při `nearest` se text rozpadne.*

- **`average` (výchozí)**: každý pixel v terminálu je průměr všech pixelů hry, které na něj připadnou. Tenké čáry a
  text zůstanou vidět (jen jsou slabší), barvy se míchají.
- **`nearest`**: vezme se jeden pixel ze středu. Barvy zůstanou přesně z palety, ale čára široká 1 px při zmenšení na
  polovinu zmizí v každém druhém sloupci.

Při zvětšování a při 1:1 dávají oba režimy stejný výsledek.

## Barvy: `--colors`

- **`truecolor`** (výchozí): `ESC[38;2;R;G;Bm` a `ESC[48;2;R;G;Bm`. Barvy jsou přesně jako v enginu.
- **`256`**: nejbližší barva z palety xterm (kostka 6x6x6 a 24 odstínů šedi, vybere se bližší z nich). Hodí se pro
  terminály bez truecoloru nebo tmux bez `RGB`.

Průhledné pixely se skládají na černou.

## Jak se kreslí: jen změny a synchronizovaně

- `blit-term` si pamatuje barvy každé buňky z minulého snímku a posílá **jen buňky, které se změnily**. Statická scéna
  tak terminál skoro nezatěžuje.
- Pohyb kurzoru se posílá jen tam, kde se mezi změněnými buňkami přeskakuje, a barvy (SGR) se opakují jen při změně.
- Celý snímek jde v **jednom zápisu** obaleném v `ESC[?2026h … ESC[?2026l` (synchronized output). Terminály, které to
  umí (kitty, WezTerm, Ghostty, foot, novější GNOME Terminal, tmux 3.4+), překreslí snímek najednou bez trhání. Ostatní
  sekvenci ignorují.
- Když terminál nestíhá číst (zápis vrátí `false`), další snímky se **vynechají**, dokud nepřijde `drain`. Hra
  neběží pomaleji, jen se zobrazí méně snímků.

## Výkon

Naměřeno na Intel Core i5-6500T (4 jádra, 2,5 GHz), `llvmpipe` (Vulkan na CPU, bez přístupu ke GPU), v tmuxu:

| Hra | Backend | FPS v terminálu | Poznámka |
| --- | --- | --- | --- |
| Eyssa (starter hra) | WebGPU / llvmpipe | 60 | terminál 176x43 |
| `bunnymark` (tisíce spritů) | WebGPU / llvmpipe | 61 | terminál 200x60 |
| `crt-pipboy` (CRT efekt, buffer 1280x960) | WebGPU / llvmpipe | 7–9 | terminál 220x60; GPU nestíhá, čekání na snímek ~150 ms |

U efektů se čas tráví ve shaderech, které `llvmpipe` počítá na CPU. Se skutečnou GPU (viz
[[Instalace a spuštění]], oddíl *Přístup ke GPU*) to má být násobně rychlejší, nebo použij `--backend software` (bez
efektů).

## Stavový řádek: `--status`

```text
 webgpu (mesa llvmpipe ...) | 320x240 -> 112x84 px | 60 fps | engine 1.2 read 3.1 draw 2.4 ms | keys: legacy | Ctrl+C quits
```

| Část | Význam |
| --- | --- |
| `webgpu (...)` | použitý backend a adaptér |
| `320x240 -> 112x84 px` | rozlišení hry → kolik pixelů se kreslí do terminálu |
| `60 fps` | kolik snímků se za poslední sekundu opravdu zobrazilo |
| `engine` | průměrná doba `requestAnimationFrame` (update + render + odeslání na GPU) |
| `read` | čekání na hotový snímek (u WebGPU zahrnuje práci GPU) |
| `draw` | převzorkování a sestavení výstupu pro terminál |
| `keys` | režim klávesnice: `kitty`, `kitty?` nebo `legacy`, viz [[Klávesnice a myš]] |
