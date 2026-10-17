# Zvuk

BLIT386 přehrává zvukové efekty (`BT.soundPlay`) a hudbu (`BT.musicPlay`) přes Web Audio API: `AudioContext`, zesilovače
(`GainNode`) pro sběrnice hudby a efektů, stereo panorama, analyzátory pro měřiče a `decodeAudioData` pro soubory WAV
a další formáty.

`blit-term` nastaví jako globální třídy z [`node-web-audio-api`](https://github.com/ircam-ismm/node-web-audio-api),
implementace Web Audio v Rustu pro Node. Funguje i v Bunu. Zvuk jde do výchozího výstupu systému (PipeWire,
PulseAudio, ALSA; na macOS CoreAudio).

## Zvuk čeká na hráče

Prohlížeče nepustí zvuk, dokud uživatel neklikne nebo nezmáčkne klávesu, a BLIT386 to dodržuje (viz `docs/audio.md` ve
hře). V terminálu platí totéž: zvuk se odemkne prvním stiskem klávesy nebo kliknutím myší. `BT.musicPlay` zavolaná
dřív se zapamatuje a začne hrát po odemčení, `BT.soundPlay` před odemčením se zahodí. Hra se chová stejně jako v
prohlížeči.

## Přepínače

| Přepínač | Co se stane |
| --- | --- |
| (nic) | zvuk hraje do reproduktorů |
| `--mute` | `AudioContext` existuje a běží (měřiče, časování, `onended` fungují), ale výstup jde do zařízení „none“ |
| `--no-audio` | žádné `AudioContext`. Engine zapíše do logu `Failed to create the audio context` a hra běží potichu |
| `--headless` | jako `--mute` |

## Když zvuk nehraje

1. Zmáčkl jsi už nějakou klávesu? (odemčení)
2. Je v logu `[blit-term] Audio: node-web-audio-api`? Pokud je tam `Audio disabled`, nativní modul se nenačetl
   (chybějící knihovny ALSA: `sudo apt install libasound2t64`).
3. Chyby zvukového backendu jsou v `~/.local/state/blit-term/last.stderr.log`.
4. Přes SSH zvuk hraje na vzdáleném počítači, ne u tebe.
