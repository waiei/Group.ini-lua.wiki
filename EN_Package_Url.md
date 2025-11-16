[Home](Home) / [English](English) / [EN_Package](EN_Package)

[JP (Original)](JP_Package_Url)

# Url: Defining the Package URL

**Supported Themes:** `None`

You can specify a URL if the package has a dedicated website, such as a distribution site or an introductory page.<br>
How the defined URL is utilized depends entirely on the theme's implementation.

- This parameter is defined once per group.
- This parameter cannot be written across multiple lines.

---

## Basic Usage

Specify the URL for the `URL` key.

`Group.ini`
```Plain Text
#URL:https://github.com/waiei/Group.ini-lua/;
````

Specify the URL as a string for the `Url` key.

`Group.lua`

```lua
return {
    Url = 'https://github.com/waiei/Group.ini-lua/',
}
```