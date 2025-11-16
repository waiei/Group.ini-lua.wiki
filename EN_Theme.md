[Home](Home) / [English](English)

[JP (Original)](JP_Theme)

# Theme Developers' Documentation

While using Group.ini or Group.lua in a theme requires reading and parsing these files, we distribute a parsing script to facilitate this process.

---

## Supported Versions

The Group.ini-lua parsing script has been tested and confirmed to work with the following versions:

* StepMania 5.0.12
* StepMania 5.1 beta2
* Project OutFox 0.4.19 LTS
* Project OutFox 0.5 (Pre043)

---

## Installation

Clone the repository or click the `Code` button on the top page and select `Download ZIP` to obtain the files.

**`Clone`**
```shell
git clone https://github.com/waiei/Group.ini-lua.git
````

**`Direct Download`**

![image](https://github.com/user-attachments/assets/d29239ca-80c6-4af8-8781-2965288fd5bd)

The three files actually used are `group_ini.lua`, `group_lua.lua` and `group_pack.lua`, located inside the `lua` folder.

<img width="469" height="256" alt="image" src="https://github.com/user-attachments/assets/42b29bdf-d9e7-4c04-a854-3329138a6dc0" />

-----

## Theme Integration

Store `group_ini.lua`, `group_lua.lua` and `group_pack.lua` in any folder within your theme, and call `group_lua.lua` into a global variable from a file located in your Scripts folder.

**`Example`**

```
📁MyTheme
  📁Scripts
    📁group
      📄group_ini.lua
      📄group_lua.lua
      📄group_pack.lua
    📄Sample.lua
  📄metrics.ini
  📄ThemeInfo.ini
```

For reference, we prepare the following `metrics.ini` to inherit the default theme.

`Themes/MyTheme/metrics.ini`

```ini
[Global]
FallbackTheme=default
```

Use `LoadActor` or `dofile` to load `group_lua` into a global variable.

`Themes/MyTheme/Scripts/Sample.lua`

```lua
GROUP = LoadActor('group/group_lua')
```

Using the assigned variable `GROUP` allows you to utilize the functionalities of Group.ini-lua.

`Songs/MyGroup/group.lua`

```lua
return {
  Name = 'Group Name'
}
```

`Themes/MyTheme/BGAnimations/ScreenTitleMenu overlay.lua`

```lua
GROUP:Scan()
SCREENMAN:SystemMessage(GROUP:Name('MyGroup'))

return Def.ActorFrame({})
```

![image](https://github.com/user-attachments/assets/69b2a6dd-da68-470a-a747-fd1f6ae3a6dc)

## Exposed Functions

### [Scan](EN_Theme_Scan)

Scans `Group.ini` / `Group.lua` files within group folders and makes the data available for use.

`Scan(string groupName)`

  * `groupName` (optional): The group name.

### Raw

Gets the specified parameter value in the Group.lua format.

`Raw(string groupName, string key)`

  * `groupName`: The group name.
  * `key` (optional): The parameter name.

### Name

Gets the value of the `Name` parameter for the specified group.

`Name(string groupName)`

  * `groupName`: The group name.

### GroupColor

Gets the value of the `GroupColor` parameter for the specified group.

`GroupColor(string groupName)`

  * `groupName`: The group name.

### Url

Gets the value of the `Url` parameter for the specified group.

`Url(string groupName)`

  * `groupName`: The group name.

### Comment

Gets the value of the `Comment` parameter for the specified group.

`Comment(string groupName)`

  * `groupName`: The group name.

### OriginalName

Gets the value of the `OriginalName` parameter for the specified song.

`OriginalName(song song)`

  * `song`: Song object.

### MenuColor

Gets the value of the `MenuColor` parameter for the specified song.

`MenuColor(song song)`

  * `song`: Song object.

### MeterType

Gets the value of the `MeterType` parameter for the specified song.

`MeterType(song song)`

  * `song`: Song object.

### LyricType (Scheduled for Removal)

Gets the value of the `LyricType` parameter for the specified song.<br>
This function is scheduled for removal. Please use **`Custom`** instead.

`LyricType(song song)`

  * `song`: Song object.

**Returns:** `(Defined Value: mixed, Per-Song Parameters: table)`

### Custom

Gets the value of a specified parameter for a group or song.

`Custom(string/song groupOrSong, string key, string defineName)`

  * `groupOrSong`: Group name or Song object.
  * `key`: The parameter name.
  * `defineName` (optional): The definition name.

**Returns:** `(Defined Value: mixed, Per-Song Parameters: table)`

### GroupSort

Gets the songs within a group, sorted according to the Group.ini-lua rules.

`GroupSort(string groupName)`

  * `groupName`: The group name.

### Sort

Creates the definition file for Preferred Sort.

`Sort(string sortName, bool groupNameSort, table option)`

  * `sortName`: The name of the Preferred Sort definition file.
  * `groupNameSort` (optional): Sort groups by the Group.ini-lua `Name` parameter. (Default: true)
  * `option` (optional): Filter options (e.g., `{FilterMode='Only', GroupList={'GroupA'}}`).

### AddKey

Defines a new parameter to be handled.

`AddKey(string key, string typeString, mixed define)`

  * `key`: The parameter name.
  * `typeString`: One of number/string/table/mixed/function.
  * `define` (optional): The value to be set when the definition is not configured.

### Fallback

Gets the default value for the specified parameter.

`Fallback(string key)`

  * `key`: The parameter name.

### Define

Gets the definitions for the specified parameter.

`Define(string groupName, string key)`

  * `groupName`: The group name.
  * `key`: The parameter name.