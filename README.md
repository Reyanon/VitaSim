<p align="center">
  <img src="vita/vitasim-logo.png" width="420" alt="VitaSim">
</p>

<div align="center">
  <video src="https://github.com/user-attachments/assets/c03520a9-d736-4b85-93a1-ac1cd0078a6a" controls width="720"></video>
  <p><a href="https://youtu.be/OS17Av9fnv4">Watch on YouTube</a></p>
</div>

<br>

<div align="center">
  <img width="960" height="544" alt="2026-11-24-173219_1" src="https://github.com/user-attachments/assets/917b311f-223a-4421-afa4-1e17489b7be2" />
</div>

<h1 align="center">VitaSim</h1>

<p align="center">
  <b>A port of The Sims 1 (PC) to the PlayStation Vita</b><br>
  plays every complete PC edition, with all expansion packs, from your own game files<br>
  clean-room C99 &middot; SimAntics interpreter &middot; isometric renderer on vitaGL
</p>

<p align="center">
  <a href="https://github.com/Reyanon/VitaSim-NX"><b>&#127918; Looking for the Nintendo Switch version? &rarr; Reyanon/VitaSim-NX</b></a><br>
  <sub>VitaSim NX is released together with VitaSim, with the same version numbers.</sub>
</p>

> **VitaSim is a port of The Sims 1 for PC to the PS Vita.** It works with every complete edition of the PC game: **The Sims Legacy Collection** (Steam / Epic Games Store),
> **The Sims Complete Collection**, and the earlier all-in-one editions. Copy the files of your own
> installed game; VitaSim contains no game files.

---

> The VitaSim logo is an original design inspired by The Sims. VitaSim is a fan project. It is not affiliated
> with, endorsed or sponsored by Electronic Arts or Maxis. The Sims is a trademark of Electronic Arts Inc.
> VitaSim contains no game files. To play, use your own installed copy of **The Sims Legacy Collection** (Steam / Epic
> Games Store), **The Sims Complete Collection** or an earlier complete edition, and copy its files to the Vita.

## Table of Contents

