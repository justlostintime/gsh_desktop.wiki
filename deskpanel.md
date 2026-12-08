# deskpanel, the panel

A dark bar along the top of a screen, with everything to start and switch programs, from left to right:

| Part | Click | Right click |
|---|---|---|
| **Launcher button** (the gsh logo) | opens the [launcher](desklaunch) | |
| **Show desktop** | hides every window to show the desktop; a second click brings them back | |
| **Pinned programs** | starts the program | |
| **A button per window** on the current workspace (and windows on all workspaces) | brings it to the front; minimizes it when it is in front already | Minimize or Restore, Maximize or Unmaximize, Close |
| **Workspaces** 1, 2, … | switches to that workspace | |
| **System tray**: the status icons of programs (network, sound, Bluetooth, updates, the input language…) | goes to the program, which shows its own menu; the wheel too | the program's own menu |
| **Clock** | (hover: the full date) | |

Together with the [launcher](desklaunch) it does everything MATE's bottom panel does.

```
deskpanel [segment]     run the panel
deskpanel -q [segment]  stop it
```

It starts at login, 4 seconds after (see [Installation](Installation)). Only one panel runs for a segment.

## A dock

The panel tells the window manager it is a dock: it stays above the other windows, on every workspace, out of
the window list, and it reserves its height at the top of its screen, so maximized windows stop below it. Stopped,
it gives the space back. MATE's own panel keeps running beside it, except its notification area: the panel takes the
X11 tray over (see below).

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

The show desktop button asks the window manager to show the desktop (`_NET_SHOWING_DESKTOP`), as
`deskwin showdesktop` does.

## The system tray

Programs put their status icons in a tray in two ways, and the panel shows both, side by side before the clock:

- **On D-Bus**, as XApp status icons (`org.x.StatusIcon`): MATE's own applets (sound, network, power, updates) do,
  and `xapp-sn-watcher` turns the KDE and Ayatana icons (Bluetooth, RustDesk…) into them. The panel reads them from
  the session bus and changes as soon as an icon does. A click or the wheel is passed to the program, as MATE's
  status applet passes it, and the program opens its own menu below the icon. The panel registers as a status icon
  monitor (`org.x.StatusIconMonitor.deskpanel_<pid>`), so the programs keep their icons on the bus while it runs.
- **The old X11 tray** (`_NET_SYSTEM_TRAY_S0`), for programs that only know that one: IBus (the input language,
  EN) and the display icon of mate-settings-daemon. Their icons are embedded in the panel and get the clicks
  themselves. Only one program can be the X11 tray: the panel takes it over at start, from MATE's notification
  area too, which then stays empty.

Symbolic icons, made grey for a light background, are drawn in the colour of the text, as GTK does, so they show
on the dark panel; the X11 tray tells its icons that colour too (`_NET_SYSTEM_TRAY_COLORS`).

When the panel stops or starts again (a new [colour mode](Colour-Mode) starts it again), it first gives the X11
tray up and hands each icon back, so the programs wait for the next tray; left inside, an icon goes with the
panel's window and its program may end (IBus does). After an icon docked, the panel gives IBus its own engine
again, so it shows the language and not a plain keyboard.

If IBus's icon is gone anyway (its tray program ended), start it again: `/usr/libexec/ibus-ui-gtk3 &`, then
`ibus engine xkb:us::eng` (your engine, as `ibus engine` prints it) to show the language.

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
