# Princess Maker 4 (PS2 & PC)

A [Translator++](https://dreamsavior.net/docs/translator/) add-on for translating and modding both the Japanese PlayStation 2 (`SLPM_659.36`) and Windows PC (2005) releases of *Princess Maker 4*.

> **Legal notice & ownership requirement:** No game files, ROMs, ISOs, or BIOS files are included, hosted, or linked in this repository or its releases. **You must legally own a copy of *Princess Maker 4*** (`SLPM_659.36` for PS2 or the 2005 Japanese PC release) and supply your own clean dump.
>
> Looking to play in English? Download the PS2 binary delta patch (`.xdelta`) from **[Releases (`patch-en-v1.0.0`)](https://github.com/Retromon-chan/tpp-pm4Ps2/releases/tag/patch-en-v1.0.0)** and follow the **[How to patch](#english-patch-ps2)** guide below.

![Princess Maker 4 title screen with the English main menu][cover]

## Why

I’ve found that the AI-assisted MCP tools and skills in [Translator++](https://dreamsavior.net/docs/translator/) make retro game translation much faster and more affordable. I built this add-on so I could translate *Princess Maker 4* myself, write natural English without fighting Japanese byte limits, and leave the door open for other languages and artwork mods.

The add-on handles PS2 disc structures, G2 bytecode relocation, PC GCEX archives, SPD/TIM2 texture sheets, and native name-entry tables automatically—so anyone who wants to localize the game or mod its graphics can focus on writing and art instead of binary patching.

## Sample

<!-- To enable GitHub's native inline video player, open README.md in the GitHub web editor and drag showcase/english-sample.mp4 (8.8 MB) here -->
[![Watch the English gameplay sample (MP4, 8:46)][video-thumb]][video]

[Watch / Download the English gameplay sample (MP4, 8:46)][video]

![Patricia speaking natural English in her bedroom with full English UI and stats][dialogue]

### 12-character English names (“Patricia Hywell”)

Enable the optional PS2 English keyboard on export to replace the kana screens with **ABC / abc**, digits, and punctuation. Its 12-character mode supports up to **12 half-width characters each** for both surname and given name—so you can use the daughter’s official name, **Patricia Hywell**, and see it carried into the status panel, save slots, and dialogue.

| Status screen (`Patricia Hywell`) | 12-character English name entry |
| --- | --- |
| ![English status screen displaying Patricia Hywell and localized stat labels][status] | ![Name-entry screen with Patricia Hywell entered on the 12-character English keyboard][name-entry] |

### Relaxed text budgets & automatic multi-page messages

You don’t have to cram or abbreviate English to fit the original Japanese byte length. The writer relocates the G2 script bytecode, updates every internal offset, and enlarges the PS2 text and item-list buffers automatically—allowing up to **360 bytes per dialogue row** (~3 pages of English) while keeping the ISO size unchanged.

*Princess Maker 4* displays **3 lines per dialogue box**. Whenever a translation runs longer than 3 lines, export automatically creates a new page with the same speaker preserved—the player simply presses a button to continue reading.

| Page 1 (3 lines fill the box) | Page 2 (auto-created continuation) |
| --- | --- |
| ![Leron speaking on page 1 with three full lines and the continue heart prompt][multipage-1] | ![Leron continuing seamlessly on page 2 with the same speaker plate and portrait][multipage-2] |

### Supports both PS2 and PC releases

One add-on covers both the PlayStation 2 disc and the 2005 Japanese Windows release, using the same script relocation, relaxed byte budgets, automatic multi-page splitting, and `{{daughter}}` / `{{father}}` runtime name placeholders.

| Feature | PS2 (`SLPM_659.36`) | PC (2005 Japanese) |
| --- | --- | --- |
| Story, choices, items & relaxed byte budgets | Yes | Yes |
| Automatic multi-page dialogue (> 3 lines) | Yes | Yes |
| Enlarged text windows & 5-row shop item buffer | Automatic | Not needed (pixel box) |
| Save / memory-card / system prompts (`SLPM_659.36`) | Yes | — |
| 12-character English name-entry keyboard | Optional (Inject) | — |
| Graphical UI & all 1,263 CG/sprite sheets | Yes (PNG / Krita) | — |
| Safe non-destructive output | Separate `.translated.iso` | Rebuilds `script` (keeps `script.orig_backup`) |

## English Patch (PS2)

### Disclaimer

* **Unofficial, free, non-commercial fan translation:** This patch is not affiliated with, endorsed by, or connected to GAINAX, GeneX, CyberFront, Bliss Brain, Sony, or Dreamsavior.
* **You must own the game:** To use this patch, you must legally own an original Japanese PlayStation 2 copy of *Princess Maker 4* (`SLPM_659.36`) and dump your own clean ISO from your disc.
* **Delta patch only — no copyrighted game data:** Releases contain only an `xdelta3` binary difference file (`.xdelta`) and documentation. No ROMs, ISOs, game executables, BIOS files, or copyrighted game assets are distributed or linked here. Do not ask for or share links to pirated copies.

### Download

Download `Princess-Maker-4-PS2-English-Patch-v1.0.0.zip` from **[Releases (`patch-en-v1.0.0`)](https://github.com/Retromon-chan/tpp-pm4Ps2/releases/tag/patch-en-v1.0.0)**.

### Required base ISO

Verify that your legally dumped Japanese PS2 DVD ISO matches this clean Redump image before patching:

| Field | Value |
| --- | --- |
| Disc ID / Serial | `SLPM_659.36` (`SLPM-65936`) |
| Exact size | `1,379,336,192` bytes |
| CRC32 | `10b7d297` |
| MD5 | `17ddec2ce540be058a92b45195de9f14` |
| SHA-1 | `b02fd6f6c1066a649a8f069ed4cdc53951164d56` |
| SHA-256 | `c859012152ad35216bbf6cf964e16dc0c37f454a2d6f8731f41e91054b8dc522` |

> **Compressed images:** If your dump is stored as `.chd`, `.gz`, `.zip`, or `.7z`, decompress it back to a raw `.iso` before patching. You can recompress the patched `.iso` to `.chd` afterward.

### How to patch

#### Option 1 — Delta Patcher (Recommended GUI, Windows / Linux / macOS)

1. Download **Delta Patcher** from its official releases page: [marco-calautti/DeltaPatcher](https://github.com/marco-calautti/DeltaPatcher/releases).
2. Extract `Princess-Maker-4-PS2-English-Patch-v1.0.0.zip` so `Princess-Maker-4-PS2-English-v1.0.0.xdelta` is in a regular folder.
3. Open **Delta Patcher**.
4. Next to **Original file**, choose your clean Japanese `SLPM_659.36` `.iso`.
5. Next to **XDelta patch**, choose `Princess-Maker-4-PS2-English-v1.0.0.xdelta`.
6. *(Recommended)* Open the gear menu and ensure **Backup original file** is checked so your original Japanese ISO is preserved.
7. Click **Apply patch** and wait for completion.

#### Option 2 — `xdelta3` CLI (Windows / Linux / macOS)

Install official [xdelta3](https://github.com/jmacd/xdelta-gpl/releases) (`brew install xdelta` on macOS, `sudo apt install xdelta3` on Debian/Ubuntu), then run:

```bash
xdelta3 -d -s "Princess Maker 4 (Japan).iso" "Princess-Maker-4-PS2-English-v1.0.0.xdelta" "Princess Maker 4 (English).iso"
```

This creates a separate patched ISO without altering your original dump.

### Verify your patched ISO (optional)

Your patched `v1.0.0` ISO should match:

* **Size:** `1,379,336,192` bytes
* **CRC32:** `f8ef97cc`
* **MD5:** `954e3bb56cb5a6da182533fbcf6cb5a1`
* **SHA-1:** `b5da8aa7bcb16253b06a1824aa4c51bd79405de5`
* **SHA-256:** `18c608293bfee214f6d276afe61d9f2bbe6cf63f30b30a83910b445e6a00de73`

If patching fails with `XD3_INVALID_INPUT` or a checksum error, your source file does not match the clean Japanese `SLPM_659.36` ISO above.

## Inside Translator++

### Graphical UI & interface sheets

New PS2 projects automatically extract **80 editable interface sheets** (menus, buttons, album screens, status labels) with optional OCR. Edit baked-in UI text directly in **Image Translator**, paint whole sheets in **Krita**, or export and re-import lossless PNGs.

![Album interface buttons translated in Translator++ Image Translator][ui-textures]

### Event CGs & game artwork for modding

Enable **Include all game artwork (including CGs)**—or add them later from the **Tools** menu—to extract all **1,263 SPD/TIM2 sprite sheets** from the disc, including event and ending CGs, backgrounds, character sprites, and portraits. Edited PNGs are repacked directly into the exported ISO.

![Event CG LEV37 open inside Translator++ alongside the extracted artwork browser][cg-browser]

### Speaker context & AI prompts

New projects come pre-populated with an editable **Actor Reference** (names, pronouns, and speech guidance, including **Daughter**) and game-specific prompts under **Translator → Prompts** so Translator++’s AI translators and MCP workflow keep character voices consistent.

## Quick start

### 1. Install
Requires Translator++ **8.11.9 or later** ([Download Translator++](https://dreamsavior.net/download)).

* **Translator++ 8.11.25+:** Open **Options → Add-ons → Install → Community add-ons**, install **Princess Maker 4 (PS2 / PC) Parser**, and restart.
* **Manual install:** Follow the steps in the [Pismax add-on catalog](https://github.com/pismax/tpp-addons#install).

### 2. Create a project
Prepare a clean Japanese PS2 ISO (`SLPM_659.36`) or a clean Japanese PC release folder.

1. Select **New Project → Princess Maker 4 (PS2 / PC)**.
2. Choose your `.iso` (PS2) or `PM4.exe` / game folder (PC).
3. On PS2, 80 interface sheets are included by default; enable **Include all game artwork (including CGs)** if you also want all 1,263 sprite/CG sheets for editing or modding.
4. Pick your target language using the standard Translator++ controls.

### 3. Export and play
* **PS2:** Use **Export → Folder**, **ZIP**, or **Inject** to build a separate `<original>.translated.iso` (the original ISO is never modified). In **Inject**, optionally enable the **English name-entry keyboard** and **Allow 12 half-width characters per name field**.
* **PC:** Use **Inject** on the game folder to rebuild `script` (automatically backing up the original as `script.orig_backup`), or **Export → Folder** to output a `script` file you can copy in manually.

## Translation & modding reference

Detailed per-resource rules, byte limits, PC notes, and image workflows are documented in the **[Translation & Modding Guide](USAGE.md)**:

* **Text Constraints & Pagination:** Byte-limit table, G2 script relocation, automatic 3-line page turns, `{{daughter}}` / `{{father}}` placeholders, and CP932 punctuation handling.
* **PC Release Details:** GCEX `script` rebuilding, `script.orig_backup` safety checks, locale notes, and PS2 vs. PC differences.
* **English Keyboard:** Standard 6-character vs. 12-character half-width input modes and affected SPD sheets.
* **Artwork & PNG Modding:** Image Translator, Krita editing, lossless PNG export/re-import, and ISO repacking rules.
* **Development & Tests:** Module layout and automated verification suite.

---

*Independent community add-on. Not affiliated with Dreamsavior, GAINAX, or GeneX.*

[cover]: showcase/cover.png
[video]: showcase/english-sample.mp4
[video-thumb]: showcase/video-thumb.png
[dialogue]: showcase/dialogue.png
[status]: showcase/status.png
[name-entry]: showcase/name-entry.jpg
[multipage-1]: showcase/multipage-1.png
[multipage-2]: showcase/multipage-2.png
[ui-textures]: showcase/ui-textures.jpg
[cg-browser]: showcase/cg-browser.jpg
