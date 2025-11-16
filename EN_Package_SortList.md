[Home](Home) / [English](English) / [EN_Package](EN_Package)

[JP (Original)](JP_Package_SortList)

# SortList: Sorting Songs within a Group

**Supported Themes:** `WAIEI CitMin`, `WAIEI2 *`, `WAIEI *` *HIDDEN is not supported

In StepMania, in addition to the default group folder sort, there is a user sort (Preferred sort).
By using `SortList` in Group.ini/lua, you can generate the file required for Preferred sort, allowing you to define songs in any order you like.
In `Group.ini`, separate keys (`#SORTLIST_FRONT` and `#SORTLIST_REAR`) were used for front and rear sorting, but in `Group.lua`, they are unified under `SortList`.

We will explain this using the following song folder names within a group as an example:
`bossSong` `default` `songA` `songB` `songC`

The default group sort (alphabetical order) results in the following sequence:
`bossSong`→`default`→`songA`→`songB`→`songC`

---

## Basic Usage

In `Group.ini`, Front and Rear are defined as separate parameters.

The songs are sorted first by the order of `SortList_Front`, followed by unlisted songs, and then `SortList_Rear`, in the sequence of the defined folder names.

`Group.ini`

```Plain Text
#SORTLIST_FRONT:songC:songA:songB;
#SORTLIST_REAR:bossSong;
````

Although it can be written on a single line, line breaks are recommended as it makes the file extremely difficult to read.
By inserting line breaks, you can also add comments in between entries.

```plain Text
#SORTLIST_FRONT:
songC:
songA:
songB;
#SORTLIST_REAR:
bossSong;
```

-----

In `Group.lua`, create the `Front` and `Rear` keys within the `SortList` key, listing the target song folder names.

`Group.lua`

```lua
return {
    SortList = {
        Front = {
            'songC',
            'songA',
            'songB',
        },
        Rear = {
            'bossSong',
        },
    },
}
```

First, songs are sorted in the order: Front → Unspecified → Rear. Then, the songs within each section are sorted by the order of the folder names defined in the list.
In the case above, the songs are sorted as follows:
`songC`→`songA`→`songB`→`default`→`bossSong`

-----

## Defining Keys Other Than Front/Rear

This functionality is not available in `Group.ini`.

-----

In `Group.lua`, you can define values similar to `OriginalName` or `MenuColor`, but you can also omit them.
If written without omission, the definition looks like this:

`Group.lua`

```lua
return {
    SortList = {
        {
            Default = 0
            Front = -1,
            Rear = 1,
        },
        Front = {
            'songC',
            'songA',
            'songB',
        },
        Rear = {
            'bossSong',
        },
    },
}
```

In `Group.lua`, you can change the sort order of the keys themselves (such as Front/Rear).
You can also define key names other than `Front` and `Rear`.

`Group.lua`

```lua
return {
    SortList = {
        {
            Default = 10
            BeforeDefault = 9,
            New = 2,
            Front = 1,
        },
        BeforeDefault = {
            'songC',
            'songA',
        },
        New = {
            'songB',
        },
        Front = {
            'bossSong',
        },
    },
}
```

The keys are sorted by their defined value, and then the songs within each key's list are sorted by the specified folder order.
In other words, the sorting is done in the order: `Front` → `New` → `BeforeDefault` → `Default`, and then the individual song folders within those sections are sorted.
The resulting sequence is as follows:
`bossSong`→`songB`→`songC`→`songA`→`default`

### Default Hidden Songs

`#SORTLIST_HIDDEN` is included in `Group.ini`.
Song folders defined under `Hidden` will be hidden during the Preferred sort.
They will only become visible when using other sorts, such as Title sort or BPM sort.

`Group.ini`

```plain Text
#SORTLIST_FRONT:songC;
#SORTLIST_REAR:bossSong;
#SORTLIST_HIDDEN:songA:songB;
```

-----

In `Group.lua`, the `Hidden` key has special treatment, separate from `Default`, `Front`, and `Rear`.

`Group.lua`

```lua
return {
    SortList = {
        Front = {
            'songC',
        },
        Rear = {
            'bossSong',
        },
        Hidden = {
            'songA',
            'songB',
        },
    },
}
```

In this case, the sequence will be as follows, and `songA` and `songB` will not be displayed in the list:
`songC`→`default`→`bossSong`