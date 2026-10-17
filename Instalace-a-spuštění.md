# Instalace a spuštění

## Požadavky

| Co | Verze / poznámka |
| --- | --- |
| [Bun](https://bun.sh) | 1.3 nebo novější (`blit-term` je skript pro Bun) |
| Systém | Linux (vyzkoušeno na Ubuntu 24.04, x64), macOS by měl fungovat (Dawn i Skia mají binárky pro macOS), Windows nevyzkoušeno |
| Hra | projekt BLIT386 s enginem `blit386` 1.7.0 a novějším v `node_modules` |
| Terminál | s podporou 24bitových barev (truecolor); jinak `--colors 256` |
| Zvuk (volitelně) | PipeWire, PulseAudio nebo ALSA |

Nativní části se instalují samy jako závislosti z npm:

- `webgpu`: Dawn (implementace WebGPU od Googlu) pro Node/Bun,
- `@napi-rs/canvas`: Canvas 2D nad knihovnou Skia (softwarový renderer, dekódování PNG, kreslení na `OffscreenCanvas`),
- `node-web-audio-api`: Web Audio API v Rustu.

## Instalace do projektu hry

Ve složce hry (tam, kde je `package.json` a `src/game.js`):

```bash
bun add -d github:Luquas95/Blit386_ASCI
```

Pak:

```bash
bunx blit-term              # spustí src/game.js
bunx blit-term --status     # se stavovým řádkem
bunx blit-term src/jina-hra.js
```

Pohodlnější je přidat skript do `package.json` hry:

```json
{
  "scripts": {
    "dev": "vite",
    "term": "blit-term --status"
  }
}
```

a spouštět `bun run term`.

Když se nezadá cesta ke hře, `blit-term` hledá postupně `src/game.js`, `src/game.ts`, `src/main.js` a `src/main.ts`.
TypeScript funguje bez sestavování, protože Bun spouští `.ts` přímo.

## Spuštění bez instalace

```bash
git clone https://github.com/Luquas95/Blit386_ASCI.git
cd Blit386_ASCI && bun install
bun bin/blit-term.js /cesta/ke/hre/src/game.js
```

Engine se vždy bere z `node_modules` **hry** (`Bun.resolveSync('blit386', složka_hry)`), takže hra běží přesně s tou
verzí BLIT386, kterou má v `package.json`.

## Kde se berou soubory hry

Hra načítá soubory (sprity, fonty, zvuky) relativními cestami jako na dev serveru Vite. `blit-term` je hledá:

1. ve složce `public/` projektu (stejně jako Vite),
2. pak v kořeni projektu (kořen = nejbližší složka nad souborem hry, která obsahuje `package.json`).

Cesty mimo tyto složky se nevydají (ochrana proti `../../`). Skutečné adresy `http(s)://` jdou normálně do sítě.

## Doporučené terminály

| Terminál | Barvy | Puštění kláves | Poznámka |
| --- | --- | --- | --- |
| kitty | truecolor | ano (kitty protokol) | autor protokolu, nejlepší volba |
| Ghostty | truecolor | ano | |
| foot | truecolor | ano | |
| WezTerm | truecolor | ano, po zapnutí | v konfiguraci `config.enable_kitty_keyboard = true` |
| Alacritty 0.13+ | truecolor | podle verze | protokol podporuje; zda hlásí i puštění, ukáže stavový řádek |
| GNOME Terminal, Konsole, xterm | truecolor | odhad z autorepeatu | hratelné, viz [[Klávesnice a myš]] |
| tmux | truecolor po nastavení | odhad z autorepeatu | viz níže |

Který režim kláves se opravdu použil, nemusíš hádat: stavový řádek (`--status`) ukazuje `keys: kitty` (skutečná puštění
kláves), `keys: kitty?` (terminál protokol potvrdil, ale ještě nepřišlo žádné puštění) nebo `keys: legacy` (odhad z
autorepeatu).

### Velikost písma a okna

Jeden znak zobrazí 1x2 herní pixely. Hra 320x240 se celá a bez zmenšení vejde do terminálu **320 sloupců x 120 řádků**
(plus jeden řádek pro `--status`). V běžném okně to znamená zmenšit písmo (`Ctrl+-` ve většině terminálů) nebo okno
maximalizovat. Menší terminál hru proporcionálně zmenší, větší ji zvětší celočíselným násobkem. Podrobnosti v
[[Grafika a terminál]].

### tmux

- **Barvy:** aby tmux pouštěl truecolor, přidej do `~/.tmux.conf`:

  ```text
  set -g default-terminal "tmux-256color"
  set -as terminal-features ",*:RGB"
  ```

  Jinak použij `--colors 256`.

- **Klávesy:** tmux nepředává události puštění klávesy, takže `blit-term` v tmuxu vždy jede v náhradním režimu (odhad
  z autorepeatu).
- **Myš:** funguje (SGR režim), tmux ji předává aplikaci, pokud je v popředí.

## Přístup ke GPU

`blit-term` použije WebGPU přes Vulkan. Když proces nemá přístup ke grafické kartě, Dawn použije `llvmpipe` (vykreslování
na CPU). Funguje to taky, jen pomaleji. To se stává hlavně:

- přes SSH nebo v tmuxu spuštěném mimo grafické přihlášení: zařízení `/dev/dri/renderD128` má právo jen skupina
  `render` a aktivní místní relace,
- v kontejnerech bez `/dev/dri`.

Řešení: přidat uživatele do skupin `render` a `video` a znovu se přihlásit:

```bash
sudo usermod -aG render,video $USER
```

Který adaptér se použil, ukazuje stavový řádek (`--status`) a log `~/.local/state/blit-term/last.log`
(`[blit-term] WebGPU adapter: ...`). Více v [[WebGPU a softwarový renderer]].
