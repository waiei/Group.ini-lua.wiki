[Home](Home) / [English](English) / [EN_Package](EN_Package)

[JP (Original)](JP_Package_MenuColor)

# MenuColor: Setting the Song Color

**Supported Themes:** `WAIEI CitMin`, `WAIEI2`, `WAIEI`

Sets the color used for songs displayed on the music selection screen.
This parameter provides functionality equivalent to the `#MENUCOLOR` tag implemented in StepMania 3.9 Plus. In StepMania 5, since the main program does not officially support this tag, the definition can disappear if the SM file is updated (e.g., through Offset updates).

By defining the color in Group.ini/lua, you can prevent the definition from being erased and manage the colors for all songs in a single file.

- This parameter can be defined per song.

---

## Basic Usage (Default Value)

In `Group.ini`, set the color for the `MENUCOLOR` key.
The value must be four comma-separated values ranging from 0 to 1.

`Group.ini`
```Plain Text
#MENUCOLOR:0.0,1.0,0.0,1.0;
````

In `Group.lua`, specify the color for the `MenuColor` key.
You can set the value using either the `color` type or a string.

`Group.lua`

```lua
return {
    MenuColor = Color('Green'),
}
```

```lua
return {
    MenuColor = '0.0, 1.0, 0.0, 1.0',
}
```

-----

## Per-Song Setting

In `Group.ini`, you can define multiple entries separated by a colon (`:`). Song folders are separated by a pipe character (`|`).

`Group.ini`

```plain Text
#MENUCOLOR:0,1,0,1:0,1,1,1|songB|songC:1,0,0,1|songA;
```

Although it can be written on a single line, line breaks are highly recommended as it makes the file extremely difficult to read.
By inserting line breaks, you can also add comments in between entries.

```plain Text
#MENUCOLOR:
// Green(Default)
0,1,0,1
:
// Aqua
0,1,1,1
|songB
|songC
:
// Red
1,0,0,1
|songA
;
```

-----

In `Group.lua`, create a sequential table (without keys) and define the **Default** key along with any arbitrary keys within it.<br>
For each key, specify the desired color.<br>
Next, at the same level as the sequential table, create a key with the same name as your arbitrary key (e.g., `Aqua` or `Boss`) and list the target song folders.

`Group.lua`

```lua
return {
    MenuColor = {
        {
            Default = '0,1,0,1',
            Aqua = color('#00ffffff'),
            Boss = Color('Red'),
        },
        Aqua = {
            'songB',
            'songC',
        },
        Boss = {
            'songA',
        },
    },
}
```

In the example above, songs in the `songB` and `songC` folders will be **Aqua**, songs in the `songA` folder will be **Red**, and all others will default to **Green**.

-----

## Result

![image](https://github.com/user-attachments/assets/ac26a50b-fd0d-4e7a-a576-95fa635ba1eb)

![image](https://github.com/user-attachments/assets/82f9f6d4-5f61-4c6f-bf32-3a2ade552f0f)