[Home](Home) / [English](English)

[JP (Original)](JP_Group_lua_Format)

# Group.lua Format / Rules

## Principles

1. Definitions are **local** to the target group.
1. All parameters utilize a **consistent definition syntax**.
1. Parameters are assumed to define either a **Number, String, or Color**, and appropriate default values are automatically provided based on the type.

---

### 1. Definitions are local to the target group

It is **not allowed** to define information for songs that are located outside the folder where group.lua resides.

`Example`
```

📁group1
　📁song1-A
　📁song1-B
　📄group.lua
📁group2
　📁song2-A

````
In this scenario, group.lua inside the group1 folder **cannot** define parameters (such as song colors) for song2-A.
(Although some themes might still execute this, it is not the **correct writing convention**.)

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
````

`NG`

```lua
return {
    MenuColor = {
        Red = {
            '../group2/song2-A', -- Use of relative paths outside the group is prohibited.
        },
    },
}
```

-----

### 2\. All parameters utilize a consistent definition syntax

All parameters are defined using the structure: `Parameter = Value,`

When **Value** is defined as a table, it allows for definitions that are specific to individual song folders within the group.
In this complex form, the structure is split into two parts: a table that **defines the set of values** available, and a table that **assigns these values to specific song folders**.

> **Note:** The **Series** parameter is an exception to this rule, as its definition involves a higher-level folder hierarchy.

#### Value Definition Table

This section defines the possible values that can be applied to songs:

  * Defined as a **sequential table** (without keys, accessible by index `[1]`).
  * The **Default** key serves as the fallback value for any song not explicitly assigned in the **Song Assignment Table**.

#### Song Assignment Table

This section assigns the defined values to specific songs:

  * This is a **keyed table** that uses the same key names as the defined values (e.g., `Pink`, `Aqua`).
  * In principle, the contents are a sequential list (array) of **song folder names (strings)**.
  * If defined as a table instead of a simple string, the song folder name must be defined at **index [1]**, allowing other keys to be used for free parameters.

<!-- end list -->

```lua
return {
    MenuColor = {
        -- Value Definition Table (Defines available colors)
        {
            Default = '1.0, 0.5, 0.1, 1.0',
            Pink    = '1.0, 0.3, 0.8, 1.0',
            Aqua    = '0.3, 0.9, 1.0, 1.0',
        },
        -- Song Assignment Table (Assigns colors to songs)
        Pink = {
            'song1',
            'song2',
        },
        Aqua = {
            'song3',
            {'song4', ExtraParams = 1},    -- Song folder name must be at index [1].
        },
    },
}
```

If **Value** is set to a non-table type (e.g., a simple string or number), it is interpreted as defining only the default value. In this case, **all songs in the group will inherit this single value.**

`Example`

```lua
return {
    MenuColor = '0.4, 0.8, 1, 1',
}
```

This is treated identically to the following structure:

```lua
return {
    MenuColor = {
        {
            Default = '0.4, 0.8, 1, 1',
        },
    },
}
```

Whether the definition is a complex per-song assignment or a simple default-only value is determined by whether the **Value** is a table or not.
If the intended default value **itself** is a table, it must be **wrapped in a function** to prevent misinterpretation.

`Example`

```lua
return {
    MyParameter = function()
        return {1, 2, 3} -- The default value is the table {1, 2, 3}
    end,
}
```

-----

### 3\. Default values are automatically provided based on the assumed type (Number, String, or Color)

If a definition is omitted, a usable value is automatically defined based on the parameter's expected data type.

  * **Number**: `Default = 0`
  * **String**: `Default = ''` (Empty string)
  * **Color**: The default value is defined as `Default = '1.0, 1.0, 1.0, 1.0'` (White) plus the predefined colors from `_fallback/Scripts/02 Color.lua`.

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

  * **Table**: `Default = {}` (Empty table)
  * **Other**: `Default = nil`

> **Note:** Additional specific definitions override the generic defaults for some parameters.

`SortList` (Example of specific default definitions)

```lua
{
    Default = 0,
    Front   = -1, -- Songs assigned 'Front' are sorted to the start
    Rear    = 1,  -- Songs assigned 'Rear' are sorted to the end
},
```

If a color-type parameter is given a string value, the engine automatically converts and returns the result of the `color()` function on that string.

`Example`

```lua
    MenuColor = '1.0, 0.0, 0.2, 1.0',
    -- Returns the value of color('1.0, 0.0, 0.2, 1.0')
```
