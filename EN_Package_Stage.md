[Home](Home) / [English](English) / [EN_Package](EN_Package)

[JP (Original)](JP_Package_Stage)

# Stage: Setting the Background Stage

**Supported Themes:** `WAIEI CitMin`

In WAIEI CitMin, a dance stage can be displayed in the background during gameplay.<br>
Normally, this element is selected through Player Options, but this parameter allows you to forcefully specify the stage to be used.

- This parameter can be defined per song.
- **This parameter is not a Group.ini-lua standard parameter.** **Theme developers** should use the `Custom` implementation instead.

---

## Basic Usage

Specify the folder name of the dance stage for the `Stage` key.

- `Off`: Does not display the stage. Use this when you want to display a full-screen MV, for example.

`Group.ini`
```Plain Text
#STAGE:(YA) TATAMI;
````

`Group.lua`

```lua
return {
    Stage = '(YA) TATAMI'
}
```

-----

## Result
![image](https://github.com/user-attachments/assets/24c97ac6-5e71-46ee-92d5-6f0de4081c10)