# Colour mode

The gsh desktop is dark unless you choose otherwise, even when your MATE theme is light.

| Mode | Colours |
|---|---|
| `dark` | always dark (the default) |
| `light` | always light |
| `system` | whatever your desktop theme is; [deskd](deskd)'s `desktheme` says whether that is dark or light |

Choose it from the [panel](deskpanel)'s right-click menu, *Desktop Colour Mode*, the [window list](desklist)'s
right-click menu, *Colours*, or from a terminal:

```
desklist -m light
```

The mode is the variable `deskmode` in [the desktop segment](Desktop-Segment), so every part of the desktop sees it
and is told when it changes. [deskd](deskd) saves each change in `~/.gshdesktop/config/desktop.conf` and puts it back
into the segment when it starts, so it lasts across logins (see [Settings](Settings)).

The [panel](deskpanel), the window list and the [launcher](desklaunch) follow it, and so do the other gsh windows.
Old X programs (xterm, xcalc, Motif, Tk, Emacs) follow it too: desksettings' [xrdb plugin](desksettings#xrdb) puts
the mode's colours in the X resources.

The colours come from GTK: desklist runs with `GTK_THEME=Adwaita:dark` (or `Adwaita` for light), so its menus and
scroll bars follow too. GTK reads the theme only when a program starts, so desklist starts itself again when the mode changes.
