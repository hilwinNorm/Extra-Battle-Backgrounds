# How to add a background to the game

## Tools

- CfgBin Editor
- XtractQuery
- YWML

## Files

```text
data/
    res/
        battle/
            battle_config_0.09k.cfg.bin
        text/
            menu/
                matchingmenu_text_engb.cfg.bin
    menu/
        comm_vs_d00_engb.xa
    seq/
        menu/
            MatchingMenu_001c.xq
```

## Instructions

Important note before modifying: 
Keep backups of the original files before modifying them.

### 1. `matchingmenu_text_engb.cfg.bin`

1. Open `matchingmenu_text_engb.cfg.bin` in CfgBin Editor.
2. Locate the `TEXT_INFO` section and increase its `ChildCount` by the number of stages you want to add.
3. Duplicate an existing record.
4. Change its `TextID` (Index 0) to the MapID of the stage you want to add.
5. Change its `TextString` (Index 2) to the name you want displayed in the stage-selection menu.

**Important:** Each MapID must have its own unique `TextID`. Do not accidentally create duplicate entries.

### 2. `battle_config_0.09k.cfg.bin`

1. Open `battle_config_0.09k.cfg.bin` in CfgBin Editor.
2. Locate `BTL_ONLINE_BGM_INFO_LIST` and increase its `ChildCount` by the number of stages you are adding.
3. Duplicate an existing record.
4. Change `MusicIDA` (Index 0) to the ID of a track defined in `BTL_BGM_INFO_LIST`.
5. Change `MapID` (Index 1) to the MapID of the battle background from `data/res/map/map_config.cfg.bin`.

Each new stage needs an entry associating its MapID with the desired online battle music.

### 3. `MatchingMenu_001c.xq`

The XQ script controls which stages appear in the online battle selection menu, their availability, and how the game handles stage selection.

First, extract the original XQ script using XtractQuery and open the resulting source file in a text editor.

#### A. Adding MapIDs

Find the function:

```cpp
matmenu_listinit()
```

Inside it, you will find the `$global40` array.

The original array contains 68 entries:

```cpp
$global40 = new[68];
```

Each entry corresponds to a battle stage and contains its MapID.

Increase the array size by the number of stages you are adding.

For example, if you add 10 stages:

```cpp
$global40 = new[78];
```

Append the new MapIDs using consecutive indices, starting at 68:

```cpp
$global40[68] = 0xE9EFE2F1h;
$global40[69] = 0xC2C2B132h;
```

Continue until all new stages have been added.

**Important:** Preserve the original entries and their order. Index 0 is used for the Random selection, and the first two entries receive special treatment in the original unlock checks.

Also, remember that XQ hexadecimal literals require the `h` suffix.

#### B. Expanding the stage-selection grid

Find:

```cpp
SelectMapList()
```

This function creates the stage-selection buttons and their thumbnails.

The original game uses:

```cpp
IconScroll_SetupParam(34, 2, 4, 64f, 64f);
```

This creates 34 horizontal positions with two buttons each, giving a total of 68 positions.

For 78 stages, change the horizontal dimension to 39:

```cpp
IconScroll_SetupParam(39, 2, 4, 64f, 64f);
```

You must also update the corresponding loop:

Before:

```cpp
for (; $local7 < 34; $local7++) {
    for ($local8 = 0; $local8 < 2; $local8++) {
```

After:

```cpp
for (; $local7 < 39; $local7++) {
    for ($local8 = 0; $local8 < 2; $local8++) {
```

The loop creates two buttons per horizontal position, so its dimensions must match the number of entries in `$global40`.

#### C. Increasing the image-container and random-selection capacities

Still inside `SelectMapList()`, find:

```cpp
init_img_container($local2, 70);
$local6 = new[68];
```

Increase their capacities to accommodate the expanded stage list.

For 78 stages, the following values provide sufficient capacity:

```cpp
init_img_container($local2, 80);
$local6 = new[78];
```

`$local6` is also used by the Random stage-selection logic. It stores available stage IDs, excluding the Random selector itself.

Make sure the array can accommodate all selectable stages.

#### D. Unlock checks

The original XQ checks global bit flags to determine whether a stage is unlocked.
Athough this mod disables these checks, here's two important locations.

**1. Thumbnail initialization**

Inside `SelectMapList()`, find:

```cpp
if $local10 < 2 or get_global_bit_flag($global40[$local10]) {
```

This determines whether the stage thumbnail is attached or the button is displayed as unavailable.

To make newly added entries automatically available, change it to:

```cpp
if $local10 < 2 or $local10 >= 68 or get_global_bit_flag($global40[$local10]) {
```

**2. Selected stage availability**

Find:

```cpp
IconScroll_UpdateSelect($param0, $param1, $param2, $param3, $param4)
```

Inside this function, find the other global bit check:

```cpp
if $param0 < 2 or get_global_bit_flag($global40[$param0]) {
```

Change it to:

```cpp
if $param0 < 2 or $param0 >= 68 or get_global_bit_flag($global40[$param0]) {
```

This ensures that the new entries are treated as available when selected, without removing the original unlock requirements for existing stages.

**Important:** If you append your stages at a different index, change `68` to the first index containing your additions.

#### E. Recompile the XQ

After finishing your modifications:

1. Save your edited XQ source.
2. Compile it using XtractQuery.
3. Replace the original `MatchingMenu_001c.xq` with the compiled file.

#### F. Additional stage thumbnails

To be added.