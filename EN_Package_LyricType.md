[Home](Home) / [English](English) / [EN_Package](EN_Package)

[JP (Original)](JP_Package_LyricType)

# LyricType: Setting the Lyrics Display Behavior

**Supported Themes:** `WAIEI CitMin`, `WAIEI2 *`, `WAIEI *` *Only 'Old' is supported

In StepMania 3.9, lyrics automatically disappear after being displayed for 3 seconds, but in StepMania 5, they remain visible unless an intentional blank character is set.<br>
As a result, lyric files created for older packages may not behave as intended.

The main purpose of this parameter is to resolve this issue. Furthermore, in `Group.lua`, you can freely define the behavior of the lyrics display itself.

- This parameter can be defined per song.
- **This parameter is scheduled to be removed from the Group.ini-lua standard parameters in the future. Theme developers should use the Custom implementation instead.**

---

## Basic Usage (Predefined Types)

Specify the string representing the display behavior for the `LyricType` key.

- `Old`: Behavior that reproduces StepMania 3.9
  - In WAIEI CitMin, `Classic` and `Legacy` exhibit the same behavior.
- `Default`: Normal StepMania 5 behavior

`Group.ini`
```Plain Text
#LYRICTYPE:Old;
````

`Group.lua`

```lua
return {
    LyricType = 'Old',
}
```

-----

## Setting Custom Behavior

In `Group.lua`, you can define a custom behavior by setting a function.

`Group.lua`

```lua
local function LyricEffect()
    -- lyricList contains the lyric text and color information, and index gets the index that should be displayed
    return function(self, lyricList, index)
        self:diffusebottomedge(BoostColor(lyricList[index].Color, 0.2))
        self:settextf('Index: %d - %s', index, lyricList[index].Text)
    end
end

return {
    LyricType = {
        {
            Default = LyricEffect,
        }
    }
}
```

-----

## Result
![image](https://github.com/user-attachments/assets/17ff7e3c-4a3e-4799-bca3-2bc7c363990f)