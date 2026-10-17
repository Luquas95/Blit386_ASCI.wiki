# Klávesnice a myš

BLIT386 čte klávesnici z událostí `keydown`/`keyup` na canvasu a pracuje s `KeyboardEvent.code` (fyzická klávesa:
`ArrowLeft`, `KeyA`, `Space`, `Digit1`...). `blit-term` čte stdin terminálu v raw režimu, rozebere escape sekvence
(`src/term/keys.js`) a posílá enginu stejné události, jaké by poslal prohlížeč (`src/term/input.js`). Událost postupně
„probublá“ přes canvas → kontejner → `body` → `document` → `window`.

## Dva režimy klávesnice

### Kitty keyboard protokol (přesný)

Při startu se `blit-term` zeptá terminálu (`ESC[?u`) a za dotaz přidá „plot“ (`ESC[c`, Device Attributes). Když
terminál odpoví na první dotaz, podporuje [kitty keyboard
protokol](https://sw.kovidgoyal.net/kitty/keyboard-protocol/) a `blit-term` zapne příznaky `15`:

| Bit | Význam |
| --- | --- |
| 1 | jednoznačné sekvence (Esc, Alt+klávesa, Ctrl+klávesa) |
| 2 | typ události: stisk, opakování, **puštění** |
| 4 | alternativní klávesy: **klávesa podle US rozložení**, tedy fyzická pozice |
| 8 | všechny klávesy jako escape sekvence, včetně samotných Shift/Ctrl/Alt |

Díky bitu 4 je `code` správně i na české klávesnici: klávesa, která píše `ě`, se hlásí jako `Digit2`, `z` na QWERTZ
jako `KeyY`. Přesně takhle to dělá prohlížeč.

Při ukončení se příznaky vrátí (`ESC[<u`).

### Náhradní režim (legacy)

Ostatní terminály (a tmux) posílají jen **znak nebo sekvenci při stisku** a při držení klávesy opakují stisk
(autorepeat). Puštění klávesy nehlásí vůbec. `blit-term` ho proto odhaduje:

```text
čas ─────────────────────────────────────────────────────────────▶
stisk   ▌                                    (jediný stisk)
keydown ▲
keyup                        ▲   po --repeat-delay (500 ms)

stisk   ▌        ▌ ▌ ▌ ▌ ▌ ▌                 (držení: systém začne opakovat)
keydown ▲        ▲ ▲ ▲ ▲ ▲ ▲   (repeat: true)
keyup                          ▲  --repeat-window (100 ms) po posledním opakování
```

- **První stisk** drží klávesu `--repeat-delay` ms. To má odpovídat prodlevě, po které systém začne opakovat.
  Kdyby byla kratší, při držení by klávesa na chvíli „pustila“, než začne autorepeat.
- **Každé opakování** posune puštění na `--repeat-window` ms po něm.
- **Modifikátory** (Shift, Ctrl, Alt) přicházejí jen jako příznak u klávesy, takže se `ShiftLeft` atd. stisknou a
  pustí spolu s ní.
- Jakmile přijde **první skutečné puštění** (kitty protokol), odhadování se pro zbytek běhu vypne.

Důsledek: jedno ťuknutí šipkou v plošinovce posune postavu o 0,5 s chůze. V menu to nevadí (`BT.isPressed` se
spustí jednou). Prodlevu autorepeatu systému zjistíš a přizpůsobíš takto:

```bash
gsettings get org.gnome.desktop.peripherals.keyboard delay     # GNOME, např. uint32 500
xset q | grep "auto repeat delay"                               # X11
bunx blit-term --repeat-delay 300                               # po zkrácení prodlevy v systému
```

## Rozložení klávesnice (jen náhradní režim)

V náhradním režimu přijde znak, ne klávesa. Kód klávesy se z něj odvodí podle `--layout`:

| `--layout` | Rozložení | Příklad |
| --- | --- | --- |
| `us` (výchozí) | anglické | `a` → `KeyA`, `!` → `Shift` + `Digit1` |
| `cz` | české QWERTY | `ě` → `Digit2`, `2` → `Shift` + `Digit2`, `ú` → `BracketLeft`, `ů` → `Semicolon` |
| `cz-qwertz` | české QWERTZ | navíc `z` → `KeyY`, `y` → `KeyZ` |

Znaky, které rozložení nezná, dostanou prázdný `code` a ignorují se (`key` se ale vyplní).

## Rozpoznávané klávesy

Písmena, číslice, interpunkce, `Space`, `Enter`, `Tab`, `Escape`, `Backspace`, šipky, `Home`, `End`, `PageUp`,
`PageDown`, `Insert`, `Delete`, `F1`–`F12` (v kitty režimu i `F13`–`F35`), numerická klávesnice (`Numpad0`–`Numpad9`,
`NumpadEnter`, `NumpadAdd`...; jen v kitty režimu), `ShiftLeft/Right`, `ControlLeft/Right`, `AltLeft/Right`,
`MetaLeft/Right` (v kitty režimu jako samostatné klávesy, jinak jen spolu s jinou klávesou).

Osamělý `Esc` se pozná podle 25ms pauzy (jinak by mohl být začátkem sekvence).

## Ukončení a fokus

- **`Ctrl+C`** vždy ukončí `blit-term` a obnoví terminál. Hra tuto kombinaci nedostane.
- `blit-term` zapne hlášení fokusu (`ESC[?1004h`). Když okno terminálu **ztratí fokus**, všechny držené klávesy a
  tlačítka myši se pustí a enginu přijde `blur`. Postava tak nezůstane běžet.

## Myš

`blit-term` zapne sledování myši v režimu SGR (`ESC[?1003h` + `ESC[?1006h`: kliky, tažení i pohyb bez tlačítka).

| Terminál hlásí | Engine dostane |
| --- | --- |
| stisk tlačítka (levé/prostřední/pravé) | `pointerdown` s `button` 0/1/2 a `buttons` |
| pohyb (s tlačítkem i bez) | `pointermove` |
| puštění | `pointerup` |
| kolečko nahoru/dolů (i do stran) | `wheel` s `deltaMode = 1` (řádky), krok 3 |
| Shift/Ctrl/Alt při kliknutí | `shiftKey`, `ctrlKey`, `altKey` |

Souřadnice se přepočítají z buňky terminálu na pixely canvasu. Do `BT.pointerPos()` tak přijde pozice ve hře.
Přesnost je jedna buňka, při zobrazení 1:1 tedy 1 pixel vodorovně a 2 pixely svisle (terminál neřekne, do které poloviny
znaku se kliklo, bere se horní). Při zmenšeném obrazu je přesnost odpovídajícně hrubší. Kliky mimo obraz se přitáhnou
k nejbližšímu okraji.

Myš vypneš přepínačem `--no-mouse`. Pak jde v terminálu normálně označovat text.

## Gamepad a dotyk

Terminál je nemá. `navigator.getGamepads()` vrací prázdný seznam a dotykové události nepřicházejí.
