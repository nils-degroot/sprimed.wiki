# Menu

Within this namespace a couple menu related menus/items/etc...

## Force icon

Changes the icon of the tasklist to the given mapping

### Example

```lua
local icon_path = os.getenv("HOME") .. "/.icons/Gruvbox-Material-Dark/32x32/"

require("sprimed.menu.force-icon")({
    ["Firefox"] = icon_path .. "categories/firefox-nightly.svg",
    ["Thunderbird"] = icon_path .. "categories/thunderbird.svg",
    ["Surf"] = icon_path .. "categories/internet-web-browser.svg",
    ["Steam"] = icon_path .. "categories/steam.svg",
})
```

## Logout popup

Not stable yet nor configurable yet

![Logout popup](./logout-popup.png)

### Example

```lua
local logout_popup = require("sprimed.menu.logout-popup")

logout_popup.launch()
```
