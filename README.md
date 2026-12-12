# Vodka Runtime Fix

## What is this?

A small fix for Vodka when it's installed through the **Americas Launcher** and doesn't start, or starts but has no DLSS Frame Generation.

The launcher only built `vodka.exe` for me. The folders it needs next to it were missing:

- `D3D12`: without it the game doesn't start (log says `no D3D12 device` and `0x887E0003`)
- `dlss`: without it there's no DLSS upscaling
- `streamline`: without it there's no DLSS Frame Generation

`Fix-Vodka.bat` installs all three for you.

## How to use

1. Install Vodka in the Americas Launcher and close the game
2. Download `Vodka-Runtime-Fix.zip` from [Releases](../../releases) and extract it
3. Double-click `Fix-Vodka.bat` and wait until it says **DONE** (it downloads a few hundred MB)
4. Start the game and press **F10**
5. Set **Upscaler** and **Frame generator** to `dlss`, and **Frame generation** to `2x` or `3x`

## Is it safe?

There are no DLLs in here. The .bat only starts the download script that already comes with Vodka. It gets the files from Microsoft and NVIDIA and verifies them. Your saves and settings are not touched. Right-click the .bat and choose **Edit** to see what it does.

## FAQ

**My saves are gone!**
Vodka uses its own save folder. Close the game and **copy** (don't move) the `saves` folder from your LarpCity folder `data\7952987A` to `%LOCALAPPDATA%\larp\data\7952987A`. If there already is a `saves` folder, back it up first.

**The image looks soft**
Press F10 and set **Upscaler mode** to `quality` or `balanced`.

**It stopped working after a Vodka update**
Run `Fix-Vodka.bat` again.

**Which cards work?**
NVIDIA RTX only. DLSS Frame Generation needs RTX 40/50. RTX 20/30 also needs the MFG Unlocker, which is not included and which I haven't tested.

**I'm on CNF / LarpCity**
Use my other fix: https://github.com/Cookie33233/CNF-Framegen-lag-fix

## Tested with

RTX 5080, Ryzen 7 9850X3D, 32 GB RAM, Vodka v0.6.3

All credit for Vodka goes to its developers. This is not an official Vodka project.
