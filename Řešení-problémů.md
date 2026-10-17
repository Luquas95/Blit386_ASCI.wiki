# Řešení problémů

Nejdřív se vždycky podívej do logu: `~/.local/state/blit-term/last.log` (engine a hra) a
`~/.local/state/blit-term/last.stderr.log` (nativní knihovny). Když hra zapíše chybu, `blit-term` po ukončení vypíše
poslední z nich a cestu k logu.

## Obraz

| Příznak | Příčina | Řešení |
| --- | --- | --- |
| barvy jsou divné, pruhované nebo jen pár odstínů | terminál neumí truecolor (nebo tmux bez `RGB`) | `--colors 256`, nebo v tmuxu `set -as terminal-features ",*:RGB"` |
| obraz je malý a rozmazaný | terminál je menší než hra | zmenšit písmo (`Ctrl+-`), maximalizovat okno, nebo hře dát menší `displaySize` |
| tenké čáry a text mizí | `--scale nearest` při zmenšení | výchozí `--scale average` |
| obraz bliká nebo se trhá | terminál neumí synchronizovaný výstup a nestíhá | jiný terminál (kitty, WezTerm, Ghostty, foot) nebo menší okno |
| po pádu zůstal terminál rozbitý (bez kurzoru, bez ozvěny) | proces byl zabit tvrdě (`kill -9`) | napiš naslepo `reset` a Enter |
| `blit-term needs an interactive terminal` | stdin nebo stdout není terminál (roura, přesměrování) | spustit přímo v terminálu, nebo použít `--headless` |
| černá obrazovka a hned konec | hra spadla při startu | `last.log`: chyba v `init()`, chybějící soubor (`Asset not found`) |

## Výkon

| Příznak | Příčina | Řešení |
| --- | --- | --- |
| nízké FPS, ve stavovém řádku vysoké `read` | GPU nestíhá, typicky `llvmpipe` s efekty | přístup ke GPU (`sudo usermod -aG render,video $USER`), nebo `--backend software` |
| vysoké `draw` | obří terminál nebo velké zmenšení | menší okno, `--scale nearest` je rychlejší |
| nízké FPS, nízké `read` i `draw` | terminál nestíhá číst výstup | jiný terminál, menší okno, `--fps 30` |
| stavový řádek ukazuje `llvmpipe` | proces nemá přístup k `/dev/dri/renderD128` | viz [[WebGPU a softwarový renderer]] |

## Klávesnice

| Příznak | Příčina | Řešení |
| --- | --- | --- |
| postava po ťuknutí jde půl sekundy | náhradní režim kláves, `--repeat-delay 500` | terminál s kitty protokolem, nebo kratší autorepeat v systému a `--repeat-delay` stejně |
| při držení klávesy postava na chvilku zastaví | `--repeat-delay` je kratší než prodleva autorepeatu systému | zvýšit `--repeat-delay` |
| čísla na české klávesnici nefungují | náhradní režim, rozložení `us` | `--layout cz` nebo `--layout cz-qwertz` |
| Y a Z jsou prohozené | QWERTZ v náhradním režimu | `--layout cz-qwertz` |
| klávesa zůstala „držená“ | okno ztratilo fokus a terminál to nehlásí | kliknout do okna a klávesu zmáčknout a pustit; stejně se pustí po `--repeat-delay` |
| Esc reaguje pomalu | čeká se 25 ms, jestli nejde o začátek sekvence | to je záměr |
| hra nedostane Ctrl+C | `Ctrl+C` je vyhrazené pro ukončení | jinou klávesu |

## Myš

| Příznak | Příčina | Řešení |
| --- | --- | --- |
| myš nereaguje | terminál neumí SGR myš, nebo `--no-mouse` | jiný terminál; v tmuxu `set -g mouse on` |
| nejde označit text | `blit-term` zachytává myš | `--no-mouse`, nebo Shift + tažení (většina terminálů) |

## Zvuk

Viz [[Zvuk]], oddíl *Když zvuk nehraje*.

## Instalace

| Příznak | Příčina | Řešení |
| --- | --- | --- |
| `Cannot find package 'blit386'` | hra nemá engine v `node_modules` | ve složce hry `bun install` |
| `WebGPU module failed to load` | chybí binárka Dawnu pro tvůj systém nebo architekturu | `--backend software`; nahlásit issue |
| `Blocked 1 postinstall` při instalaci | Bun blokuje skript balíčku `webgpu`; ten jen na macOS maže příznak karantény (`xattr`) z binárky Dawnu | na Linuxu nevadí; na macOS, když se Dawn nenačte: `bun pm trust webgpu` |