1. [Introduction](#1-introduction)
2. [Status](#2-status)
3. [Requirements](#3-requirements)
4. [Installation](#4-installation)
5. [Controls](#5-controls)
6. [Known Issues](#6-known-issues)
7. [License and Credits](#7-license-and-credits)
8. [Support](#8-support)

---

## 1. Introduction

VitaSim is a port of The Sims 1 (PC) to the PS Vita: a new engine, written from scratch for the PS Vita, that plays The Sims (2000) from the files of your
own copy of the game (Legacy Collection, Complete Collection or an earlier complete edition). It aims to look and behave as closely as possible to the original PC game.

Two interfaces, switchable at any time in Settings > Basic (chosen on the first start, with a preview of both):

- **VitaSim UI** - a touch-first interface made for the Vita's screen: large buttons on the screen edges, status
  panels that can become movable windows, a fast item shelf for Buy and Build mode (categories, favourites,
  recent items, custom content, eyedropper, place again) and an eye button that hides the interface. Its
  neighbourhood is a full-screen, scrollable map with a top bar, lot cards, the family bin and its own
  Create-A-Family / Create-A-Sim screens; its size can be set to 100 / 115 / 130 % (Settings > Graphics > New UI size).
- **Original** - the original screens drawn 1:1 at 800x600 on the Vita's 960x544 display with a scrollable lot view.

Both are controlled with the Vita's buttons, sticks and touch screen.

## 2. Status

The port of The Sims 1 (PC) is playable from the neighbourhood through every expansion pack's areas (Downtown, Vacation Island, Old Town,
Studio Town, Magic Town), with live, buy and build modes, Create-A-Family, the family bin, the photo album,
saving and loading.

- 60 fps by default (30 fps can be chosen in Options > Graphics), using all four CPU cores.
- 17 languages: English, French, German, Italian, Spanish, Dutch, Danish, Swedish, Norwegian, Finnish,
  Portuguese, Polish, Japanese, Korean, Simplified Chinese, Traditional Chinese and Thai, plus Vietnamese with the
  translation pack. Korean, Japanese and Chinese use the Vita's system font, Thai the game's own Thai font; text the
  game has no translation for is shown in English.
- The app checks GitHub for new releases and can update itself.

This is a work in progress: see [Known Issues](#6-known-issues).

## 3. Requirements

- A PS Vita with HENkaku / Ensō and VitaShell.
- `ur0:data/external/libshacccg.suprx` (the runtime shader compiler used by vitaGL).
- Your own copy of The Sims for the PC (not included), any complete edition:
  - **The Sims Legacy Collection** (Steam / Epic Games Store),
  - **The Sims Complete Collection**,
  - or an earlier all-in-one edition of the game with its expansion packs.
- About 2.5 GB free on the memory card for your installed files.

## 4. Installation

The port runs on the files of your own installed copy of The Sims 1 for PC; nothing of the game is included.

1. Download `VitaSim_vX.Y.Z.vpk` from the [latest release](../../releases/latest) and install it with VitaShell. **You only need the VPK**: the release's `lgpl-sources` and `relink-kit` zips are there for the LGPL licence of vitaGL / vitaShaRK (see [NOTICES.md](NOTICES.md)).
2. Copy the files of your own installation (Legacy Collection, for example
   `C:\Program Files (x86)\Steam\steamapps\common\The Sims Legacy Collection`; Complete Collection and the earlier disc editions, for example
   `C:\Program Files (x86)\Maxis\The Sims`) to `ux0:data/vitasim/` on the Vita, keeping the folder layout: `GameData`, `UIGraphics`, `SoundData`, `Music`, `ExpansionShared`,
   `ExpansionPack` ... `ExpansionPack7`, `Downloads`, the `Template*` folders and `UserData`
   (`UserData2` ... `UserData8` for the other neighbourhoods). `Sims.exe` is not needed.
   Optional: some lines have no translation in the game files of non-English editions and are shown in English;
   `VitaSim-vX.Y.Z-translations.zip` from the same release fills them in (unzip it to `ux0:`, it adds `ux0:data/vitasim/lang/`).
   The pack also adds Vietnamese (with its font) to Settings > Language.
3. Start VitaSim. The first start builds a few caches and takes longer.

### Fonts

No font files are needed. VitaSim draws text with the game's own bitmap fonts, a free stand-in (Comic Neue,
SIL OFL 1.1) and the Vita's built-in system fonts for Korean, Japanese and Chinese. Font files in a
`ux0:data/vitasim/Fonts/` folder are not used.

### Custom content (optional)

Custom objects, skins, walls and floors (CC) go into `ux0:data/vitasim/Downloads/`, as on the PC: copy your PC game's
`Downloads` folder (subfolders are fine). The next start indexes them once; they then appear in Buy and Build mode.
With a large folder (thousands of files) the first start and the first lot take a few minutes; later starts are quick.
Hacks that replace game files go where their readme says (usually `GameData/Objects/` or `ExpansionShared/`), as on the PC.

Saves are written to `ux0:data/vitasim/UserData*` in the original format, so they are compatible with the PC
game: the `UserData` folders (neighbourhoods, houses, families) can be copied from the PC to the Vita and back.
On the PC the Legacy Collection keeps them in `C:\Users\<you>\Saved Games\Electronic Arts\The Sims 25\`
(`UserData`, `UserData2` ... `UserData8`), not in the game's install folder (that one only holds the starting
neighbourhood). Other editions (Complete Collection etc.) keep them in `Maxis\The Sims\UserData*`.
To move a neighbourhood, fully close VitaSim and replace the whole `UserData` folder on the other side (copy the
whole folder, not single house files: the houses and `Neighborhood.iff` belong together).

**Moving a single family** works as in the PC game: families are exported as `.FAM` files to the neighbourhood's
`Export` folder (after Create-A-Family, eviction or import; VitaSim also has an Export Family button in the family
bin). To bring a family over, copy its `.FAM` file into `ux0:data/vitasim/UserData/Import/` (or from the PC's
`UserData\Export` folder into the Vita's `Import` folder), open that neighbourhood and press the Import button; one
"Import Family" box appears per file. A family exported with its house moves in on its old lot number. The other
neighbourhoods' `Export` files are offered too.
Port settings are in `ux0:data/vitasim/UserData/VitaOptions.txt`.

**Updating:** when a newer release is out, the app offers it on the neighbourhood screen (Install / Skip this
version / Later); Settings > Basic > Check for updates works on a lot too, and asks to save the game first. It
downloads the package, exits, and the update is in place the next time you start it.
You can also install the new VPK with VitaShell. Your saves and settings stay in `ux0:data/vitasim/`.

## 5. Controls

| Input | Action |
|---|---|
| Left stick / touch drag | Move the cursor / scroll the lot (assignable in Settings) |
| Cross | Click (confirm button; can be swapped with Circle in Settings) |
| Circle | Back / cancel |
| D-pad | Zoom and rotate (assignable); moves the highlight in menus and pie menus |
| L / R | Floor up-down / wall mode |
| Triangle / Square | Held modifiers for build tools (the original's Ctrl / Shift); Triangle sells the object in hand |
| SELECT | Next game speed |
| START | Pause |
| PS button (or SELECT + START) | Settings: language, controls, graphics, family helpers, cheats, About |

**Touch: direct or trackpad** (switch with the first button of the VitaSim UI's bottom bar, or in Settings > Controls).
Direct touch: tap and drag on the screen itself. Trackpad mode: one finger moves the cursor and taps to click,
two fingers right-click or drag to scroll, three fingers rotate (swipe left/right) and change floors (swipe
up/down); the interface's own buttons and panels stay direct touch. In both modes, pinch with two fingers to zoom.

**Bluetooth mouse and keyboard** (pair them in the Vita's settings; the keyboard is tested, the mouse not yet on a real device): the PC game's controls — right click, hold the
right button to scroll, wheel to zoom, F1-F5 modes, Ctrl+S to save, and typing in name fields.

In dialogs the confirm button answers OK / Yes and the back button No / Cancel.

## 6. Known Issues

VitaSim is a work in progress. Occasional short hitches remain, mostly in the first minute after a lot opens.

**Weather hacks may be too slow to play on the Vita.** Custom content that adds weather to lots (for example the
Weathercast package: rain / fog starters that fill the lot with hundreds of cloud objects) runs a lot of game script
every tick; on the Vita a lot with active weather can drop to a few frames per second. If a lot becomes very slow,
remove the weather hack's folder from `ux0:data/vitasim/Downloads/`.

Please report problems on the [issue tracker](https://github.com/Reyanon/VitaSim/issues): what you did, on which lot,
and a screenshot if you can.

## 7. License and Credits

VitaSim, the PS Vita port of The Sims 1 (PC), is closed source. The parts by others and their licences are listed in [NOTICES.md](NOTICES.md); the
licence texts are in [LICENSES](LICENSES).

The Sims, its files and artwork are the property of Electronic Arts Inc. and are not part of this project.

## 8. Support

If you enjoy VitaSim, you can support its development on [Patreon](https://www.patreon.com/Reyanon) or Ko-fi:

<a href="https://ko-fi.com/reyanon"><img src="https://ko-fi.com/img/githubbutton_sm.svg" alt="Support me on Ko-fi"></a>
