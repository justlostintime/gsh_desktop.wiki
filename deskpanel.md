# deskpanel, the panel

A dark bar along the top of a screen, with everything to start and switch programs:

| Part | Click | Right click |
|---|---|---|
| **Launcher button** (the gsh logo) | opens the [launcher](desklaunch) | |
| **Pinned programs** | starts the program | |
| **A button per window** on the current workspace (and windows on all workspaces) | brings it to the front; minimizes it when it is in front already | Minimize or Restore, Maximize or Unmaximize, Close |
| **Workspaces** 1, 2, … | switches to that workspace | |
| **Clock** | (hover: the full date) | |

```
deskpanel [segment]     run the panel
deskpanel -q [segment]  stop it
```

It starts at login, 4 seconds after (see [Installation](Installation)). Only one panel runs for a segment.

## A dock

The panel tells the window manager it is a dock: it stays above the other windows, on every workspace, out of
the window list, and it reserves its height at the top of its screen, so maximized windows stop below it. Stopped,
it gives the space back. MATE's own panel is not touched; both can run.

## What it shows

It follows [the desktop segment](Desktop-Segment) and changes as soon as something there does:

- the windows, the active one and the workspaces from [deskd](deskd) (`deskwindows`, `deskactive`,
  `deskworkspace`, `deskworkspaces`)
- the pinned programs from the [launcher](desklaunch) (`desklaunchpinned`): pin and unpin there, with a right
  click, and the panel follows
- the [colour mode](Colour-Mode) (`deskmode`): dark unless set otherwise

A window button shows the window's own icon, or, when it has none, the icon of its program from your icon theme
(by its window class). Long titles end in "…"; the whole title is the button's tooltip. Minimized windows are
dimmed, the active one is pressed.

Pinned programs are started with `gtk-launch`, the launcher button runs `desklaunch`; both get the environment the
panel was started with, not its colours.

## Settings

In `~/.gshdesktop/config/deskpanel.conf` (see [Settings](Settings)), all optional:

| Key | Default | |
|---|---|---|
| `Panel/Screen` | `0` | the screen it is on, from 0 |
| `Panel/Height` | `32` | its height in pixels |
| `Clock/Format` | `"ddd d mmm  hh:nn"` | the clock, as Gambas `Format()` writes dates |

For example, the panel on the second screen with a 24-hour clock with seconds:

```
[Panel]
Screen=1

[Clock]
Format="hh:nn:ss"
```

Restart the panel after a change: `deskpanel -q; deskpanel &`.

## The icon

The launcher button shows the gsh logo. `install.sh` installs it as the icon `gsh-desktop`
(`~/.local/share/icons/hicolor/scalable/apps/gsh-desktop.svg`), so other programs and `.desktop` files can use it
too.
