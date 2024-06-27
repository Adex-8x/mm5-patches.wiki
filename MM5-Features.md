# Features of MysteryMail Event #5
MysteryMail Event #5 is powered by various ASM and C patches featured in SkyTemple, `mm5-patches`, and the community as a whole! The included custom code helps participants perform various scripting techniques that go above and beyond the existing base game's mechanics. This page serves as an explanation of all the noteworthy inclusions that participants should be aware of.

## SkyTemple Patches
- [`ActorAndLevelLoader`](https://wiki.skytemple.org/index.php/ActorAndLevelLoader)
- [`BoldText`](https://wiki.skytemple.org/index.php/BoldText)
- `ChangePokemonGroundAnim`: Allows for changing the default idle animation used by any Pokémon in ground mode. To clarify, not all Pokémon have the same idling animation when a command such as `SetAnimation(2);` is used in a script. A Pokémon like Flygon would loop its idle animation (flapping its wings), but a Pokémon like Feraligatr would stand still on one frame of its idle animation. This patch lets you assign which idle type you'd like for any given Pokémon species!
- [`ChangePortraitMidText`](https://wiki.skytemple.org/index.php/ChangePortraitMidText)
- [`ChangeTextSound`](https://wiki.skytemple.org/index.php/ChangeTextSound)
- [`DisplayScriptVariable`](https://wiki.skytemple.org/index.php/DisplayScriptVariable)
- [`ExpandPokeList`](https://wiki.skytemple.org/index.php/ExpandPokeList): Participants looking to add new Pokémon to MM5 need not worry about running out of potential slots! Any `DmyPk` entry in the game represents an unused entry, so feel free to fill that in with a Pokémon of your choice!
- [`ExtraSpace`](https://wiki.skytemple.org/index.php/ExtraSpace): Please note! The `mm5-patches` repository makes heavy use of Overlay36. If you are planning to write your own custom code for the hack, please view the [contribution guidelines](https://github.com/Adex-8x/mm5-patches/wiki/Contributing-to-mm5%E2%80%90patches) for usable regions.
- [`ExtractObjectTable`](https://wiki.skytemple.org/index.php/ExtractObjectTable)
- [`ExtractSPCode`](https://wiki.skytemple.org/index.php/ExtractSPCode): Contributors looking to include new special processes may either contribute ASM code to be imported via this patch, or written directly in C.

Currently, we feel as though no other SkyTemple patches should be included in MM5. Applying SkyTemple patches not listed here (barring the `ExpandPokeList` dependencies) is strictly prohibited.

## `mm5-patches` Code
### Script Variable Convention
- `$DUNGEON_EVENT_LOCAL` should not be used by any participant under any circumstances, as it is used during the scene selector menu.
- `$PERFORMANCE_PROGRESS_LIST[61]` decides if Actors should appear on the Touch or Top Screen. If 0, Actors will appear on the Touch Screen. If 1, Actors will appear on the Top Screen.
- `$PERFORMANCE_PROGRESS_LIST[62]` is used when managing special persistent windows created by Special Process 254 and should not be enabled/disabled in scripts.
- `$PERFORMANCE_PROGRESS_LIST[63]` is used by a legacy patch used to manage credits displaying. This may not be used in the end, but regardless, this variable should not be used by participants.
- `$SCENARIO_SUB1` is used by [`Custom Dialogue Box Formats`](https://github.com/Adex-8x/mm5-patches/wiki/MM5-Features#custom-dialogue-box-formats).
- `$SCENARIO_SUB2` is used by [`Custom Dialogue Box Formats`](https://github.com/Adex-8x/mm5-patches/wiki/MM5-Features#custom-dialogue-box-formats).
- `$SCENARIO_SUB3` is used by [`Custom Dialogue Box Formats`](https://github.com/Adex-8x/mm5-patches/wiki/MM5-Features#custom-dialogue-box-formats).
- `$SCENARIO_TALK_BIT_FLAG` may *only* be used in scripts and not in any ASM/C code.
- `$SIDE06_ROOM` is used by Special Process 115.
- `$VERSION` is used by [`Custom Dialogue Box Formats`](https://github.com/Adex-8x/mm5-patches/wiki/MM5-Features#custom-dialogue-box-formats).

Any variable not currently listed is fair game to use in scripts or custom code! While scripting, however, it is strongly encouraged that you initialize your used variables at the start of your scene, to prevent any conflicts when scenes are all played sequentially.

### Special Processes
- 64: `NullObjVram`. Completely darkens the OBJ VRAM of a certain engine.
  - Param 1: 0 for Touch Screen, anything else for Top Screen
  - Param 2: Unused
  - Returns: Always 0

- 100: `ChangeBorderColor`. Changes the border/frame color of the textbox.
  - Param 1: Frame Color
    - 0: Blue
    - 1: Pink
    - 2: Green
    - 3: Orange
  - Param 2: Unused
  - Returns: Always 0

- 101: `SetTextboxTransparency`. Changes the inner textbox window to be solid or transparent.
  - Param 1: Transparency State (0 for solid, anything else for transparent)
  - Param 2: Unused
  - Returns: Always 0

- 102: `CheckInputStatus` (originally by [Irdkwia](https://github.com/irdkwia)). Checks if a series of buttons is currently being held or pressed.
  - Param 1: Button bitfield; a single integer whose bits represent buttons:
    > - 0th: A
    > - 1st: B
    > - 2nd: Select
    > - 3rd: Start
    > - 4th: Right
    > - 5th: Left
    > - 6th: Up
    > - 7th: Down
    > - 8th: R
    > - 9th: L
    > - 10th: X
    > - 11th: Y
  - Param 2: Mode (0 for pressed, anything else for held. It's strongly recommended checking for held buttons instead of pressed.)
  - Returns: Whether or not the series of button(s) is being pressed/held.

- 110: `DisplayImageOnTopScreen` (by [Marius](https://github.com/marius851000)). Displays a converted `.png` to the Top Screen. More specifically, it displays a `.raw` file from the `CUSTOM/SCREEN/` folder of the ROM. Ideally should be used while the Top Screen is in mode 0 via `back2_SetMode(0);`.
  - Param 1: File ID (i.e., a parameter of 1 will load `0001.raw`)
  - Param 2: Unused
  - Returns: N/A

- 111: `TopScreenReturnToNormal` (by [Marius](https://github.com/marius851000)). Refreshes the Top Screen to its state before Special Process 110 or 112 was used.
  - Param 1: Unused
  - Param 2: Unused
  - Returns: N/A

- 112: `InitDrawingOnTopScreen` (by [Marius](https://github.com/marius851000)). Displays and animates a converted `.svg` to the Top Screen. More specifically, it displays a `.prp` file from the `CUSTOM/DRAWING/` folder of the ROM. Ideally should be used while the Top Screen is in mode 0 via `back2_SetMode(0);`.
  - Param 1: File ID (i.e., a parameter of 1 will load `0001.prp`)
  - Param 2: Unused
  - Returns: N/A

### Custom Top Screen Graphics
Thanks to [Marius](https://github.com/marius851000), Special Processes 110 and 112 will display custom PNGs and SVGs to the Top Screen! However, to be properly rendered, the original files must first be converted into different formats that the game will parse at runtime. In other words, you _cannot_ just stick a PNG in the ROM and expect it to be displayed. You must follow certain steps:
1. Place the desired PNGs in `fs_patch_source/screen/` and SVGs in `fs_patch_source/drawing/`, titled with a series of four numbers. PNGs must also be 256x256 and 16bpp.
2. Ensure that a `rom_true_base.nds` exists in the root directory. This will be used as the source file to generate a new `rom.nds`.
3. Run `make -f compile_ressources.mk` in the root directory. If your files are valid, a new `rom.nds` will be generated! This will contain your custom images without having to manually unpack the ROM and insert the desired files.

### Custom Dialogue Box Formats
If script variable `$VERSION` is equal to 11621, the game will pick all of its textbox attributes from the six indexed values of `$SCENARIO_SUB1`, `$SCENARIO_SUB2`, and `$SCENARIO_SUB3`! The values are as follows:
- `$SCENARIO_SUB1[0]`: X Offset
- `$SCENARIO_SUB1[1]`: Y Offset
- `$SCENARIO_SUB2[0]`: Width
- `$SCENARIO_SUB2[1]`: Height
- `$SCENARIO_SUB3[0]`: Screen (0 for bottom screen, 1 for top screen)
- `$SCENARIO_SUB3[1]`: Frame (usually this is 0xFD, but 0xFA will display no visible textbox, similar to `message_Explanation`)

Please keep in mind for `$SCENARIO_SUB1` and `$SCENARIO_SUB2`, its values are essentially pixels multiplied by 8 when displayed.
A helpful macro to use when scripting could be:
```
macro set_dbox_attributes($x_offset, $y_offset, $width, $height, $screen, $frame)
{
    $VERSION = 11621;
    $SCENARIO_SUB1[0] = $x_offset;
    $SCENARIO_SUB1[1] = $y_offset;
    $SCENARIO_SUB2[0] = $width;
    $SCENARIO_SUB2[1] = $height;
    $SCENARIO_SUB3[0] = $screen;
    $SCENARIO_SUB3[1] = $frame;
}
```
Then, an example of this macro's call would be: `~set_dbox_attributes(0x2, 0x11, 0x1C, 0x5, 0x0, 0xFD);`. Incidentally, this series of attributes represents the game's default dialogue box format!

### Text Tags
- The text tag `[U:X]`, where "X" is a number from 0 to 20, will unlock Script Lock X.
- The text tag `[jugador]` will be replaced at runtime with the current DS firmware user's nickname, or "Unknown" if it fails to convert a character from UTF-16 to char.
- The text tag `[joy]` will be replaced at runtime with the system clock's date and time using the format "year/month/day hour:minute:second"

## Misc. Community Patches
- [`snd_stream (Stereo ADPCM Edition)`](https://wiki.skytemple.org/index.php/SkySongBuilder_Tutorial#Streamed_music) by Adakite & Irdkwia: Participants with a knowledge of SkySongBuilder may add streamed music to MM5, with certain limits in place.
  - Maximum of two streamed tracks per scene
  - Combined duration of a scene's track(s) must not exceed five minutes

And speaking of SkySongBuilder, there is no restriction on sequenced music!
(Note: The version applied in MM5 is a hotfix designed for the streamed music to play on hardware.)

- `TestSpeed` by Irdkwia: Implements the text tags `[VS:X:Y]` and `[VR]`, which allow for speeding up and slowing down text encased within the tags. The text speed will be multiplied by `X/Y`. What this means is using `[VS:1:2]` will half the speed of text, while `[VS:2]` or `[VS:2:1]` will double the speed of text. `[VR]` is equivalent to `[VS:1:1]`, or in other words, the default text speed.
