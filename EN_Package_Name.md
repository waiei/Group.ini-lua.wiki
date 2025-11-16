[Home](Home) / [English](English) / [EN_Package](EN_Package)

[JP (Original)](JP_Package_Name)

# Name: Setting the Display Group Name

**Supported Themes:** `WAIEI CitMin`, `WAIEI2`, `WAIEI`

In StepMania, the group name displayed is typically derived from the folder name.<br>
To change the displayed group name, you would normally have to rename the folder, but doing so causes existing scores to be treated as belonging to a different song/group.<br>
Furthermore, displaying multibyte characters (such as Japanese) requires considering the operating system's character encoding, making custom naming virtually impossible to set freely.<br>
The **Name** parameter is designed to solve these issues by allowing you to define a specific display group name.

- This parameter is defined once per group.

---

## Basic Usage

Set a string value for the `Name` key.

`Group.ini`
```Plain Text
// Display Text (Multibyte characters supported)
#NAME:Display Text;
````

`Group.lua`

```lua
return {
    -- Display Text (Multibyte characters supported)
    Name = '表示テキスト',
}
```

-----

## Result

![image](https://github.com/user-attachments/assets/6c176cc4-db51-4b78-a0ec-066e144ad915)
