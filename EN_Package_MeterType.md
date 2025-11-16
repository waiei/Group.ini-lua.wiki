[Home](Home) / [English](English) / [EN_Package](EN_Package)

[JP (Original)](JP_Package_MeterType)

# MeterType: Setting the Song Difficulty Scale

**Supported Themes:** `WAIEI CitMin`, `WAIEI2`, `WAIEI`

Sets the approximate range or scale for the difficulty level of a song.
This parameter provides functionality equivalent to the `#METERTYPE` tag implemented in StepMania 3.9 Plus. In StepMania 5, since the main program does not officially support this tag, the definition can disappear if the SM file is updated (e.g., through Offset updates).

By defining the type in Group.ini/lua, you can prevent the definition from being erased and manage the difficulty scales for all songs in a single file.

How the MeterType affects the game's behavior depends entirely on the theme's implementation.
For example, in WAIEI2, the difficulty level threshold that causes a song to be treated as a Red (Boss) song when no MenuColor is specified will change.

- This parameter can be defined per song.

---

## Basic Usage (Default Value)

Specify the string representing the difficulty scale for the `MeterType` key.
Commonly used scales include "DDR" (10-level difficulty), "DDR X" (19-level difficulty), and "ITG" (DDR extended to subdivide difficulty levels beyond 10).

`Group.ini`
```Plain Text
#METERTYPE:DDR X;
````

`Group.lua`

```lua
return {
    MeterType = 'DDR X',
}
```

-----

## Per-Song Setting

In `Group.ini`, you can define multiple entries separated by a colon (`:`). Song folders are separated by a pipe character (`|`).

`Group.ini`

```plain Text
#METERTYPE:DDR:ITG|songA|bossSong;
```

Although it can be written on a single line, line breaks are highly recommended as it makes the file extremely difficult to read.
By inserting line breaks, you can also add comments in between entries.

```plain Text
#METERTYPE:
// Default
DDR
:
// Over10
ITG
|songA
|bossSong
;
```

-----

In `Group.lua`, create a sequential table (without keys) and define the **Default** key along with any arbitrary keys within it.
For each key, specify the string representing the desired difficulty scale.
Next, at the same level as the sequential table, create a key with the same name as your arbitrary key (e.g., `Over10`) and list the target song folders.

`Group.lua`

```lua
return {
    MeterType = {
        {
            Default = 'DDR',
            Over10 = 'ITG',
        },
        Over10 = {
            'songA',
            'bossSong',
        },
    },
}
```

In the example above, songs in the `songA` and `bossSong` folders will be treated as having the **ITG** difficulty scale, while all other songs will default to the **DDR** scale.

-----

## Result
![image](https://github.com/user-attachments/assets/967a6658-be07-4b6e-95a4-1bdbdd04ae8f)

![image](https://github.com/user-attachments/assets/7848bde4-3122-4cb8-956b-c39064e08a3f)
