# Jak to funguje

BLIT386 je engine pro prohlížeč: kreslí na `<canvas>` (WebGPU, záložně Canvas 2D), smyčku řídí přes
`requestAnimationFrame` a vstup bere z událostí DOM. `blit-term` engine **nemění ani nepatchuje**. Pustí ho v Bunu a
kolem něj postaví malý „prohlížeč“, který místo do okna kreslí do terminálu.

```text
game.js ──import 'blit386'──▶ skutečný engine (z node_modules hry)
                                   │ volá API prohlížeče
                                   ▼
             ┌──────────────────── blit-term ────────────────────┐
             │ env/dom.js      window, document, location,        │
             │                 navigator, matchMedia, rAF, ...    │
             │ env/canvas.js   <canvas>: WebGPU kontext / 2D      │
             │                 OffscreenCanvas, Image, ImageData  │
             │ env/gpu.js      navigator.gpu = Dawn               │
             │ env/assets.js   fetch / Image → soubory z public/  │
             │ env/audio.js    AudioContext = node-web-audio-api  │
             │ env/events.js   KeyboardEvent, PointerEvent, ...   │
             │ term/screen.js  RGBA → půlbloky ▀ v truecoloru     │
             │ term/input.js   stdin → KeyboardEvent/PointerEvent │
             │ term/keys.js    parser escape sekvencí terminálu   │
             └────────────────────────────────────────────────────┘
```

## Start krok za krokem

1. **`bin/blit-term.js`** zpracuje přepínače. V interaktivním režimu se **spustí znovu jako podproces**. Jeho stdin a
   stdout zůstanou v terminálu, ale stderr jde do souboru `last.stderr.log`. Nativní knihovny (Dawn, Mesa, ovladače
   zvuku) totiž píšou varování přímo na stderr a rozbily by obraz.
2. **`src/run.js`** přesměruje `console.*` do logu `~/.local/state/blit-term/last.log`. Terminál patří hře, takže výpis
   konzole by do něj nesměl.
3. **Soubory:** nastaví se kořeny `public/` a kořen projektu, `globalThis.fetch` a `URL.createObjectURL` se nahradí
   (viz níže).
4. **WebGPU:** pokud backend není `software`, načte se Dawn, zkusí se adaptér a `navigator.gpu` dostane obal (viz
   [[WebGPU a softwarový renderer]]).
5. **Zvuk:** `AudioContext` a ostatní třídy Web Audio z `node-web-audio-api` se nastaví jako globální.
6. **DOM:** `installDom()` vytvoří `window` (= `globalThis`, jako v prohlížeči), `document` s elementy
   `#canvas-container` a `#blit386-canvas` (to jsou id, která `bootstrap()` hledá), `location`
   (`http://blit.local/?...`), `navigator`, `screen`, `matchMedia`, `ResizeObserver` a `requestAnimationFrame`.
7. **Engine:** `blit-term` najde `blit386` **ze složky hry** (`Bun.resolveSync`) a naimportuje ho. Je to stejná
   instance modulu, jakou za chvíli naimportuje hra, takže `blit-term` vidí `BT.displaySize`, `BT.activeBackend` a
   `BT.isReady`.
8. **Hra:** naimportuje se soubor hry. Ten zavolá `bootstrap(Game)` a engine se inicializuje úplně stejně jako v
   prohlížeči: přečte `configure()`, vybere renderer, načte assety a spustí `init()`.
9. **Smyčka snímků** (viz další oddíl) běží, dokud hráč nezmáčkne `Ctrl+C`. Pak se terminál vrátí do původního stavu
   (normální obrazovka, kurzor, vypnutá myš, vypnutý kitty protokol) a proces skončí.

## Smyčka snímků

Každých `1000 / --fps` ms (výchozí 60 FPS):

```text
 tick
  ├─ clock.run(now)          spustí všechny callbacky requestAnimationFrame
  │    └─ engine: update() hry (pevný krok), render() hry, odeslání práce na GPU
  ├─ canvas.readFrame()      vyzvedne hotový snímek jako RGBA
  │    ├─ WebGPU: copyTextureToBuffer → mapAsync → kopie řádků
  │    └─ 2D:     getImageData z canvasu
  ├─ screen.draw(frame)      převzorkuje, porovná s minulým snímkem,
  │                          pošle jen změněné buňky v jednom zápisu
  └─ naplánuje další tick (se srovnáním zpoždění; když je hodně pozadu, nedohání)
```

