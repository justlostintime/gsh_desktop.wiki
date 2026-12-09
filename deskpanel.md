# deskpanel, the panel

A dark bar along a side of a screen (the top unless you move it), with everything to start and switch programs, from
left to right:

| Part | Click | Right click |
|---|---|---|
| **The gsh logo** | the applications menu, by category, with a search and the session items (below) | which session items the menu shows |
| **Launcher button** (a magnifier) | opens the [launcher](desklaunch) | |
| **Show desktop** | hides every window to show the desktop; a second click brings them back | |
| **Window list** | opens the [window list](desklist), or brings it to the front | |
| **Pinned programs** | starts the program | |
| **A button per window** on the current workspace (and windows on all workspaces) | brings it to the front; minimizes it when it is in front already | Minimize or Restore, Maximize or Unmaximize, Move to Workspace (the others), Close |
| **Workspaces** 1, 2, … | switches to that workspace | |
| **System tray**: the status icons of programs (network, sound, Bluetooth, updates, the input language…) | goes to the program, which shows its own menu; the wheel too | the program's own menu |
| **Clock** | (hover: the full date) | the panel's menu |
| **An empty part** of the panel | | the panel's menu: screen, position, size, background (below) |

Together with the [launcher](desklaunch) it does everything MATE's bottom panel does.

```
deskpanel [segment]     run the panel
deskpanel -q [segment]  stop it
```

It starts at login, 4 seconds after (see [Installation](Installation)). Only one panel runs for a segment.

## A dock

The panel tells the window manager it is a dock: it stays above the other windows, on every workspace, out of
the window list, and it reserves its size along its side of the screen, so maximized windows stay clear of it. Stopped,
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

Pinned programs and the menu's programs are started with `gtk-launch`, the launcher button runs `desklaunch`; all get the environment the
panel was started with, not its colours.

The show desktop button asks the window manager to show the desktop (`_NET_SHOWING_DESKTOP`), as
`deskwin showdesktop` does.

## The applications menu

A click on the gsh logo (on its release) opens a menu of the installed programs by category, as MATE's: Accessories, Education,
Games, Graphics, Internet, Office, Programming, Science, Sound & Video, System Tools, Universal Access, Preferences,
Other. A category shows only when it has programs; each is sorted by name, with the program's icon.

The programs are those MATE's menu shows: the `.desktop` files in `~/.local/share/applications` and the
`applications` folder of every `$XDG_DATA_DIRS` folder (your own file of a program wins), less the hidden ones
(`NoDisplay`, `Hidden`, not for MATE by `OnlyShowIn`/`NotShowIn`, a missing `TryExec`, screensavers). A program is in
every category it names (`Categories`), as in MATE: Accessories leaves system, settings and accessibility programs to
their own menus, Preferences leaves system ones to System Tools, Other has what no menu took. The menu is made again
only when an applications folder changes.

### Search

**Search…**, the first item, opens a box under the logo with every program listed. Type a regular expression (PCRE,
case ignored): the list keeps the programs whose name, generic name, description, keywords, command or desktop id
match it, sorted by name, each with its icon and description. For example `^g` (names starting with g), `vnc|remote`,
`edit.*text`. While an expression is not complete yet (`(abc`, `[a-`) the line under the list says so.

Up and Down (PageUp, PageDown) move in the list, Enter or a click starts the selected program, Esc or a click
elsewhere closes the box.

### Lock, log out, shut down

The menu ends with the session's items, each only when this system allows it (logind's `CanSuspend`, `CanReboot`,
`CanPowerOff`). They name what they act on, your login name or the computer's (here `brian` and `brian-GT-R-PRO`):

| Item | Does |
|---|---|
| **Lock the Screen** | `mate-screensaver-command -l` (else `xdg-screensaver lock`) |
| **Switch to Another User** | `dm-tool switch-to-greeter`: the login screen, your session kept |
| **Log Out brian…** | asks, then MATE's session manager logs out (programs are asked to close first) |
| **Suspend brian-GT-R-PRO…** | asks, locks the screen (unless turned off, below), then `systemctl suspend` |
| **Restart brian-GT-R-PRO…**, **Shut Down brian-GT-R-PRO…** | ask, then through the session manager (`RequestReboot`, `RequestShutdown`) |

Without MATE's session manager, log out, restart and shut down go to `loginctl terminate-session` and `systemctl`.

The question is the panel's own box, dark: its title and question name the user and the computer ("Log out brian
now?", "Restart brian-GT-R-PRO now?" – on a computer reached remotely you see which one), the go-ahead button
(mild green-grey, Enter) names the action again, Cancel is Esc. Every button there sets its own text colour: gb.gtk3
draws a button's default text in the theme's selected colour while the pointer is over it, dark on a dark button,
which made the go-ahead button of Gambas's `Message.Question` unreadable.

