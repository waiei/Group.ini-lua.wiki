[Home](Home) / [English](English) / [EN_Package](EN_Package)

[JP (Original)](JP_Package_Comment)

# Comment: Defining the Package Description

**Supported Themes:** `None`

You can include any arbitrary text, such as an introductory description for the package.<br>
How the defined comment is utilized depends entirely on the theme's implementation.

- This parameter is defined once per group.

---

## Basic Usage

In `Group.ini`, specify the text for the `COMMENT` key. Use the pipe character (`|`) for line breaks.

`Group.ini`
```Plain Text
#COMMENT:This is the package introduction comment.|Line breaks are separated by vertical lines.;
````

In `Group.lua`, specify the text for the `Comment` key. Since it is a Lua string, use `\n` for line breaks.

`Group.lua`

```lua
return {
    Comment = 'This is the package introduction comment.\nUse the control character for line breaks.',
}
```