Engine má vlastní akumulátor pevného kroku (`targetFPS` z `configure()`), takže logika hry běží správnou rychlostí, i
když terminál stíhá méně snímků. Čtení snímku je zároveň **zpětný tlak**: dokud GPU nedokončí snímek, další tick
nezačne. Stejně se chová prohlížeč, když GPU nestíhá.

## Proč je snímek dvakrát větší než hra

BLIT386 standardně kreslí logický obraz `displaySize` (např. 320x240) do canvasu o velikosti `drawingBufferSize`
(výchozí 640x480) a zvětšuje ho bez vyhlazení. Post-process efekty (CRT) pracují až v tomto větším rozlišení.
`blit-term` proto čte celý canvas, ale za „přirozené“ rozlišení bere `BT.displaySize`. Převzorkování 640x480 → 320x240
je přesné (každý logický pixel jsou 2x2 stejné pixely), u efektů se zprůměrují scanlines.

## Canvas a kontexty

- **`HTMLCanvasElement`** (`env/canvas.js`) má `width`/`height` a `getContext()`:
  - `'2d'` vrátí kontext Skia (`@napi-rs/canvas`) v obalu (Proxy), který přijímá i naše `Image`, `OffscreenCanvas` a
    `ImageBitmap` jako zdroje pro `drawImage` a vrací náš element jako `ctx.canvas`,
  - `'webgpu'` vrátí `GpuCanvasContext`: `configure()` si zapamatuje zařízení a formát a `getCurrentTexture()` vrací
    texturu, kterou `blit-term` vlastní (s `COPY_SRC`, aby šla přečíst).
- **`OffscreenCanvas`**: 2D kontext, `convertToBlob()` (PNG/JPEG/WebP přes Skia), `transferToImageBitmap()`.
  Používají ho dema, která si sprity kreslí sama, i engine (čtení pixelů spritesheetu).
- **`Image`**: `src` se načte přes náš resolver souborů a dekóduje Skií. Volá `onload`/`onerror` a podporuje
  `decode()`.
- **`createImageBitmap()`**, **`ImageData`** (ze Skii).

## Soubory a adresy

Hra si myslí, že běží na `http://blit.local/`:

| Adresa | Odkud se vezme |
| --- | --- |
| `sprites/hero.png`, `/fonts/x.btfont` | `<projekt>/public/...`, pak `<projekt>/...` |
| `blob:blit/<n>` | Blob z `URL.createObjectURL()` (v paměti) |
| `data:...` | dekóduje se přímo |
| `https://jiny-server/...` | normální síťový `fetch` Bunu |

Chybějící soubor vrátí 404 a do logu se zapíše varování s cestami, kde se hledalo.

## Co se podstrkuje a co ne

Podstrkuje se jen to, na co BLIT386 sahá: `window`/`self`, `document` (`getElementById`, `createElement`,
`createTextNode`, `body`, `readyState = 'complete'`, `visibilityState = 'visible'`), `location`, `history`,
`navigator` (`gpu`, `getGamepads() → []`, `maxTouchPoints = 0`), `screen` (+ `orientation`), `innerWidth`/`innerHeight`
(z velikosti terminálu), `devicePixelRatio = 1`, `matchMedia` (vždy `matches: false`, takže ani
`prefers-reduced-motion`), `getComputedStyle`, `ResizeObserver`, `requestAnimationFrame`, třídy událostí.

Nepodstrkuje se: layout a CSS (nic se nevykresluje mimo canvas), HTML uživatelské rozhraní, gamepady, dotyk,
fullscreen, schránka, `localStorage` (Bun ho nemá; hra, která ho potřebuje, ho musí ošetřit), Service Workery.

Když nová verze BLIT386 začne používat API prohlížeče, které tu chybí, uvidíš to v logu jako `ReferenceError` nebo
`TypeError`. Viz [[Vývoj a testy]].
