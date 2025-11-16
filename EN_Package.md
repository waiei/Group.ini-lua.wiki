[Home](Home) / [English](English)

[JP (Original)](JP_Package)

# For Package Creators

## Supported Themes

Group.ini-lua is supported by the following themes:

- Group.ini
  - WAIEI
  - WAIEI2
  - WAIEI CitMin
- Group.lua
  - WAIEI CitMin

*Note: Other themes not listed here may also support Group.ini-lua. We plan to update this list as support status becomes clear.*

----

## How to Create Group.ini-lua Files

### Group.ini
![image](https://github.com/user-attachments/assets/f3a59427-047b-45f5-96ae-aba342335f85)

Create a file named `group.ini` inside the group folder and define each parameter as shown.
```
// Comments are written this way
#NAME:Display Name;
#METERTYPE:DDR X;
#MENUCOLOR:1,1,1,1:1,0,0,1|songA;
```

### Group.lua
![image](https://github.com/user-attachments/assets/8220ee15-f761-43e1-8d8d-2a4cc113b546)

Create a file named `group.lua` inside the group folder and define the Lua code to return a table.
```Lua
-- Comments are written this way
return {
    Name = '表示名', -- Display Name (Multibyte characters supported)
    MeterType = 'DDR X',
    MenuColor = {
        {
            Default = color('1,1,1,1'),
            Boss = color('1,0,0,1'),
        },
        Boss = {'songA'},
    },
}
````

If both `group.ini` and `group.lua` files exist, **`group.lua` takes precedence.**

-----

## Name

Defines the group folder's display name. This allows the display of multibyte characters, such as Japanese, which are typically not supported for folder names.

`group.ini`

```
// Display Name (Multibyte characters supported)
#NAME:表示名;
```

`group.lua`

```Lua
-- Display Name (Multibyte characters supported)
Name = '表示名'
```

[More Details](https://github.com/waiei/Group.ini-lua/wiki/EN_Package_Name)

-----

## GroupColor

Sets the color used for the group.

`group.ini`

```
#GROUPCOLOR:0,0,1.0,1.0;
```

`group.lua`

```Lua
GroupColor = Color('Blue')
```

[More Details](https://github.com/waiei/Group.ini-lua/wiki/EN_Package_GroupColor)

-----

## Url

Defines the URL (e.g., website or distribution link) associated with the package.

`group.ini`

```
#URL:[https://sm.waiei.net/](https://sm.waiei.net/);
```

`group.lua`

```Lua
Url = '[https://sm.waiei.net/](https://sm.waiei.net/)'
```

[More Details](https://github.com/waiei/Group.ini-lua/wiki/EN_Package_Url)

-----

## Comment

Defines a comment, such as an introduction or description of the package.

`group.ini`

```
// Package introduction comment
#COMMENT:パッケージの紹介コメントです。;
```

`group.lua`

```Lua
-- Package introduction comment
Comment = 'パッケージの紹介コメントです。'
```

[More Details](https://github.com/waiei/Group.ini-lua/wiki/EN_Package_Comment)

-----

## Series

Defines groups belonging to the same series, allowing them to be sorted in a specified order.

`group.ini`

```
#SERIES:1:groupZ:groupY:groupX;
```

`group.lua`

```Lua
Series = {
    Version = 1,
    List = {
        'groupZ',
        'groupY',
        'groupX',
    }
}
```

[More Details](https://github.com/waiei/Group.ini-lua/wiki/EN_Package_Series)

-----

## SortList

Defines the display order of songs within the group and specifies which songs are hidden by default.

`group.ini`

```
#SORTLIST_FRONT:songC:songA:songB;
#SORTLIST_REAR:bossSong;
#SORTLIST_HIDDEN:secretSong;
```

`group.lua`

```Lua
SortList = {
    Front = {
        'songC',
        'songA',
        'songB',
    },
    Rear = {
        'bossSong',
    },
    Hidden = {
        'secretSong',
    },
},
```

[More Details](https://github.com/waiei/Group.ini-lua/wiki/EN_Package_SortList)

-----

## OriginalName

Defines the original name of the group folder. This parameter ensures the song folder is correctly recognized, even if it has been moved to a different group.

  - This parameter can be set per song.

`group.ini`

```
#ORIGINALNAME:org_folder_name;
```

`group.lua`

```Lua
OriginalName = 'org_folder_name'
```

[More Details](https://github.com/waiei/Group.ini-lua/wiki/EN_Package_OriginalName)

-----

## MenuColor

Sets the color used for the song on the music selection screen. The specific elements colored (text, frame, etc.) depend on the theme's implementation.

  - This parameter can be set per song.

`group.ini`

```
#MENUCOLOR:1,1,0,1;
```

`group.lua`

```Lua
MenuColor = color('#ffff00ff')
```

[More Details](https://github.com/waiei/Group.ini-lua/wiki/EN_Package_MenuColor)

-----

## MeterType

Sets the scale or criteria for the difficulty rating displayed on the music selection screen. The exact visual effect depends on the theme's implementation.

  - This parameter can be set per song.

`group.ini`

```
#METERTYPE:DDR X;
```

`group.lua`

```Lua
MeterType = 'DDR X'
```

[More Details](https://github.com/waiei/Group.ini-lua/wiki/EN_Package_MeterType)

-----

## LyricType

Sets the display style or rendering method for lyrics. The resulting appearance depends on the theme's implementation.

  - This parameter can be set per song.
  - **Note:** This parameter is scheduled to be removed from the Group.ini-lua standard parameters in the future.

`group.ini`

```
#LYRICTYPE:Old;
```

`group.lua`

```Lua
LyricType = 'Old'
```

[More Details](https://github.com/waiei/Group.ini-lua/wiki/EN_Package_LyricType)

-----

## ReceptorPosition

Sets the position of the receptor (step zone).

  - This parameter can be set per song.
  - **Note:** This is not a standard Group.ini-lua parameter.

`group.ini`

```
#RECEPTORPOSITION:StepMania3|songA|songB:StepMania5|songC;
```

`group.lua`

```Lua
ReceptorPosition = {
    StepMania3 = {'songA', 'songB'},
    StepMania5 = {'songC'},
}
```

[More Details](https://github.com/waiei/Group.ini-lua/wiki/EN_Package_ReceptorPosition)

-----

## Stage

Defines the dance stage to be displayed in the game background.

  - This parameter can be set per song.
  - **Note:** This is not a standard Group.ini-lua parameter.

`group.ini`

```
#STAGE:(YA) TATAMI;
```

`group.lua`

```Lua
Stage = '(YA) TATAMI'
```

[More Details](https://github.com/waiei/Group.ini-lua/wiki/EN_Package_Stage)

-----

## Folder

Defines folders used for Boss folders or folders where only specific songs are playable.

- This parameter replaces the EXFolder function implemented in WAIEI2 and earlier versions.
- **Status:** Not implemented as of January 2025. Implementation is planned as a priority feature.