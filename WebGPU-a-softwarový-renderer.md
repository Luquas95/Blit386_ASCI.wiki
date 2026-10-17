# WebGPU a softwarový renderer

BLIT386 má dva renderery a `blit-term` umí oba:

| | WebGPU | Software |
| --- | --- | --- |
| V prohlížeči | výchozí | záloha, když WebGPU není |
| V `blit-term` | Dawn (`webgpu` z npm) přes Vulkan | Canvas 2D přes Skia (`@napi-rs/canvas`) |
| Post-process efekty (CRT, glitch, bloom...) | **ano** | ne (engine je přeskočí, dema zobrazí poznámku) |
| Palety, sprity, fonty, kamera | ano | ano |
| Rychlost | podle GPU | podle CPU, pro 2D hry stačí |

## Volba: `--backend`

- **`auto`** (výchozí): zkusí Dawn a požádá o adaptér. Když adaptér dostane, hra jede přes WebGPU. Když ne, `blit-term`
  předá enginu `?backend=software` a hra jede softwarově (bez chybových hlášek o chybějícím WebGPU).
- **`webgpu`**: jako `auto`, ale bez adaptéru skončí chybou.
- **`software`**: Dawn se vůbec nenačte.

Hra si může backend vybrat i sama v `configure()` (`backend: 'software'`). To má přednost, stejně jako v prohlížeči.
Který backend opravdu běží, říká `BT.activeBackend` a stavový řádek.

## WebGPU přes Dawn

[Dawn](https://dawn.googlesource.com/dawn) je implementace WebGPU z Chromia. Balíček
[`webgpu`](https://www.npmjs.com/package/webgpu) ji dodává jako nativní modul pro Node, který funguje i v Bunu.
`blit-term` (`src/env/gpu.js`):

1. načte `webgpu`, nastaví globální konstanty (`GPUTextureUsage`, `GPUBufferUsage`, `GPUMapMode`, ...),
2. vyzkouší `requestAdapter()`,
3. nastaví `navigator.gpu` na obal, který doplní dvě věci, které jinak dodává prohlížeč:
   - **`getPreferredCanvasFormat()`** vrací `rgba8unorm` (snadno se čte zpátky; kdyby engine použil `bgra8unorm`,
     kanály se při čtení prohodí),
   - **`queue.copyExternalImageToTexture()`**: Dawn v Node ji neumí (není tu `<img>` ani `ImageBitmap` prohlížeče).
     Engine ji používá pro RGBA spritesheety. `blit-term` obrázek nakreslí do Skia canvasu, přečte pixely a nahraje je
     přes `queue.writeTexture()`.
4. chyby validace WebGPU (`uncapturederror`) zapisuje do logu.

### Canvas a čtení snímku

Kontext `'webgpu'` canvasu (`GpuCanvasContext`) nemá okno ani swapchain. Má jednu texturu ve velikosti canvasu, kterou
engine dostává z `getCurrentTexture()`. Po každém snímku `blit-term`:

```text
copyTextureToBuffer(textura → buffer, řádky zarovnané na 256 B)
queue.submit()
buffer.mapAsync(READ)        ← tady se čeká, než GPU snímek dokreslí
kopie řádků do RGBA pole, unmap
```

Čtecí buffer se používá opakovaně a nové čtení se nezačne, dokud předchozí neskončilo.

### Adaptér: skutečná GPU, nebo llvmpipe

Dawn na Linuxu používá Vulkan. Vybere, co Vulkan nabídne:

| Situace | Adaptér | Výkon |
| --- | --- | --- |
| přístup k `/dev/dri/renderD128` | skutečná GPU (např. `Intel HD Graphics 530`) | plný |
| bez přístupu (SSH, cizí relace, kontejner) | `llvmpipe` (Mesa, Vulkan na CPU) | stačí na 2D, efekty jsou pomalé |

Při `llvmpipe` se v `last.stderr.log` objeví:

```text
Warning: ../src/intel/vulkan/anv_physical_device.c:2562: Unable to open device /dev/dri/renderD128: Permission denied
```

Oprava: `sudo usermod -aG render,video $USER` a znovu se přihlásit. Ověříš to ve stavovém řádku (`--status`), kde
místo `llvmpipe` uvidíš název grafické karty.

Výkon s `llvmpipe` (Intel Core i5-6500T): běžné hry a `bunnymark` 60 FPS, demo `crt-pipboy` s CRT efektem v bufferu
1280x960 jen 7–9 FPS. Viz [[Grafika a terminál]], oddíl *Výkon*.

### Volby Dawnu

Programově se dají Dawnu předat volby (`run({ dawnOptions: ['backend=vulkan', 'adapter=...'] })`). Seznam je v
[README balíčku webgpu](https://github.com/dawn-gpu/node-webgpu#readme). Na příkazové řádce zatím nejsou.

## Softwarový renderer

Softwarový renderer je součástí enginu (třída `SoftwareRenderer`). Celý snímek skládá v JavaScriptu do jednoho pole
RGBA (`ImageData`), pošle ho `putImageData` na logický canvas a ten `drawImage` zvětší na výstupní canvas.
`blit-term` mu dodá skutečný Canvas 2D ze Skii a snímek čte `getImageData` z výstupního canvasu.

Efekty `BT.effectAdd()` softwarový renderer nepodporuje. Engine to v prohlížeči i v terminálu řeší stejně: efekt se
nepřidá a dema to oznámí textem *„Post-process needs WebGPU. Running without CRT effects.“*

## Efekty v terminálu

Efekty (CRT zakřivení, scanlines, záře, vinětace, chromatická aberace, glitch...) se počítají ve vyšším rozlišení
`drawingBufferSize` (např. 1280x960). Terminál pak obraz zmenší (`--scale average` zprůměruje scanlines), takže jemné
detaily efektu zmizí, ale barvy, záře a vinětace zůstanou.

![crt-pipboy v terminálu 160x60](https://raw.githubusercontent.com/wiki/Luquas95/Blit386_ASCI/images/term-crt-pipboy.png)

*Demo `crt-pipboy` v terminálu 160x60 (WebGPU, CRT efekt).*
