# deskpanel, the panel

A dark bar along a side of a screen (the bottom unless you move it), with everything to start and switch programs, from
left to right:

| Part | Click | Right click |
|---|---|---|
| **The gsh logo** | the [applications menu](deskmenu): categories, search, session buttons | Menu Settings: the menu's sizes, its session buttons |
| **Launcher button** (a magnifier) | opens the [launcher](desklaunch) | |
| **Show desktop** | hides every window to show the desktop; a second click brings them back | |
| **Window list** | opens the [window list](desklist), or brings it to the front | |
| **Pinned programs** | starts the program | Start, Add to Desktop |
| **A button per window** on the current workspace (and windows on all workspaces) | brings it to the front; minimizes it when it is in front already | Minimize or Restore, Maximize or Unmaximize, Move to Workspace (the others), Close |
| **Workspaces** 1, 2, … | switches to that workspace | |
| **Network** (wired, Wi-Fi signal, limited, offline) | a pop-up: every device by kind with Connect or Disconnect, Wi-Fi networks, Airplane mode, the Networking switch, Reset Network (below) | Wi-Fi on or off, Airplane mode on or off, Networking on or off, Reset Network…, Network Settings… |
| **Sound** (a speaker: low, medium, high, muted) | a pop-up: mute, a volume slider, the outputs to choose from, Sound Settings… (below) | Mute or Unmute, Sound Settings… |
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

Pinned programs are started with `gtk-launch`, the launcher button runs `desklaunch`; all get the environment the
panel was started with, not its colours.

The show desktop button asks the window manager to show the desktop (`_NET_SHOWING_DESKTOP`), as
`deskwin showdesktop` does.

## The applications menu

The gsh logo opens [deskmenu](deskmenu), the applications menu, a program of its own that waits in the background:
the panel tells it where the logo is and on which side the panel lies, and it opens beside it. A right click on the
logo opens the [gsh Settings](deskprefs) window's Menu page. When deskmenu does not run, the panel starts it.

## Network

The network button shows the connection your traffic goes out through (the default route): wired, Wi-Fi with its
signal, a warning when the internet cannot be reached (only the local network, or a login page), offline when
nothing is connected. Hover for the connections, your address and whether the internet answers. It uses
NetworkManager through `nmcli` and follows every change as it happens (`nmcli monitor`).

A click opens a dark pop-up, each section only when there is something in it:

| Section | Shows | Does |
|---|---|---|
| **Wired** | Ethernet, bridges, bonds, VLANs: the connection, its device, its address; a bridge's members with it ("br0 via enp4s0"); "no cable" | **Disconnect** (asks first: over this link a remote session ends and cannot connect it again), **Connect** |
| **Wi-Fi** | the on/off switch, then the networks by signal, 🔒 when secured, the one in use in bold | a click connects: a saved network with its settings, an open one at once, a new secured one after its password (below); a click on the one in use disconnects, after a question. Enterprise (802.1X) and WEP networks: Network Settings |
| **Mobile Broadband** | modems, with their on/off switch | Connect, Disconnect |
| **Bluetooth** | Bluetooth network devices | Connect, Disconnect |
| **VPN** | NetworkManager's VPN and WireGuard connections | Connect, Disconnect |
| **Other** | devices other programs run (Tailscale, Docker, libvirt…), tunnels | shown only: NetworkManager does not run them |
| **Airplane mode** | every radio off: Wi-Fi, Bluetooth, mobile broadband (`rfkill block all`), or on again; shown when the computer has radios | a notification says which; the same as the airplane key |
| **Networking** | the switch for every connection at once | off asks first: from afar it cannot be turned on again |
| **Reset Network…** | | networking off, then on again by itself 3 seconds later; it runs apart from the panel, so it comes back on even if the panel ends meanwhile. A remote session pauses and should come back |
| **Network Settings…** | | MATE's connection editor (`nm-connection-editor`) |

The loopback, Wi-Fi Direct's helper device and containers' virtual cables (`veth…`) are left out.

A new secured Wi-Fi network asks for its password in a dark box ("Show the password" shows it). The password goes
to NetworkManager in a file only you can read (`passwd-file`), removed at once, not on nmcli's command line, where
every user could see it. When the connection fails, the new connection is deleted again, so a wrong password is not
kept. Failures come as notifications.

A saved Wi-Fi network whose password changed (NetworkManager says it needs one) asks for it the same way, and
connects again with it.

A notification tells when a connection comes up or goes down: wired, Wi-Fi, mobile broadband, Bluetooth, VPN,
WireGuard, and bridges or bonds of your own. Left out: the members of a bridge, the bridges and tunnels other programs
manage (Docker, libvirt, Tailscale), and what is already up when the panel starts.

### Is the internet there?

The icon says limited (no internet) only when it is so. While NetworkManager says limited, a login page or none:

