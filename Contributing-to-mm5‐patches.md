# Contributing to `mm5-patches`
Want to add your own custom ASM and/or C code to MysteryMail 5? You've come to the right place!
To contribute to this repository, please open up a pull request with any edits you'd like to make. If you haven't done so before, you may view [this tutorial](https://github.com/firstcontributions/first-contributions/blob/main/README.md) for further instructions.

It's also encouraged to familiarize yourself with this repo's [`.gitignore`](https://github.com/Adex-8x/mm5-patches/blob/main/.gitignore), as we will obviously not accept someone attempting to upload any irrelevant files (like an xdelta patch) here.

## Standalone ASM Patches
The dedicated ASM patch section begins at `0x023DA1B0` in Overlay36, consisting of 0x1000 bytes. It is strongly encouraged that patches are written in C, but ASM is also acceptable. Please contribute any standalone ASM patches in the [`asm/`](https://github.com/Adex-8x/mm5-patches/tree/main/asm/) folder of this repository. We won't be strict on how this is formatted; if it can be applied by ARMIPS in any way (this includes skypatches and special processes), then it's all good.

## C Patches
The dedicated C patch section begins at `0x023DB1B0` in Overlay36, consisting of 0x2E50 bytes. Feel free to edit any of the files as you see fit in [`src/`](https://github.com/Adex-8x/mm5-patches/tree/main/src/), as well as [`patch.asm`](https://github.com/Adex-8x/mm5-patches/blob/main/patches/patch.asm). As far as a brief overview of each of the files you're most likely to work with...

### [`extern.h`](https://github.com/Adex-8x/mm5-patches/blob/main/src/extern.h)
A header file used to declare various custom definitions, most prominently functions documented in [`custom_NA.ld`](https://github.com/Adex-8x/mm5-patches/blob/main/symbols/custom_NA.ld). 

### [`main.c`](https://github.com/Adex-8x/mm5-patches/blob/main/src/main.c)
The catch-all general file for placing custom C code. This includes code that isn't specific to special processes or script menus. Pretty much anything can go here, be it custom text tags, hijacking how scenes work, updating custom windows...if you can name it, you can code it!

### [`menus.c`](https://github.com/Adex-8x/mm5-patches/blob/main/src/menus.c)
The file used for anything and everything related to writing custom script menus. What exactly is a script menu? In the case of MM5, we specifically mean menus created by the script opcode [`message_Menu`](https://wiki.skytemple.org/index.php/List_of_Opcodes#0x9d_-_message_Menu). We've set up a system that allows contributors to write custom menus using the opcode, with new IDs starting at 100. The current main use case is creating a custom scene selector menu.

You'll note that script menus go through two phases:
- The "Creation" Phase
- The "Update" Phase

The "Creation" Phase only gets called once per `message_Menu` call, and is for initializing the main menu that will be run. Afterwards, the "Update" Phase gets run every frame. A script routine will hang on `message_Menu` until it receives a non-zero return value. As such, the "Update" Phase is crucial and must handle safely deleting menus upon their completion, as well as what to do once an option is pressed.

### [`patch.asm`](https://github.com/Adex-8x/mm5-patches/blob/main/patches/patch.asm)
Often used in conjunction with `main.c`, this file is for any overwriting any instructions down at the ASM level. More often than not, you'll find yourself overwriting the base game's code to branch to your own custom ASM/C code.

### [`special_processes.c`](https://github.com/Adex-8x/mm5-patches/blob/main/src/special_processes.c)
The file used for creating new special processes. Special processes may be written in ASM and imported via [`ExtractSPCode`](https://wiki.skytemple.org/index.php/ExtractSPCode), but processes with IDs 100 and above are strictly reserved for processes written in C!

Oh, yes, and you'll also note that a handful of base game processes are hijacked to not use their base game effect. These special processes normally perform actions related to the Top Menu, but MM5 has no need for this, so we see them as a defect! The custom code there is just to prevent loading the Top Menu in a bit of a fun way. There's nothing suspicious going on there at the end of the day!

## Prohibited Contributions
There are a handful of house rules in place to maintain the cutscene-centric (well, for the most part) nature of MysteryMail. Not every possible contribution will be accepted. For the most part, you're restricted to writing code that only occurs within ground mode. To be more specific, we will *not* accept the following:

- Patches that cannot run naturally within ground mode. This includes, but is not limited to:
  - The Top Menu overlays (0-9)
  - Dungeon-related overlays (29-31)
- Edits to the `main` section in [`linker.ld`](https://github.com/Adex-8x/mm5-patches/blob/main/linker.ld)
  - You may, however, add new sections that are not within Overlay36 or an aforementioned banned overlay
- Overlay36 patches that occupy space outside of the aforementioned listed regions
- Code that causes an intentional crash or softlock
- Custom script opcodes/instructions
- Edits to `CART_REMOVED_IMG_DATA` or any functions related to game cart ejection
- Edits that change how the game saves data
- Edits to mission generation
- Edits to a pre-existing SkyTemple ASM patch

This list is non-exhaustive; contributions may still be rejected for a reason not currently listed.

## What If My Code Isn't Compatible With a Certain System?
It's *heavily* preferred that all code does not cause (unintentionally) a crash on any piece of hardware or emulator, but things like hardware compatibility won't be a strict requirement. If any problematic code does slip through, this repo's maintainer will ~~cry~~ try to clean up stuff.

## When Can I Contribute?
Whenever you'd like! It doesn't have to be your designated turn to contribute, nor do you even have to participate in the event to contribute. Just be aware that this repository will remain public throughout the event, so any piece of code you write here won't ever be hidden. Spoilers beware, so please try not to write the entirety of a cutscene in C (no matter how impressed we would be).
