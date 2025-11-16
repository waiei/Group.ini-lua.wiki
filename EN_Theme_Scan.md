[Home](Home) / [English](English) / [EN_Theme](EN_Theme)

[JP (Original)](JP_Theme_Scan)

## Scan

### Retrieve Folder Information

`Scan(string groupName)`

  * `groupName` (option): The group name

This function initializes `Group_lua` for use.
**It is mandatory to execute this function** before utilizing any other function.

When `Group.ini` is read, a process to convert it to the `Group.lua` format is performed.
For performance optimization, once `Scan()` is executed, the data is **not reloaded** until `Scan()` is executed again.

If a group folder name is provided in `groupName`, only that specific group will be reloaded.

**`Example Usage`**

```lua
GROUP:Scan()
```