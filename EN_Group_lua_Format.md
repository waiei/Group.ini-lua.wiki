[Home](Home) / [English](English)

[Original document](JP_Group_lua_Format)

# Group.lua Rules

## Principle

1. It can only be defined for the target group.
1. All parameters can be described in the same way.
1. It is assumed that a number, string, or color is defined, and default values are automatically defined accordingly.

***

### 1. It can only be defined for the target group

It is not allowed to define information for Songs outside the folder where group.lua is located.

`Example`
```
📁group1
　📁song1-A
　📁song1-B
　📄group.lua
📁group2
　📁song2-A
```
In this state, it is not possible to define song colors, etc. for song2-A in group.lua that exists in the group1 folder.<br>
It may work depending on the theme, but it is not the correct way to write it.

`OK`
```Lua
return {
    MenuColor = {
        Red = {
            'song1-A',
            'song1-B',
        },
    },
}
```

`NG`
```Lua
return {
    MenuColor = {
        Red = {
            '../group2/song2-A',
        },
    },
}
```

***

### 2. All parameters can be described in the same way

All parameters are defined by `Parameter = Value`.

When Value is defined in a table, it can be defined per folder that exists in the group.<br>
In this case, the element that defines the value to be applied and the element that specifies the song folder are described separately.

As an exception, this rule does not apply to “Series” because it involves a folder in a higher level hierarchy.

#### Definitional section
* Definition sections are defined by table type.
* The definition section does not specify a key, but defines it as index [1].
* The Default key in the Definition section is treated as the value of the song that was not defined in the later specified section.

#### Designated section
* The designated section is a table with the same key name as defined in the definition section.
* In principle, the contents of the table in the designated section are of the table type, which enumerates strings of song folder names.
* If defined in a table instead of a string of song folder names, define the song folder names in [1] and any other free keys.

```Lua
return {
    MenuColor = {
        -- Definitional section
        {
            Default = '1.0, 0.5, 0.1, 1.0',
            Pink    = '1.0, 0.3, 0.8, 1.0',
            Aqua    = '0.3, 0.9, 1.0, 1.0',
        },
        -- Designated section
        Pink = {
            'song1',
            'song2',
        },
        Aqua = {
            'song3',
            {'song4', ExtraParams = 1},    -- Define the song folder name in [1]
        },
    },
}
```

If Value is set to a non-table type, only the default value is considered defined and all parameters in the group will have the same value.

`Example`
```Lua
return {
    MenuColor = '0.4, 0.8, 1, 1',
}
```

In this case, it is treated the same as the following
```Lua
return {
    MenuColor = {
        {
            Default = '0.4, 0.8, 1, 1',
        },
    },
}
```

The determination of whether the definition is on a per-song basis or only the default value is determined by whether the Value is a table or not.<br>
If you want the default value to be a table, define it in a function.

`Example`
```Lua
return {
    MyParameter = function()
        return {1, 2, 3}
    end,
}
```

***

### 3. It is assumed that a number, string, or color is defined, and default values are automatically defined accordingly

If the definition section is omitted, the definition section will be set automatically. What definitions are made depends on the type returned.

* Number: `Default = 0`
* String: `Default = ''`
* Color: See the following values
```
Default        = '1.0, 1.0, 1.0, 1.0',
Black          = color("0,0,0,1"),
White          = color("1,1,1,1"),
Red            = color("#ed1c24"),
Blue           = color("#00aeef"),
Green          = color("#39b54a"),
Yellow         = color("#fff200"),
Orange         = color("#f7941d"),
Purple         = color("#92278f"),
Outline        = color("0,0,0,0.5"),
Invisible      = color("1,1,1,0"),
Stealth        = color("0,0,0,0"),
HoloBlue       = color("#33B5E5"),
HoloDarkBlue   = color("#0099CC"),
HoloPurple     = color("#AA66CC"),
HoloDarkPurple = color("#9933CC"),
HoloGreen      = color("#99CC00"),
HoloDarkGreen  = color("#669900"),
HoloOrange     = color("#FFBB33"),
HoloDarkOrange = color("#FF8800"),
HoloRed        = color("#FF4444"),
HoloDarkRed    = color("#CC0000"),
```
* Table: `Default = {}`
* Other: `Default = nil`

However, additional definitions exist for some parameters.

`SortList`
```Lua
{
    Default = 0
    Front   = -1,
    Rear    = 1,
},
```

If a string is set for a parameter that returns a color type, the return value of the color function is obtained.

`Example`
```Lua
    -- The value of color('1.0, 0.0, 0.2, 1.0') is returned
    MenuColor = '1.0, 0.0, 0.2, 1.0',
```