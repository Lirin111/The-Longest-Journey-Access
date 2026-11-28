# The Longest Journey Access

The Longest Journey Access makes The Longest Journey (Funcom, 1999) fully playable for blind and visually impaired players. You play the whole game, from the prologue to the end credits, with the keyboard only, and everything is spoken through your screen reader.

It is a modified version of ScummVM 2026.4.0 with an accessibility layer added to its Stark engine. Your game files are not changed and are not included: you need your own copy of the game.

## What it does

- Every text the game shows is spoken: subtitles, dialogue choices, hotspot names, actions, the inventory, all menus, saved game slots, April's diary, the conversation log and confirmation dialogs.
- Every hotspot a mouse player can click is reachable from the keyboard, with its name, its position on screen, and every action the mouse can perform. Exits, people and objects can be filtered.
- Locations, characters, objects and puzzles have extra spoken descriptions, written for this project. Puzzles that are purely visual get spoken positions and hints, so they can be solved without seeing the screen.
- All cutscenes have audio descriptions, timed to the video.
- The Book of Secrets, the bonus content unlocked after finishing the game, is accessible too, including descriptions of all 25 concept art pictures.
- Works with NVDA, JAWS and System Access through the Tolk library. Without a screen reader, the Windows voice (SAPI) is used.

## Languages

The accessibility texts and all descriptions are available in every language the game was released in: English, German, French, Spanish, Italian, Polish, Russian, Czech, Hungarian, Norwegian, Dutch, Swedish and Hebrew. The language of your copy of the game is detected automatically. The installer itself is also available in all 13 languages.

The Steam edition is in English only. The GOG edition contains English and Polish, both with full text and voices. For other languages, the included README explains how to play with text and voices in your own language, using an original boxed version or a community language patch.

## Requirements

- Windows 10 or 11, 64-bit.
- Your own copy of The Longest Journey: the GOG or Steam edition, or an original boxed version.
- A screen reader, or the Windows voice.

## Download and installation

1. Open the Releases page of this repository and download the zip of the latest release, for example TLJAccess-v1.1.zip.
2. Unpack the zip. It contains TLJAccess-Setup.exe and README.html.
3. Run TLJAccess-Setup.exe. Choose the language of the installer, then the folder of your game (the folder that contains the file x.xarc), then the folder where the accessible game should be installed. To update, run the newer setup and choose the same folders: your settings and saved games are kept.
4. Start the game with the shortcut the installer creates on the desktop and in the Start menu.

Read README.html for the full list of keys, settings and tips. In the game, Shift+F1 speaks the keys you can use on the current screen.

## A few keys

- Tab and Shift+Tab, or the Left and Right arrows: move between hotspots.
- Up and Down arrows: choose an action. Enter: perform it. Enter twice: April runs.
- D: describe the location. Shift+D: describe the current hotspot.
- I: inventory. L: location name and number of hotspots and exits.
- R: repeat the last spoken line. Comma and Period: go back and forward through what was said.
- Shift+F1: help for the current screen.

## Licence and source code

ScummVM and this modified version are free software under the GNU General Public License version 3 or later. As the licence requires, the complete source code of the program is offered as a separate download in each release, next to the installer. It is based on ScummVM from github.com/scummvm/scummvm. Tolk is licensed under the GNU Lesser General Public License version 3 and is loaded at runtime; its source is at github.com/dkager/tolk.

This project is not affiliated with Funcom or the ScummVM team. The ScummVM team does not provide support for this modified version. The Longest Journey is a trademark of its owners.

## Feedback

Please report anything that is not spoken, cannot be reached, or blocks you, on the Issues page of this repository.
