# Přepínače příkazové řádky

```text
blit-term [přepínače] [vstupní-soubor-hry]
```

`vstupní-soubor-hry` je výchozí `src/game.js` (pak `src/game.ts`, `src/main.js`, `src/main.ts`) v aktuální složce.
Úplný seznam vypíše `blit-term --help`.

## Obraz

| Přepínač | Výchozí | Význam |
| --- | --- | --- |
| `--backend auto\|webgpu\|software` | `auto` | `auto` zkusí WebGPU přes Dawn a když není adaptér, použije softwarový renderer. `webgpu` skončí chybou, když WebGPU nejde. `software` WebGPU vůbec nenačítá a enginu předá `?backend=software`. |
| `--colors truecolor\|256` | `truecolor` | 24bitové barvy, nebo nejbližší barva z palety xterm-256 (kostka 6x6x6 + 24 odstínů šedi) |
| `--scale average\|nearest` | `average` | jak zmenšit obraz, když se nevejde: průměr všech pixelů (čitelné tenké čáry a text), nebo nejbližší pixel (ostré, ale tenké čáry mizí) |
| `--zoom auto\|<číslo>` | `auto` | `auto` = největší celočíselný násobek, který se vejde, jinak proporcionální zmenšení. Číslo = pevné zvětšení (např. `0.5`, `2`) |
| `--fps <n>` | `60` | jak často se běží smyčka snímků (`requestAnimationFrame`) a obnovuje terminál |
| `--status` | vypnuto | stavový řádek dole: backend a adaptér, rozlišení hry → rozlišení v terminálu, FPS, časy fází, režim kláves |

## Vstup

| Přepínač | Výchozí | Význam |
| --- | --- | --- |
| `--layout us\|cz\|cz-qwertz` | `us` | rozložení klávesnice pro terminály bez kitty protokolu. `cz` = česká QWERTY (ěščřžýáíé na číslech), `cz-qwertz` = česká QWERTZ (navíc prohozené Y a Z) |
| `--repeat-delay <ms>` | `500` | jen bez kitty protokolu: jak dlouho po jediném stisku se klávesa považuje za drženou. Nastav na prodlevu autorepeatu svého systému. |
| `--repeat-window <ms>` | `100` | jen bez kitty protokolu: za jak dlouho po posledním autorepeatu se klávesa pustí |
| `--no-mouse` | | nezachytávat myš (terminál pak normálně označuje text) |

## Zvuk

| Přepínač | Význam |
| --- | --- |
| `--mute` | zvukový engine běží (hra se chová stejně), ale výstup jde do prázdna |
| `--no-audio` | žádné `AudioContext`; engine to zaznamená do logu a běží potichu |

## Hra

| Přepínač | Výchozí | Význam |
| --- | --- | --- |
| `--dev` | vypnuto | chová se jako `bun run dev`: `BT.isDevMode` je `true`, nezobrazí se úvodní obrazovka BLIT386, fungují vývojářské klávesy a HUD. Bez `--dev` se hra chová jako vydaná verze. |
| `--seed <n>` | | předá hře `?seed=<n>`, takže náhoda (`BT.random`) se při každém spuštění opakuje |
| `--query <q>` | | další parametry pro `location.search`, např. `--query "level=3&debug=1"` |
| `--log <soubor>` | `~/.local/state/blit-term/last.log` | kam psát výstup `console.*` enginu a hry |

## Headless (bez terminálu)

Pro testy, CI a snímky. Nic se nevykresluje na obrazovku, zvuk je ztlumený.

| Přepínač | Výchozí | Význam |
| --- | --- | --- |
| `--headless` | | běh bez TTY |
| `--frames <n>` | `120` | kolik snímků proběhne |
| `--at <sekundy>` | | místo `--frames`: počká, až je engine připravený (`BT.isReady`), pak `BT.renderAt(sekundy)` a uloží přesně ten snímek. Stejná metoda, kterou demo projekt BLIT386 dělá referenční snímky. Vyžaduje engine, který `BT.renderAt` má (1.8.0 a novější). |
| `--size <sloupce>x<řádky>` | `160x60` | velikost virtuálního terminálu |
| `--png <soubor>` | | uloží poslední snímek canvasu (plné rozlišení canvasu) |
| `--ansi <soubor>` | | uloží všechno, co by šlo do terminálu (escape sekvence). Na obrázek ho převede `test/ansi-to-png.js`. |

Na konci headless běhu vypíše jeden řádek JSON:

```json
{"frames":30,"backend":"webgpu","displaySize":[320,240],"frame":[640,480],"errors":0,"log":"/home/.../last.log"}
```

Návratový kód je `1`, když hra nebo engine zapsaly do logu chybu (`console.error`).

## Příklady

```bash
# hra v prohlížečovém rozlišení, ale jen 256 barev (starší terminál)
bunx blit-term --colors 256

# vývoj: bez úvodní obrazovky, s dev HUD, se stavovým řádkem
bunx blit-term --dev --status

# česká QWERTZ klávesnice v GNOME Terminalu, autorepeat po 600 ms
bunx blit-term --layout cz-qwertz --repeat-delay 600

# opakovatelný běh se stejnou náhodou
bunx blit-term --seed 42

# snímek hry ve 3. sekundě do PNG (bez terminálu)
bunx blit-term --headless --dev --at 3 --png snimek.png
```
