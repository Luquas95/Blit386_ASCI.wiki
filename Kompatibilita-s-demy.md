# Kompatibilita s demy

Projekt BLIT386 má 51 ukázkových dem (`packages/demos`) a ke každému **referenční snímky z Chrome**
(`public/shots/<demo>/<pozice>.display.png`). Pořizuje je stránka `/shots`: engine posune hodiny přes
`BT.renderAt(sekundy)` a uloží přesný snímek. Stejná pozice dá na každém stroji stejné pixely.

`blit-term` jsme proti nim porovnali **pixel po pixelu** na obou backendech.

## Výsledek

| Backend | Pozic | Shodné pixel po pixelu | Rozdíl pod 1 % | Rozdíl nad 1 % |
| --- | --- | --- | --- | --- |
| WebGPU (Dawn, llvmpipe) | 97 | **60** | 20 | 17 |
| Software (Skia) | 97 | **50** | 30 | 17 |

Rozdíly mají čtyři známé příčiny a žádná z nich není chyba vykreslování:

1. **Debug panel enginu** (FPS, časy `update()`/`render()`, počet draw callů). Měří skutečný běh, takže se liší mezi
   každými dvěma běhy, i v Chrome. Typicky 0,2–0,9 %.
2. **Náhoda bez semínka**: `BT.random` si bez `?seed` volí semínko při každém načtení. Dema `camera`, `seeded-worlds`,
   `flurry`, `starfield`, `hypercube`, `reduced-motion` a `animation` proto mají jinou krajinu, hvězdy nebo odstíny.
   Liší se i dvě načtení v prohlížeči. Styl, barvy a rozložení UI sedí.
3. **Post-process efekty**: referenční snímek `display` je logický obraz **bez** efektů. `blit-term` přes WebGPU efekty
   vykreslí (CRT, glitch...), proto má u `crt-*`, `snake-game`, `sprite-effects`, `basics-enhanced` a `logo-lowres`
   velký „rozdíl“. Software efekty neumí a dema místo nich vypíšou poznámku (několik % rozdílu).
4. **Popisek backendu**: některá dema v HUD vypisují `webgpu`/`software`. Reference je z WebGPU, takže softwarový běh
   se liší v tomto slově.

