[Home](Home) / [English](English) / [EN_Package](EN_Package)

[JP (Original)](JP_Package_ReceptorPosition)

# ReceptorPosition: Changing the Receptor (Step Zone) Position

**Supported Themes:** `WAIEI CitMin`

The WAIEI series is created referencing StepMania's default theme, resulting in the receptor position being more centered than in other themes.<br>
This parameter allows you to prevent issues that arise when a Foreground (FG) or Background (BG) is premised on the receptor being at a specific location, which could otherwise cause incorrect behavior.

Parameters are defined to replicate the positions of specific popular themes, but you can also set arbitrary coordinate values.

- This parameter can be defined per song.
- **This parameter is not a Group.ini-lua standard parameter.** **Theme developers** should use the `Custom` implementation instead.

---

## Basic Usage (Predefined Types)

Specify the string representing the desired positioning style for the `ReceptorPosition` key.

- `StepMania3`: Reproduces the behavior of StepMania 3.9
- `StepMania5`: Reproduces the behavior of StepMania 5
- `ProjectOutFox`: Reproduces the behavior of Project OutFox 0.4
- `SimplyLove`: Reproduces the behavior of Simply Love ([Reference](https://github.com/Simply-Love/Simply-Love-SM5))
- `CyberiaStyle`: Reproduces the behavior of CyberiaStyle LAST APPROACH
- `WAIEI`: Reproduces the behavior of WAIEI2 / WAIEI Citmin

`Group.ini`
```Plain Text
#RECEPTORPOSITION:CyberiaStyle;
````

`Group.lua`

```lua
return {
    ReceptorPosition = 'CyberiaStyle',
}
```

-----

## Result

![image](https://github.com/user-attachments/assets/790de58d-8d4a-4148-abfa-de34b6134933)

-----

## Setting Arbitrary Values

In `Group.lua`, you can directly define coordinates.

```lua
return {
    ReceptorPosition = {
        {
            Default = {
                X = {
                    P1OnePlayerOneSide = SCREEN_CENTER_X,
                    P2OnePlayerOneSide = SCREEN_CENTER_X,
                    P1TwoPlayersTwoSides  = SCREEN_CENTER_X-180,
                    P2TwoPlayersTwoSides  = SCREEN_CENTER_X+280,
                    P1OnePlayerTwoSides   = SCREEN_CENTER_X,
                    P2OnePlayerTwoSides   = SCREEN_CENTER_X,
                    P1TwoPlayersSharedSides = SCREEN_CENTER_X,
                    P2TwoPlayersSharedSides = SCREEN_CENTER_X,
                },
                Y = {
                    Standard = 100,
                    Reverse = -100,
                },
            }
        }
    }
}
```

-----

## Result

![image](https://github.com/user-attachments/assets/a491108c-698e-4055-b8e9-a95fa608d306)