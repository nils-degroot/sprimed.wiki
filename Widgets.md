# Widgets

![](./widgets.png)

Widgets contain two parts. The base and the style.

## Base

A widget base usually contains a watch widget containing some text, to be
embedded in the style.

Configuration is specific per base widget.

A base widget should always contain the following methods:

- `new(configuration)` Constructor for a base widget.
  [Explained here](https://www.lua.org/pil/16.1.html)
- `render_inner()` Returns the inner widget.

### Battery

Returns the battery percentage. Requires `acpi` to be installed

[Source](https://github.com/nils-degroot/sprimed/blob/master/widgets/base/battery.lua).

### Clock

Return a text clock.

[Source](https://github.com/nils-degroot/sprimed/blob/master/widgets/base/clock.lua).

### Df

Return the space free on the main disk.

[Source](https://github.com/nils-degroot/sprimed/blob/master/widgets/base/df.lua)

### Mem

Returns the percentage of memory used and the total amount used.

[Source](https://github.com/nils-degroot/sprimed/blob/master/widgets/base/mem.lua)

### Mpd

Returns the current song playing with mpd. Requires `mpd` and `mpc` to be installed

[Source](https://github.com/nils-degroot/sprimed/blob/master/widgets/base/mpd.lua)

## Style

A style wraps the base of a widget to a wanted format. Currently one style
exists as shown above.

For end to end user cases the style could be configured accordingly.

A style should always have the following methods:

- `new(config)` Constructor for the style.
- `render()` Render the entire widget.