- NetworkManager is asked to look again every 30 seconds and when the pop-up opens (by itself it looks only every
  few minutes, so the internet came back long before it showed);
- the panel looks itself, at the same moments: it fetches NetworkManager's own check address (the `[connectivity]`
  `uri=` of its settings, here `http://connectivity-check.ubuntu.com/`) with curl, the ordinary way. Its answer wins:
  the expected answer is **online** (the tooltip says "Internet: yes (NetworkManager's own check says limited)"),
  another page or a redirection is **a login page**, no answer is **no internet**.

Why: NetworkManager ties its check to one device. With two ports on one network (say a port of its own and one in a
bridge for virtual machines), Linux answers the router for either address on either port, the router sends the
answers to the other port, and the check tied to the first never sees them: "limited" while everything works. The
panel's look does not mind. To mend NetworkManager's own check too (it also puts its default route last, metric
+20000), make each port answer only for its own address:

```
sudo sh -c 'printf "net.ipv4.conf.all.arp_ignore = 1\nnet.ipv4.conf.all.arp_announce = 2\n" > /etc/sysctl.d/60-arp-two-ports.conf && sysctl -p /etc/sysctl.d/60-arp-two-ports.conf'
```

### In place of nm-applet

With these, MATE's network icon (nm-applet) is not needed: it runs only in the MATE session. One thing goes with it: nm-applet also answered NetworkManager when a connection wanted a password nobody saved
(a VPN, enterprise Wi-Fi). Without it, save such passwords once in **Network Settings…**; a connection that fails
for a missing password says so in its notification.

## Sound

The speaker before the tray shows the volume of the default output; hover for the volume, the output's name and
the hints. It uses `pactl`, so PipeWire (through its PulseAudio service) or PulseAudio, and follows every change
as it happens (`pactl subscribe`): another program, a volume key, MATE's sound settings.

| You do | It does |
|---|---|
| click | a dark pop-up beside the button: a mute button, the volume slider (arrow keys too) and the volume in %, the outputs to choose from (when there is more than one; the one chosen becomes the default output), **Sound Settings…** (MATE's volume control, else pavucontrol). Escape or a click elsewhere closes it |
| mouse wheel | 5 % louder or softer; louder unmutes |
| middle click | mute or unmute |
| right click | Mute or Unmute, Sound Settings… |

The button is there only when `pactl` is installed. When the sound server does not answer, the speaker shows muted
and a click says so; the panel keeps trying.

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

The panel never waits for an icon's program. When one hangs, its icon stays and does nothing until the program answers
again; the rest of the panel works on. (Before 0.1.8.17 a click on such an icon stopped the whole panel for 50 seconds.)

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
| **Screensaver Settings…** | the [gsh Settings](deskprefs) window's Screensaver page |
| **Displays…** | the [gsh Settings](deskprefs#displays) window's Displays page: the screens' layout |
| **Desktop Colour Mode** | Dark, Light, System: the [colour mode](Colour-Mode) of the whole desktop, as `desklist -m` sets it |

Each list leaves out what is set already. A choice of screen, position, size or background is saved in the settings
below and the panel starts again with it, in the same process (its tray icons wait for it and come back). The colour
mode is the desktop's: every gsh desktop program follows it, the panel too unless its background is the system theme
or a colour of its own.

- **Screen.** The panel is on one screen only. The one you choose also becomes the system's primary screen
  (`xrandr --output <connector> --primary`), where new windows, dialogs and programs that ask for the primary
  screen go; the panel sets it again each time it starts, after MATE has applied its own display settings (MATE's
  `~/.config/monitors.xml` is not changed). Without a choice, or when that screen is unplugged, the panel is on
  whichever screen is primary. The screen is a connector, not a monitor: with the cables swapped, the panel goes to
  the monitor now on that connector.
- **When the screens change** (a layout set, a screen plugged in or out, cables swapped), the panel looks again once
  they have held for 10 seconds. Other places or sizes, or its own screen now another one: it places itself again,
  and says so in `~/.gshdesktop/deskpanel.log` (with the layouts before and after; see [Logs](Settings#logs)). The
  same screens in another order, as after a monitor woke up: only which one is which is read again. A sleeping
  monitor that drops off and comes back every few seconds (some DisplayPort and HDMI monitors do) no longer moves it.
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
| `Panel/Position` | `"bottom"` | `top`, `bottom`, `left` or `right` |
| `Panel/Height` | `32` | its size across in pixels: the height at the top or bottom, the width at a side |
| `Panel/Background` | `-1` | `-1` the colour mode's background, `-2` the system theme's, or a colour (an integer, `&HRRGGBB`) |
| `Clock/Format` | `"ddd d mmm  hh:nn"` | the clock along the top or bottom, as Gambas `Format()` writes dates |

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