![Srovnání palette-cycling: reference, blit-term, rozdíl](https://raw.githubusercontent.com/wiki/Luquas95/Blit386_ASCI/images/compare-palette-cycling.png)

*`palette-cycling` ve 4. sekundě: vlevo Chrome, uprostřed `blit-term` (WebGPU), vpravo červeně rozdílné pixely. Cyklus
palety je ve stejné fázi, rozdíl je nulový.*

![Srovnání primitives](https://raw.githubusercontent.com/wiki/Luquas95/Blit386_ASCI/images/compare-primitives.png)

*`primitives`: liší se jen čísla v debug panelu (FPS a časy).*

![Srovnání seeded-worlds](https://raw.githubusercontent.com/wiki/Luquas95/Blit386_ASCI/images/compare-seeded-worlds.png)

*`seeded-worlds`: jiné náhodné semínko, tedy jiná krajina. Vykreslení je stejné.*

## Všechna dema

Hodnota = podíl pixelů, které se od reference liší (součet rozdílů R+G+B > 6). Snímek z `blit-term` se nejdřív zmenší z
velikosti canvasu na logickou velikost hry.

| Demo | Pozice | WebGPU | Software | Proč se liší |
| --- | --- | --- | --- | --- |
| `hello-world` | start | **shodné** | **shodné** |  |
| `hello-world` | settled | **shodné** | **shodné** |  |
| `basics` | moving | **shodné** | **shodné** |  |
| `basics` | start | **shodné** | **shodné** |  |
| `primitives` | start | 0.35 % | 0.48 % | debug panel: FPS a časy |
| `primitives` | settled | 0.71 % | 0.84 % | debug panel: FPS a časy |
| `colors` | start | **shodné** | **shodné** |  |
| `colors` | settled | **shodné** | **shodné** |  |
| `fonts` | start | 0.23 % | 0.35 % | debug panel: FPS a časy |
| `fonts` | settled | 0.60 % | 0.73 % | debug panel: FPS a časy |
| `pixel-art` | start | 0.33 % | 0.46 % | debug panel: FPS a časy |
| `pixel-art` | settled | 0.67 % | 0.79 % | debug panel: FPS a časy |
| `patterns` | start | 0.45 % | 0.57 % | debug panel: FPS a časy |
| `patterns` | settled | 0.80 % | 0.92 % | debug panel: FPS a časy |
| `camera` | start | 17.30 % | 12.67 % | náhodné rozmístění budov (bez `?seed`) |
| `camera` | settled | 26.49 % | 10.55 % | náhodné rozmístění budov (bez `?seed`) |
| `sprites` | start | 0.78 % | 0.91 % | debug panel: FPS a časy |
| `sprites` | settled | 0.74 % | 0.87 % | debug panel: FPS a časy |
| `animation` | start | **shodné** | 0.02 % | náhodná pozice částice (bez `?seed`) |
| `animation` | settled | 0.04 % | 0.03 % | náhodná pozice částice (bez `?seed`) |
| `sprite-effects` | start | 92.81 % | 0.29 % | WebGPU: s efekty (reference je bez nich); software: poznámka místo efektů |
| `sprite-effects` | settled | 92.82 % | 0.41 % | WebGPU: s efekty (reference je bez nich); software: poznámka místo efektů |
| `starfield` | spread | 0.21 % | 0.22 % | náhodné hvězdy (bez `?seed`) |
| `tilemap` | start | **shodné** | **shodné** |  |
| `tilemap` | settled | **shodné** | **shodné** |  |
| `image-output` | start | **shodné** | **shodné** |  |
| `image-output` | settled | **shodné** | **shodné** |  |
| `game-scene` | start | **shodné** | **shodné** |  |
| `game-scene` | settled | 0.14 % | 0.13 % | debug panel: FPS a časy |
| `palette-presets` | start | **shodné** | **shodné** |  |
| `palette-presets` | settled | **shodné** | **shodné** |  |
| `palette-animation` | start | **shodné** | **shodné** |  |
| `palette-animation` | settled | **shodné** | **shodné** |  |
| `palette-swap` | start | **shodné** | **shodné** |  |
| `palette-swap` | settled | **shodné** | **shodné** |  |
| `flurry` | start | **shodné** | **shodné** |  |
| `flurry` | settled | 4.86 % | 4.79 % | náhodné částice (bez `?seed`) |
| `palette-cycling` | start | **shodné** | **shodné** |  |
| `palette-cycling` | settled | **shodné** | **shodné** |  |
| `palette-fade` | start | **shodné** | **shodné** |  |
| `palette-fade` | settled | **shodné** | **shodné** |  |
| `bitmap-font` | start | **shodné** | **shodné** |  |
| `bitmap-font` | settled | **shodné** | **shodné** |  |
| `system-font-glyphs` | start | **shodné** | **shodné** |  |
| `system-font-glyphs` | settled | **shodné** | **shodné** |  |
| `crt-pipboy` | typed | 82.15 % | 0.77 % | WebGPU: s CRT efektem (reference je bez něj) |
| `crt-toggle` | crt | 99.99 % | 9.36 % | WebGPU: s CRT efektem; software: poznámka místo efektu |
| `crt-toggle` | clean | **shodné** | 9.26 % | WebGPU: s CRT efektem; software: poznámka místo efektu |
| `pointer-basics` | start | **shodné** | **shodné** |  |
| `pointer-basics` | settled | **shodné** | **shodné** |  |
| `pointer-paint` | start | **shodné** | **shodné** |  |
| `pointer-paint` | hover-clear | přeskočeno (vyžaduje vstup) | přeskočeno (vyžaduje vstup) |  |
| `pointer-drag-flick` | start | **shodné** | **shodné** |  |
| `pointer-drag-flick` | settled | **shodné** | **shodné** |  |
| `keyboard-input` | start | **shodné** | 0.27 % | software: popisek backendu v HUD |
| `keyboard-input` | settled | **shodné** | 0.27 % | software: popisek backendu v HUD |
| `snake-game` | crawl | 100.00 % | 2.25 % | WebGPU: s CRT efektem; software: poznámka místo efektu |
| `snake-game` | start | 99.97 % | 2.27 % | WebGPU: s CRT efektem; software: poznámka místo efektu |
| `input-map-remapping` | start | **shodné** | **shodné** |  |
| `input-map-remapping` | settled | **shodné** | **shodné** |  |
| `gamepad-input` | start | **shodné** | **shodné** |  |
| `gamepad-input` | touch | přeskočeno (vyžaduje vstup) | přeskočeno (vyžaduje vstup) |  |
| `any-input` | start | **shodné** | 1.58 % | software: popisek backendu v HUD |
| `any-input` | settled | **shodné** | 1.58 % | software: popisek backendu v HUD |
| `named-colors` | start | **shodné** | **shodné** |  |
| `named-colors` | settled | **shodné** | **shodné** |  |
| `basics-enhanced` | moving | 97.79 % | 0.80 % | WebGPU: s CRT efektem; software: poznámka |
| `basics-enhanced` | start | 98.01 % | 0.80 % | WebGPU: s CRT efektem; software: poznámka |
| `logo-lowres` | start | 97.50 % | **shodné** | WebGPU: s efekty (reference je bez nich) |
| `logo-lowres` | settled | 97.31 % | **shodné** | WebGPU: s efekty (reference je bez nich) |
| `keyboard-diagnostic` | start | **shodné** | 0.04 % | software: popisek backendu v HUD |
| `keyboard-diagnostic` | settled | **shodné** | 0.04 % | software: popisek backendu v HUD |
| `audio-basics` | playing | **shodné** | **shodné** |  |
| `audio-basics` | start | **shodné** | **shodné** |  |
| `music` | start | **shodné** | **shodné** |  |
| `music` | settled | **shodné** | **shodné** |  |
| `audio-buses` | start | **shodné** | **shodné** |  |
| `audio-buses` | settled | **shodné** | **shodné** |  |
| `synth-toy` | start | 0.10 % | 0.10 % | měřiče zvuku v overlay (stav AudioContext) |
| `synth-toy` | playing | přeskočeno (vyžaduje vstup) | přeskočeno (vyžaduje vstup) |  |
| `hypercube` | start | 0.44 % | 0.53 % | náhodný počáteční odstín čar (bez `?seed`) a debug panel |
| `hypercube` | settled | 2.55 % | 2.65 % | náhodný počáteční odstín čar (bez `?seed`) a debug panel |
| `random-basics` | start | **shodné** | 0.01 % | software: popisek backendu |
| `random-basics` | settled | **shodné** | 0.01 % | software: popisek backendu |
| `seeded-worlds` | start | 9.11 % | 10.15 % | náhodná semínka (bez `?seed`) |
| `seeded-worlds` | settled | 10.33 % | 11.19 % | náhodná semínka (bez `?seed`) |
| `coordinate-patterns` | start | **shodné** | **shodné** |  |
| `coordinate-patterns` | settled | **shodné** | **shodné** |  |
| `noise` | start | **shodné** | **shodné** |  |
| `noise` | settled | **shodné** | **shodné** |  |
| `palette-exposure-fade` | bright | 0.27 % | 0.31 % | debug panel: FPS a časy |
| `palette-exposure-fade` | start | 0.17 % | 0.21 % | debug panel: FPS a časy |
| `reduced-motion` | warp | 1.70 % | 1.62 % | náhodné hvězdy (bez `?seed`) |
| `reduced-motion` | cruise | 0.29 % | 0.29 % | náhodné hvězdy (bez `?seed`) |
| `bunnymark` | start | 0.14 % | 2.39 % | počítadlo FPS; software: popisek backendu |
| `bunnymark` | settled | 0.24 % | 2.50 % | počítadlo FPS; software: popisek backendu |
| `nine-slice-panels` | start | **shodné** | **shodné** |  |
| `nine-slice-panels` | settled | **shodné** | **shodné** |  |
| `test-state` | start | **shodné** | 2.84 % | software: popisek backendu v HUD |
| `test-state` | settled | **shodné** | 2.86 % | software: popisek backendu v HUD |

Tři pozice vyžadují vstup (najetí myší, dotyk, stisk klávesy) a srovnání je zatím přeskočí.

## Jak srovnání zopakovat

Dema na větvi `main` repozitáře BLIT386 jsou napřed před verzí 1.7.1 z npm (používají `BT.renderAt` a
`SpriteSheet.tileRect`, které vydaná 1.7.1 nemá). Engine je proto potřeba sestavit ze zdrojů:

```bash
git clone --depth 1 https://github.com/blit386/blit386 src-blit386
cd src-blit386 && bunx pnpm@11 install --frozen-lockfile --ignore-scripts
cd packages/blit386 && bunx pnpm@11 run build && cd ../../..

mkdir -p demos/node_modules demos/_shots
cp -r src-blit386/packages/demos/{src,public} demos/
cp src-blit386/packages/demos/_shots/poses.js demos/_shots/
echo '{"name":"demos","type":"module"}' > demos/package.json
ln -s "$PWD/src-blit386/packages/blit386" demos/node_modules/blit386

cd Blit386_ASCI
bun test/compare-shots.js --demos ../demos --backend webgpu --out ../shots-gpu
bun test/compare-shots.js --demos ../demos --backend software --out ../shots-sw
```

Skript spouští `blit-term --headless --dev --at <sekundy> --query embed&capture` pro každou pozici z `_shots/poses.js`
(stejné parametry jako stránka `/shots`). `--dev` je nutné, protože reference vznikly na dev serveru Vite (bez úvodní
obrazovky; `BT.renderAt` jinak zahodí efekty palety spuštěné během ní).

Srovnání proběhlo 17. 10. 2026 proti commitu `05979b7` repozitáře BLIT386 (engine 1.7.1+, reference z 16. 10. 2026).

## Vlastní hry

Starter hra z `create-blit386` (Eyssa) běží na obou backendech bez chyb. Hra s vlastním HTML rozhraním mimo canvas
(tlačítka v DOM) v terminálu své HTML neuvidí, protože `blit-term` vykresluje jen canvas. Viz [[Omezení a plány]].
