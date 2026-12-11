# deskdisplay, the Displays window

The window that arranges the screens: which are on, their resolution and refresh rate, rotation, mirroring, the
primary one, and where each sits beside the others. It replaces MATE's Displays window (which manages three screens
at most) and arandr. It needs only the `xrandr` command (`x11-xserver-utils`, part of every X11 desktop).

```
deskdisplay [segment]     the window (started again, it brings the open one forward)
```

It opens from the [panel](deskpanel)'s right click (**Displays…**) and from **Displays** under Preferences in the
[applications menu](deskmenu). It follows the desktop's [colour mode](Colour-Mode), dark by default.

## The window

The top shows every connected screen to scale, named by its connector and the monitor's own name (from its EDID),
with its resolution and refresh rate; the primary one has a ★. Drag a screen to move it: let go, and its edges
snap to the nearest edges of the others (within 48 pixels); the whole layout is then moved so it starts at the top
left. A click picks a screen for the settings below:

| Setting | |
|---|---|
| **Screen** | the screen picked, also by clicking it above |
| **On** | on or off; a screen turned on is placed to the right of the others. One screen at least stays on |
| **Resolution** | the screen's modes, the monitor's preferred one first |
| **Refresh rate** | the rates of that resolution |
| **Rotation** | normal, left, upside down, right |
| **Mirror** | none, left to right, top to bottom, both |
| **Primary** | the primary screen: where the [panel](deskpanel) is, and where new windows and dialogs open |
| **Position** | the exact place, in pixels |

Nothing changes on the screens until **Apply**.

**Apply** sets the layout with one `xrandr` command, then asks *Keep this layout?*. **Keep** keeps it; **Go Back**,
closing the box, or no answer within 15 seconds puts the layout before back, so a layout that leaves the screens
dark cannot stay.

**Identify** shows each screen's connector and monitor name in the middle of it for three seconds.

**Reset** reads the layout the screens show now again, dropping the changes not applied.

## Remembering

deskdisplay saves nothing itself. The [display plugin](desksettings#display) of desksettings sees every new
layout and saves it for the screens connected, whatever set it (this window, arandr, xrandr), and sets it again at
login and when screens are plugged in or out.
