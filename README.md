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
- [UE4SS](https://github.com/UE4SS-RE/RE-UE4SS/releases/tag/experimental-latest), the experimental build (v3.0.1 experimental or newer).
- NVDA recommended. Without a screen reader, the mod uses Windows' built-in voice.
- A controller is recommended (any kind), but everything also works from the keyboard.

### Finding the game folder

In Steam, open your Library, select Dispatch, open its context menu (Shift+F10 or the Applications key), choose Manage, then Browse local files. The folder you want is `Dispatch\Binaries\Win64` inside it. On most computers that is:

`C:\Program Files (x86)\Steam\steamapps\common\Dispatch\Dispatch\Binaries\Win64`

## Install

### Easiest: Accessibility Mod Manager (beta)

BlindPatch is on Amethyst's [Accessibility Mod Manager](https://github.com/RealAmethyst/AccessibilityModManager). In the manager, open the Authors tab, choose Sources, add **TheBlindOni**, then install BlindPatch for Dispatch. It includes UE4SS, so that one install is all you need. It is listed as a beta for now.

### By hand

#### Step 1: UE4SS (skip if you already have it)

1. On the [UE4SS experimental-latest page](https://github.com/UE4SS-RE/RE-UE4SS/releases/tag/experimental-latest), open the Assets list and download the newest zip whose name starts with `UE4SS_v3` (the one starting with `zDEV` is for mod makers).
2. Extract everything in it straight into the `Win64` folder above, so `dwmapi.dll` sits in `Win64` next to the game's .exe file.
3. Start the game once and quit. This finishes UE4SS's setup.

Newer UE4SS builds put their `Mods` folder inside a `ue4ss` folder (`Win64\ue4ss\Mods`); older ones put it straight in `Win64\Mods`. Wherever your `Mods` folder is, that is the one to use below. BlindPatch works in either.

#### Step 2: BlindPatch

1. Download [BlindPatch-v1.0.zip](https://github.com/TheBlindOni/BlindPatch/raw/main/BlindPatch-v1.0.zip) and extract it.
2. Copy the `BlindPatch` folder into that `Mods` folder.
3. Open `mods.txt` in the same `Mods` folder and add this line above the Keybinds line: `BlindPatch : 1`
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
| D-pad left | F7 | Repeat dialogue choices |
| D-pad up | Ctrl + Shift + M | BlindPatch settings menu |
| (no L3) Click right stick twice | Ctrl | Stop the screen reader talking |
| | 1 to 4 | Pick a dialogue choice |
| | Ctrl + Shift + B | Turn BlindPatch on or off |

The full guide is in `BlindPatch Controls and Quick Start.txt` inside the mod folder.

## If something goes wrong

- **No speech at all:** run `Start speech helper manually.bat` in the BlindPatch folder while the game is running.
- **Nothing happens when the game starts, not even the loaded message:** check that UE4SS is the experimental build and that `BlindPatch : 1` is in `Mods\mods.txt`.
- **The mod gets in the way:** press Ctrl + Shift + B to turn it off, and again to turn it back on.

## Reporting problems

Save a screen dump (F10, or tap L3 three times) and open an issue on this page with your `BlindPatch_log.txt` attached.

## Credits

- Mod by Christopher Misterka
- Speech through [Tolk](https://github.com/ndarilek/tolk) and the NVDA controller client
- Built on [UE4SS](https://github.com/UE4SS-RE/RE-UE4SS)
- Dispatch is made by AdHoc Studio. This is a fan-made accessibility mod and is not affiliated with AdHoc Studio.
