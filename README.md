# BlindPatch, A Dispatch Access Mod

A screen reader mod that makes **Dispatch** (AdHoc Studio, Steam) fully playable without sight.

Made by Christopher Misterka, a blind gamer who played the whole game start to finish with it.

## What it does

BlindPatch speaks through NVDA, or Windows' built-in voice if no screen reader is running. It reads:

- Menus and settings
- Dialogue choices
- Quick-time events, with audio cues, so you still play them yourself
- The dispatch screen: every call, what skills it needs, and how your heroes compare
- Hero files, ranks and skill upgrades
- Hacking puzzles, with an optional auto-complete if you get stuck
- Audio descriptions of the story scenes, for all 8 episodes

## Requirements

- Dispatch on Steam (Windows)
- [UE4SS](https://github.com/UE4SS-RE/RE-UE4SS) experimental build, v3.0.1 experimental or newer, installed in `Dispatch\Dispatch\Binaries\Win64`
- NVDA recommended

## Install

1. Download [BlindPatch-v1.0.zip](https://github.com/TheBlindOni/BlindPatch/raw/main/BlindPatch-v1.0.zip) and extract it.
2. Copy the `BlindPatch` folder into `Dispatch\Dispatch\Binaries\Win64\Mods\`
3. Open `Mods\mods.txt` and add this line above the Keybinds line: `BlindPatch : 1`
   If there is a `mods.json`, also add `{ "mod_name": "BlindPatch", "mod_enabled": true }` to its list.
4. Start the game. You should hear "BlindPatch, A Dispatch Access Mod loaded."
   If you hear nothing, run `Start speech helper manually.bat` in the BlindPatch folder.

## Controls

All BlindPatch controller commands start by holding the left stick in (L3), so they never clash with the game.

| Hold L3, then | Keyboard | Does |
|---|---|---|
| Right stick up | F9 | Read the screen (on the dispatch map, every call, most urgent first) |
| Right stick down | F11 | Repeat the last thing said |
| Right stick left / right | F5 / F6 | Previous / next item |
| Right stick click | F4 | Use that item |
| Left trigger | F7 | Repeat dialogue choices |
| Left trigger, twice, in a hack | F3, twice | Auto-complete the hack |
| D-pad right | F8 | Spoken subtitles on or off |
| | F1 | Audio descriptions on or off |
| Tap L3 three times | F10 | Save a screen dump for bug reports |
| | Ctrl + Shift + M | BlindPatch settings menu |
| | Ctrl + Shift + B | Turn BlindPatch on or off |

The full guide is in `BlindPatch Controls and Quick Start.txt` inside the mod folder.

## Reporting problems

Save a screen dump (F10, or tap L3 three times) and open an issue on this page with your `BlindPatch_log.txt` attached.

## Credits

- Mod by Christopher Misterka
- Speech through [Tolk](https://github.com/ndarilek/tolk) and the NVDA controller client
- Built on [UE4SS](https://github.com/UE4SS-RE/RE-UE4SS)
- Dispatch is made by AdHoc Studio. This is a fan-made accessibility mod and is not affiliated with AdHoc Studio.
