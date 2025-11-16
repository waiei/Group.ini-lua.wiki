[Home](Home) / [English](English)

[JP (Original)](JP_Group_Basic)

# Basic Format of Group.lua/ini

## Group.lua

### Basic Format

You will create a Lua script that **returns a table**.
Unlike `Group.ini`, you must always include a return value.
The minimum required code is as follows:

```lua
return {}
```

For those unfamiliar with Lua, a **table** is a feature that allows you to manage multiple values together by listing them separated by commas.
Consider the following simple example:

```lua
-- Anything after "--" is a comment and will be ignored.
-- If you specify a string, enclose it in single quotes (') or double quotes (").
return {
    'A',
    'B',
    'C',
}
```

When `Group.lua` is loaded, it passes the strings 'A', 'B', and 'C' to the parser. The parser receives and analyzes these values, but since no **keys** are specified, they are ignored as parameters for `Group.lua`.
To specify a key, write it as follows:

```lua
--[[
    You can create multi-line comments by writing like this.
    Keys should NOT be enclosed in single (') or double (") quotes.
]]
return {
    TestA = 'A',
    TestB = 'B',
    TestC = 'C',
    Name = 'Text',
}
```

In `Group.lua`, **keys are not case-sensitive**. This means the `TestA`, `TestB`, `TestC`, and `Name` keys are all recognized.
However, `TestA`, `TestB`, and `TestC` are ignored because they are not recognized parameters within the `Group.lua` system.
The `Name` key is recognized, and the group name is therefore treated as **"Text"**.

Essentially, the `Group.ini` format of `#Key:Value;` can be replaced with the `Group.lua` format of `Key = 'Value',`.

`Group.ini`
```Plain Text
#NAME:テキスト;
#MENUCOLOR:1.0,0.0,0.0,1.0;
```

`Group.lua`
```Lua
return {
    Name = 'テキスト',
    MenuColor = '1.0,0.0,0.0,1.0',
}
```

| Parameter | Group.ini | Group.lua |
| :--- | :--- | :--- |
| Name | `#NAME:テキスト;` | `Name = 'テキスト',` |
| MenuColor | `#MENUCOLOR:1.0,0.0,0.0,1.0;` | `MenuColor = '1.0,0.0,0.0,1.0',` |

Although the key in `Group.ini` is conventionally written in uppercase, following the original style, `Group.lua` does not differentiate between cases.
Whitespace and indentation are included solely for readability and can be abbreviated, as shown below:

```lua
return{Name='テキスト',MenuColor='1.0,0.0,0.0,1.0'}
```

However, **it is strongly recommended** to include whitespace and indentation, as abbreviated forms make management and maintenance difficult later on.

Furthermore, you can include Lua **variables** and **functions** as values.
This enables advanced uses, such as conditionally changing a value based on the game state.

```lua
local function DisplayMenuColor()
    -- Changes the color based on whether Player 1 was the first to join.
    return GAMESTATE:GetMasterPlayerNumber() == PLAYER_1
        and Color('Red')
        or Color('Blue')
end

return {
    MenuColor = DisplayMenuColor(),
}
```

-----

### Parameters Supporting Multiple Values

In `Group.ini`, the format for parameters like `#MenuColor`/`#MeterType` differs from `#SortList`. This meant that simply copying text was insufficient; modifications were required.
To eliminate this hassle, `Group.lua` unifies the syntax for parameters that allow multiple definitions.

```lua
return {
    Key = {
        -- Key-less table: Definitions
        {
            Default  = 'Default value',
            KeyName1 = 'Value 1',
            KeyName2 = 'Value 2',
        },
        -- Keyed tables: Specify folders using the defined keys
        KeyName1 = {
            'songB',
            'songC',
        },
        KeyName2 = {
            'bossSong',
        },
    },
}
```

For example, if you want the default color to be green, but specific songs to be aqua and red, the definition would look like this:

```lua
return {
    MenuColor = {
        -- Definition
        {
            -- Colors can also be described as strings.
            Default = '0.0, 1.0, 0.0, 1.0',
            -- Uses a function provided by StepMania
            Aqua    = color('#00ffffff'),
            Red     = Color('Red'),
        },
        Aqua = {
            'songB',
            'songC',
        },
        Red = {
            'bossSong',
        },
    },
}
```

The `SortList` parameter is written as follows:

```lua
return {
    SortList = {
        -- Definition (optional)
        {
            Default = 0,
            Front   = -1,
            Rear    = 1,
        },
        -- Keys are first arranged by the defined value's order,
        -- and then folders are arranged in the order they are listed within the key's table.
        Front = {
            'songB',
            'songC',
        },
        Rear = {
            'bossSong',
        },
    },
}
```

-----

## Group.ini

### Basic Format

**The extension is `.ini`, but the format is NOT a standard INI file.**
Since common INI editing tools cannot be used, you must edit the file directly using a text editor.

The basic syntax is `#key:value;`. Lines starting with `//` are treated as comments and are ignored.
Values can span multiple lines, with the semicolon (`;`) acting as the terminator for the value.
However, since the parser searches for the pattern `#key:`, you **cannot** insert a line break between `#` and the colon (`:`).
If the same key is listed multiple times, the **last entry** found will take precedence.
Note that keys are **not case-sensitive**. `#NAME:` and `#Name:` are treated as the same key.

```plain Text
// OK
#NAME:Text;

// OK
#NAME:Te
xt;

// OK
#NAME:
// Comment
Text
;

// NG (A space is inserted in the middle of a string.)
#NAME:
        Text
        ;

// NG (Not recognized as a key)
#NAME
:Text;
```

Only **text** can be set as the value.
For items that specify a color, such as `#MENUCOLOR`, please specify the comma-separated text in **RGBA** order.

```plain Text
// OK
#MENUCOLOR:1,0,0,1;

// OK
#MENUCOLOR:1.0, 0.0, 0.0, 1.0;

// NG (Cannot be specified using Lua script)
#MENUCOLOR:Color('Red');
```

-----

### Parameters Supporting Multiple Values

Some values can be specified only once for the entire group, while others can be defined on a per-song basis.
For parameters with multiple definitions, the basic syntax is to separate definitions with a colon (`:`) and song folders with a pipe (`|`).
The **first definition** serves as the default value.

```plain Text
// Name is a group-wide definition, so it only has one value
#NAME:テキスト;

// To specify the song color for the entire group
#MENUCOLOR:0.0, 1.0, 1.0, 1.0;

// To specify a color only for specific songs
#MENUCOLOR:0,1,1,1:1,0,0,1|bossSong;

// This can also be defined across multiple lines (which is the same as the above)
#MENUCOLOR:
// Default color
0,1,1,1
:
// Red color
1,0,0,1
|bossSong
;
```

Folder names are recognized in a case-insensitive manner.

The description method for `SortList` is different; please refer to [its dedicated page](EN_Package_SortList).