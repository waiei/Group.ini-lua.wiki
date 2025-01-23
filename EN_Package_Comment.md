[Home](Home) / [English](English) / [EN_Package](EN_Package)

[JP (Original)](JP_Package_Comment)

# Url: Define package comments

Supports: `N/A`

You can include any text you wish, such as an introductory comment for the package. 
It is up to the theme implementation to decide how to use the comments you set.

- This parameter cannot be defined more than once for a group.

## Basic

In Group.ini, the text specified in the Comment key is treated as a comment. Use `|` to break the line.

`Group.ini`
```Plain Text
#COMMENT:This is the introductory comment for the package. |Line breaks are separated by vertical lines.;
```

In Grouop.lua, specify text for the Comment key. It is a Lua string, so use `\n` to break the line.

`Group.lua`
```Lua
return {
    Comment = 'This is the introductory comment for the package. \nUse control characters to break lines.',
}
```