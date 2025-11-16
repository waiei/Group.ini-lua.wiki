[Home](Home) / [English](English) / [EN_Package](EN_Package)

[JP (Original)](JP_Package_OriginalName)

# OriginalName: Treating Songs as Belonging to a Specified Group

**Supported Themes:** `WAIEI CitMin`, `WAIEI2`

In some themes that implement features like rival scores, functionality may fail if the song's group folder name does not exactly match the expected name.
For example, if you release a new series of a package and the group folder name is changed, the songs from the old package might be treated as completely different songs.

The **OriginalName** parameter allows you to specify the *expected* group folder name on a per-song basis.
The specific behavior resulting from this definition depends entirely on the theme's implementation.

- This parameter can be defined per song.

---

## Basic Usage (Default Value)

Set the group folder name as a string for the `OriginalName` key.
Since this is a folder name, multibyte characters are generally not used.

`Group.ini`
```Plain Text
#ORIGINALNAME:Folder name;
````

`Group.lua`

```lua
return {
    OriginalName = 'Folder name',
}
```

-----

## Per-Song Setting

In `Group.ini`, you can define multiple entries separated by a colon (`:`). Song folders are separated by a pipe character (`|`).

`Group.ini`

```plain Text
#ORIGINALNAME:Folder name:Original name|songA|songB|songC;
```

Although it can be written on a single line, line breaks are highly recommended as it makes the file extremely difficult to read.
By inserting line breaks, you can also add comments in between entries.

```plain Text
#ORIGINALNAME:
// Default
Folder name
:
// Original
Original name
|songA
|songB
|songC
;
```

-----

In `Group.lua`, create a sequential table (without keys) and define the `Default` key along with any arbitrary keys within it.
For each key, specify the folder name you want the songs to be treated as belonging to.
Next, at the same level as the sequential table, create a key with the same name as your arbitrary key (e.g., `Sample`) and list the target song folders.

`Group.lua`

```lua
return {
    OriginalName = {
        {
            Default = 'Folder name',
            Sample = 'Original name',
        },
        Sample = {
            'songA',
            'songB',
            'songC',
        },
    },
}
```

In the example above, songs in the `songA`, `songB`, and `songC` folders will be treated as songs belonging to the group folder named **`Original name`**.