[Home](Home) / [English](English) / [EN_Package](EN_Package)

[JP (Original)](JP_Package_Series)

# Series: Defining and Sorting Series Groups

**Supported Themes:** `WAIEI CitMin`

This parameter groups multiple folders together as a specific series, which controls the **display order** of those group folders.

- This parameter is defined once per group.

---

## Basic Usage

In `Group.ini`, specify the **Version** and the **Group Folder Names** for the `SERIES` key, separated by colons.

`Group.ini`
```Plain Text
#SERIES:1:MyGroupZ:MyGroupY:MyGroupX;
````

In `Group.lua`, specify the **Version** and the **Group Folder Names** within the `List` table for the `Series` key.

`Group.lua`

```lua
return {
    Series = {
        Version = 1,
        List = {
            'MyGroupZ',
            'MyGroupY',
            'MyGroupX',
        }
    }
}
```

-----

## Implementation Example

![image](https://github.com/user-attachments/assets/5edf1e0f-ada2-4801-955f-cb97629e330b)

In this default state, the groups are arranged alphabetically, resulting in the display order: First(1st) → Fourth(4th) → Second(2nd) → Third(3rd).

Define the sorting order as follows:

`MyGroup Fourth/Group.ini`

```plain Text
#SERIES:4:MyGroup First:MyGroup Second:MyGroup Third:MyGroup Fourth;
```

`MyGroup Fourth/Group.lua`

```lua
return {
    Series = {
        Version = 4,
        List = {
            'MyGroup First',
            'MyGroup Second',
            'MyGroup Third',
            'MyGroup Fourth',
        }
    }
}
```

This will display them in the expected numerical order. (The `NAME` parameter is also defined in this example but omitted here for clarity.)

![image](https://github.com/user-attachments/assets/0e5c3bc6-bc98-4521-bf22-7a4992cd28f2)

Furthermore, when adding a new group to the same series, it will be prioritized and recognized simply by defining a **higher Version** in the new group's `Group.ini-lua` file, without needing to modify the original file.

`MyGroup Fifth/Group.ini`

```plain Text
#SERIES:
5:
MyGroup First:
MyGroup Second:
MyGroup Third:
MyGroup Fourth:
MyGroup Fifth;
```

`MyGroup Fifth/Group.lua`

```lua
return {
    Series = {
        Version = 5,
        List = {
            'MyGroup First',
            'MyGroup Second',
            'MyGroup Third',
            'MyGroup Fourth',
            'MyGroup Fifth',
        }
    }
}
```

![image](https://github.com/user-attachments/assets/7f2a1b03-1fc6-45e4-b58e-eb9eba3a2384)
