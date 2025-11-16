[Home](Home) / [English](English) / [EN_Package](EN_Package)

[JP (Original)](JP_Package_GroupColor)

# GroupColor: Setting the Group Color

**Supported Themes:** `WAIEI CitMin`

Defines the color for the group.<br>
The specific behavior resulting from this definition depends entirely on the theme's implementation.<br>
This functionality was introduced as a parameter in the [SN3](https://github.com/MidflightDigital/ddrsn3-theme) theme.

- This parameter is defined once per group.

---

## Basic Usage

In `Group.ini`, set the color for the `GROUPCOLOR` key.
The value must be four comma-separated values ranging from 0 to 1.

`Group.ini`
```Plain Text
#GROUPCOLOR:1.0,0.5,0.0,1.0;
````

In `Group.lua`, specify the color for the `GroupColor` key.
You can set the value using either the `color` type or a string.

`Group.lua`

```lua
return {
    GroupColor = Color('Orange'),
}
```

```lua
return {
    GroupColor = '1.0, 0.5, 0.0, 1.0',
}
```

-----

## Result

![image](https://github.com/user-attachments/assets/7ba19978-4479-4025-bdb7-a7eb932c1ebe)