[Home](Home) / [English](English) / [EN_Package](EN_Package)

[JP (Original)](JP_Package_Series)

# Series: Series definition and sorting

Supports: `WAIEI CitMin`

Groups are grouped together as a specific series and control the order in which group folders are displayed.

- This parameter is defined one for a group.

## Basic

In Group.ini, specify the version and group folder name for the Series key.

`Group.ini`
```Plain Text
#SERIES:1:MyGroupZ:MyGroupY:MyGroupX;
```

In Group.lua, specify the Version and group folder name in List for the Series key.

`Group.lua`
```Lua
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

## Example

![image](https://github.com/user-attachments/assets/5edf1e0f-ada2-4801-955f-cb97629e330b)

In this case, the order is First(1st) -> Fourth(4th) -> Second(2nd) -> Third(3rd) because they are arranged in ABC order.

Define the following

`MyGroup Fourth/Group.ini`
```Plain Text
#SERIES:4:MyGroup First:MyGroup Second:MyGroup Third:MyGroup Fourth;
```

`MyGroup Fourth/Group.lua`
```Lua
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

This will display them in the expected order. In the above example, NAME is also defined, but it is omitted because it is unnecessary for the sake of explanation.

![image](https://github.com/user-attachments/assets/0e5c3bc6-bc98-4521-bf22-7a4992cd28f2)

Furthermore, when adding a new group in the same series from here, it will be recognized in priority by specifying a higher version without any modification to the original Group.ini-lua.

`MyGroup Fifth/Group.ini`
```Plain Text
#SERIES:
5:
MyGroup First:
MyGroup Second:
MyGroup Third:
MyGroup Fourth:
MyGroup Fifth;
```

`MyGroup Fifth/Group.lua`
```Lua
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
