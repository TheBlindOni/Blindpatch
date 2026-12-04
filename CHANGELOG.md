# BlindPatch change log

BlindPatch, A Dispatch Access Mod. Made by Chris with Claude.
All times are US Central. Newest changes are at the top.

Each entry: version and time, why, what changed for the player, how (files and the idea), result (filled in after testing), lessons.

## Beta 4 (main.lua version 56), Thursday December 3 2026, 6:35 PM

**Why:** Chris: "Can we make the mods recognize the controller type that is plugged in? So that a Xbox controller won't be given PS5 commands and vice versa?" Then: "give it some love too."

**What changed:**
- BlindPatch now says your controller's own button names. On a PlayStation controller: Cross, Circle, Square, Triangle, L1, R1, L2, R2, L3, R3, Options button. "Hold the left stick in" becomes "Hold L3". On Xbox and other controllers: A, B, X, Y, and the rest stay as they were (left bumper, right trigger, Menu button).
- New first item in the BlindPatch settings menu, "Button names": automatic, PlayStation, Xbox, or numbers like "button 1" (the old way).
- Quick Start and README explain this.

**How:**
- The mod (main.lua) still speaks neutral names like "button 1". The speech helper (BlindPatchSpeech.ps1) swaps them just before speaking, so every line is covered in one place, including the quick-time events and the game's own button hints.
- The helper looks for a Sony device (vendor 054C) with Windows' device list when the game starts. Found means PlayStation names; not found means Xbox names. It logs "Controller: ..." in speech_helper_log.txt.
- main.lua: `padNames` setting (0 automatic, 1 PlayStation, 2 Xbox, 3 numbers), menu item with named choices, sends "#PAD:n" to the helper with the volume settings at start and whenever it changes.
- Tested here before install: Lua syntax check, PowerShell syntax check, and the swapping run on real BlindPatch lines in all three modes.

**Result:** not tested in the game yet.

**Lessons:** BlindPatch already used neutral button numbers, so this was one small swap in the speech helper instead of edits all over the mod.

## Beta 3, Wednesday December 2 2026, late evening

**Why:** Chris asked for the line "Silly Jack Sparrow, pirates cannot use this mod."
**What changed:** a pirated copy hears that line first.

## Beta 2, Wednesday December 2 2026, evening

**Why:** Chris: make sure no pirated copies can use the mods.
**What changed:** BlindPatch only runs on the Steam copy of Dispatch. The speech helper checks steam_api64.dll for Valve's signature and looks for crack files.
