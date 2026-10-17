# Omezení a plány

## Co nejde (a proč)

| Omezení | Proč |
| --- | --- |
| rozlišení omezené velikostí terminálu | jeden znak = 1x2 pixely; 320x240 potřebuje 320x120 znaků |
| v běžných terminálech se puštění klávesy jen odhaduje | terminál bez kitty protokolu puštění nehlásí |
| gamepad, dotyk, náklon zařízení | terminál je nemá |
| HTML rozhraní mimo canvas | `blit-term` nemá layout ani CSS, vykresluje jen canvas |
| `localStorage` / `sessionStorage` | Bun je nemá; hra je musí ošetřit (`try/catch`) |
| schránka, fullscreen, zámek orientace, Wake Lock | v terminálu nemají smysl, engine je bez nich přeskočí |
| `prefers-reduced-motion` | `matchMedia` vždy vrací `matches: false` |
| Vite specifika (`import.meta.env`, `import.meta.glob`, `?url`, `?raw`) | hra běží v Bunu, ne přes Vite; `import.meta.env` v Bunu ukazuje na proměnné prostředí |
| `import.meta.hot` / hot reload | změna kódu znamená restart `blit-term` |
| přesnost myši | jedna buňka terminálu; svisle se nerozliší horní a dolní polovina znaku |

## Možné další kroky

- **Grafický protokol kitty / Sixel**: skutečné pixely místo půlbloků v terminálech, které to umí. Obraz 1:1 i v malém
  okně, ale vyšší datový tok.
- **Sledování souborů a restart** při změně `src/` (náhrada za hot reload).
- **Volby Dawnu na příkazové řádce** (`--gpu-adapter`, `--gpu-backend`).
- **Snímek obrazovky klávesou** (např. F12 → PNG přes `BT.captureFrame`).
- **Srovnání pozic se vstupem** v `compare-shots.js` (najetí myší, dotyk, klávesy podle `_shots/poses.js`).
- **Ověření na macOS** a v dalších terminálech.
- **Gamepad** přes knihovnu pro Linux evdev (`/dev/input/js*`).

Nápady a chyby patří do [issues](https://github.com/Luquas95/Blit386_ASCI/issues).