A right click on the logo:

- lists the six with a tick each: untick one and the menu no longer shows it, e.g. Restart and Shut Down on a
  computer used through remote access (`Session/Hidden`, below);
- **Lock the screen on suspend**, on at first: off, Suspend only sleeps, and wakes without a password
  (`Session/LockOnSuspend`).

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

## The panel's menu

Right click an empty part of the panel (between the window buttons, a gap, or the clock):

| Item | Choices |
|---|---|
| **Screen** | the other screens, by connector and size, the primary one marked ("Screen 2: DisplayPort-0, 1920×1080"); the one chosen becomes the system's primary screen |
| **Position** | Top, Bottom, Left, Right: only the sides of that screen at the edge of the whole desktop |
| **Size** | 24, 28, 32, 40 or 48 pixels across |
| **Background** | *Desktop colour mode* (dark, light or system, as the [colour mode](Colour-Mode) is), *System theme* (always your own GTK theme), *Colour…* (any colour you pick) |
| **Desktop Colour Mode** | Dark, Light, System: the [colour mode](Colour-Mode) of the whole desktop, as `desklist -m` sets it |

Each list leaves out what is set already. A choice of screen, position, size or background is saved in the settings
below and the panel starts again with it, in the same process (its tray icons wait for it and come back). The colour
mode is the desktop's: every gsh desktop program follows it, the panel too unless its background is the system theme
or a colour of its own.

- **Screen.** The panel is on one screen only. The one you choose also becomes the system's primary screen
  (`xrandr --output <connector> --primary`), where new windows, dialogs and programs that ask for the primary
  screen go; the panel sets it again each time it starts, after MATE has applied its own display settings (MATE's
  `~/.config/monitors.xml` is not changed). Without a choice, or when that screen is unplugged, the panel is on
  whichever screen is primary.
- **The pointer at login.** When the panel starts after you log in, it puts the mouse pointer in the middle of its
  screen, the primary one. Once a login only: a marker in `$XDG_RUNTIME_DIR` (emptied at logout) keeps a restart
  of the panel from moving it.
- **Position.** The space a panel keeps free is measured from the edge of the whole desktop, all screens together.
  On a side where another screen joins, it would take that screen's space too, so the menu does not offer it:
  with screens side by side, Left is there only on the leftmost screen and Right only on the rightmost; Top and
  Bottom on all of them. Move the panel to another screen first for another side.
- **At the left or right** the panel is narrow: every button is an icon only (the window title is its tooltip),
  one under the other, both trays down the bar, the clock in two lines.
- **A colour of your own**: the text and the symbolic icons become light on a dark colour and dark on a light one.
  Pressed buttons (the active window, the current workspace) keep the theme's dark pressed look, with the theme's
  light text on it. Some X11 tray icons draw their
  own colours (mate-settings-daemon's display icon stays light).

## Settings

In `~/.gshdesktop/config/deskpanel.conf` (see [Settings](Settings)), all optional; the menu writes the first four:

| Key | Default | |
|---|---|---|
| `Panel/Screen` | the primary screen | the screen it is on, by its connector (`HDMI-A-1`, `DisplayPort-0`, as `xrandr --listmonitors` names them) |
| `Panel/Position` | `"top"` | `top`, `bottom`, `left` or `right` |
| `Panel/Height` | `32` | its size across in pixels: the height at the top or bottom, the width at a side |
| `Panel/Background` | `-1` | `-1` the colour mode's background, `-2` the system theme's, or a colour (an integer, `&HRRGGBB`) |
| `Clock/Format` | `"ddd d mmm  hh:nn"` | the clock along the top or bottom, as Gambas `Format()` writes dates |
| `Session/Hidden` | `""` | the session items the menu leaves out, with commas: `lock`, `switch`, `logout`, `suspend`, `reboot`, `shutdown` |
| `Session/LockOnSuspend` | `true` | lock the screen before Suspend |

For example, the panel on the screen at DisplayPort-0 (made the primary one) with a 24-hour clock with seconds:

```
[Panel]
Screen="DisplayPort-0"

[Clock]
Format="hh:nn:ss"
```

Restart the panel after a change: `deskpanel -q; deskpanel &`.

## The icon

The applications menu's button shows the gsh logo. `install.sh` installs it as the icon `gsh-desktop`
(`~/.local/share/icons/hicolor/scalable/apps/gsh-desktop.svg`), so other programs and `.desktop` files can use it
too.
