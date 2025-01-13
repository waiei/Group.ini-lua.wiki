[Home](Home) / [English](English)

[JP (Original)](JP_Package)

# For package creators

## Supports

Group.ini-lua works with the following themes

- Group.ini
  - WAIEI
  - WAIEI2
  - WAIEI CitMin
- Group.lua
  - WAIEI CitMin

There are themes other than the WAIEI series that support Group.ini-lua.

----

## How to create Group.ini-lua

### Group.ini
![image](https://github.com/user-attachments/assets/f3a59427-047b-45f5-96ae-aba342335f85)

Create a file named `group.ini` in the group folder and define each parameter.
```
// If you write it this way, it will be recognized as a comment
#NAME:表示名;
#METERTYPE:DDR X;
#MENUCOLOR:1,1,1,1:1,0,0,1|songA;
```

### Group.lua
![image](https://github.com/user-attachments/assets/8220ee15-f761-43e1-8d8d-2a4cc113b546)

Create a file named `group.lua` in the group folder and define the Lua code to return the table type.
```Lua
-- If you write it this way, it will be recognized as a comment
return {
  Name = '表示名',
  MeterType = 'DDR X',
  MenuColor = {
    {
      Default = color('1,1,1,1'),
      Boss = color('1,0,0,1'),
    },
    Boss = {'songA'},
  },
}
```

If both `group.ini` and `group.lua` exist, `group.lua` takes precedence.

----

## Name

Define group folder names. It can display multibyte characters such as Japanese.

`group.ini`
```
#NAME:表示名;
```

`group.lua`
```
Name = '表示名'
```

[More Details](EN_Package_Name)

----

## GroupColor

Sets the color of the group.

`group.ini`
```
#GROUPCOLOR:0,0,1.0,1.0;
```

`group.lua`
```
GroupColor = Color('Blue')
```

[More Details](EN_Package_GroupColor)

----

## Url

Define the URL of the package's website or other URL.

`group.ini`
```
#URL:https://sm.waiei.net/;
```

`group.lua`
```
Url = 'https://sm.waiei.net/'
```

[More Details](EN_Package_Url)

----

## Comment

Define comments such as an introduction to the package.

`group.ini`
```
#COMMENT:Here is the package introduction.;
```

`group.lua`
```
Comment = 'Here is the package introduction.'
```

[More Details](EN_Package_Comment)

----

## Series

Define groups of the same series to be sortable in a specified order.

`group.ini`
```
#SERIES:1:groupZ:groupY:groupX;
```

`group.lua`
```
Series = {
  Version = 1,
  List = {
    'groupZ',
    'groupY',
    'groupX',
  }
}
```

[More Details](EN_Package_Series)

----

## SortList

Defines the order in which songs in a group are displayed and the default hidden songs.

`group.ini`
```
#SORTLIST_FRONT:songC:songA:songB;
#SORTLIST_REAR:bossSong;
#SORTLIST_HIDDEN:secretSong;
```

`group.lua`
```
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

[More Details](EN_Package_SortList)

----

## OriginalName

Defines the original name of the group folder. This parameter is intended to make the song folder be recognized as being in the correct folder even if only the song folder is moved to another group.

- This parameter can be set per song.

`group.ini`
```
#ORIGINALNAME:org_folder_name;
```

`group.lua`
```
OriginalName = 'org_folder_name'
```

[More Details](EN_Package_OriginalName)

----

## MenuColor

Sets the color of the music displayed on the music selection screen, etc. The location of the song title text, frame frame, and other areas that will be colored depends on the implementation of the theme.

- This parameter can be set per song.

`group.ini`
```
#MENUCOLOR:1,1,0,1;
```

`group.lua`
```
MenuColor = color('#ffff00ff')
```

[More Details](EN_Package_MenuColor)

----

## MeterType

Set the criteria for the difficulty level to be displayed on the music selection screen, etc. The part that changes depending on the setting depends on the implementation of the theme.

- This parameter can be set per song.

`group.ini`
```
#METERTYPE:DDR X;
```

`group.lua`
```
MeterType = 'DDR X'
```

[More Details](EN_Package_MeterType)

----

## LyricType

Set how the lyrics are presented. The behavior of the setting depends on the implementation of the theme.

- This parameter can be set per song.
- This parameter will be removed from the standard parameters of Group.ini-lua in the future.

`group.ini`
```
#LYRICTYPE:Old;
```

`group.lua`
```
LyricType = 'Old'
```

[More Details](EN_Package_LyricType)

----

## ReceptorPosition

Sets the position of the receptor (step zone).

- This parameter can be set per song.
- This parameter is not a standard parameter of Group.ini-lua.

`group.ini`
```
#RECEPTORPOSITION:StepMania3|songA|songB:StepMania5|songC;
```

`group.lua`
```
ReceptorPosition = {
  StepMania3 = {'songA', 'songB'},
  StepMania5 = {'songC'},
}
```

[More Details](EN_Package_ReceptorPosition)

----

## Stage

Defines the dance stage to be displayed in the background of the game screen.

- This parameter can be set per song.
- This parameter is not a standard parameter of Group.ini-lua.

`group.ini`
```
#STAGE:(YA) TATAMI;
```

`group.lua`
```
Stage = '(YA) TATAMI'
```

[More Details](EN_Package_Stage)

----

## Folder

Define a folder where only certain songs can be played.

- This parameter replaces the EXFolder function implemented before WAIEI2.
- Not implemented as of January 2025. It will be implemented as a priority feature in the future.