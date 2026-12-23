# gsh_desktop

> **In development.** Programs, options and variables may still change.

> ⚠️ **The first login takes longer: please be patient.** Gambas compiles the desktop's shared library and every
> part once, about half a minute (40 s in a 2-processor VM; longer on a slow computer). The gsh logo shows within a
> moment of the login, then the [start-up screen](deskstart): a note that this is the first start, and an icon for
> each part that lights up as the part comes to life. Nothing has crashed: leave it alone until the panel appears. Later
> logins take a few seconds; after an upgrade the changed parts compile again.

gsh_desktop is a Linux desktop scripted with [gsh](https://github.com/justlostintime/gsh), the Gambas shell. Every
part is a small Gambas script that you can read, change and run again without building anything.

It runs on X11. The login screen offers two desktops: **gsh desktop**, made only of these programs, and **MATE**,
MATE's own desktop as it was (see [Installation](Installation#two-desktops-at-login)). Dark colours are the default
everywhere.

## The parts

| Program | What it does |
|---|---|
| [deskwm](deskwm) | The window manager: frames, moving and sizing, Alt+Tab, the window menu, snapping to the screen's edges (top: maximized, left or right: half), any number of screens. Replaces marco. |
| [desksession](desksession) | The session manager: starts the session's programs in order, serves programs as MATE's would, ends the session (asking programs, honouring what holds it back). Replaces mate-session in the gsh desktop. |
| [deskd](deskd) | The desktop daemon. It watches windows, workspaces and the theme, publishes them as variables, and runs your [handler scripts](Event-Handlers) when something happens. |
| [deskicons](deskicons) | The desktop: the background and the icons of your Desktop folder, never under a panel. Replaces caja's desktop. |
| [desklist](desklist) | The window list, dark by default. Click to bring a window to the front, right click for its actions. |
| [deskpanel](deskpanel) | The panel along a side of a screen: the gsh logo for the applications menu, launcher button, show desktop, pinned programs, windows, workspaces, network, sound, system tray, clock. |
| [deskmenu](deskmenu) | The applications menu: categories, a regular expression search, the session buttons; a right click on a program pins it, adds it to the desktop or edits its entry. |
| [desklaunch](desklaunch) | The launcher: type part of a name, Enter starts it. Waits in the background for your shortcut. |
| [desknotify](desknotify) | The notification pop-ups, dark, in a corner of the primary screen. D-Bus starts it with the first notification. |
| [deskpolkit](deskpolkit) | The password box: when a program needs the administrator (updates, Synaptic, pkexec, printers, disks), it asks for your password. Replaces MATE's polkit agent. |
| [desksettings](desksettings) | The settings daemon: plugins (gsh scripts) for each area: the theme, fonts and cursor every program reads, the screen layout, kept for each set of screens, the keyboard, the mouse, your own shortcuts, the media keys, old X programs' colours, the clipboard manager, the low disk space warning and mounting drives when they are plugged in. In place of mate-settings-daemon. |
| [deskprefs](deskprefs) | The gsh Settings window: every setting of the desktop, page by page (drives, appearance, windows, mouse, keyboard, shortcuts, sound, default programs, startup programs, panel, menu, desktop icons, desktop toys, notifications, screensaver, power, displays, system). |
| [deskscreen](deskscreen) | The screensaver: blank, a dim clock or a slideshow when idle, and the lock (the login screen's, or xsecurelock). Replaces mate-screensaver. |
| [desksoftware](Optional-Apps#desktop-software) | Desktop Software, in the main menu: the optional apps, to install, update, open and remove. |
| [deskstart](deskstart) | The start-up screen (with desksplash, the first picture at login, and deskgo, the login screen's command): compiles the shared library once at a first login, then shows each part coming to life (an icon per part, grey, then bright). |
| [desktoys](desktoys) | The desktop toys: a clock, a music player, the weather, sticky notes, dials for the computer, the network and temperatures, a calendar and a shrimp. Installed one by one in gsh Settings. |
| [deskwin](deskwin) | Window actions from the command line: activate, minimize, maximize, move, close, workspaces. |
| [gsh_assets](gsh_assets) | The parts of the desktop from an icon in the panel's tray: every program, Settings page and plugin, opened in an editor, saved as your own copy. |

They share their state through [the desktop segment](Desktop-Segment), a shared memory segment that any Gambas
script can read.

More programs, each a package of its own that can be removed: [Optional apps](Optional-Apps).

## Pages

- [Installation](Installation)
- [deskwm](deskwm)
- [desksession](desksession)
- [deskd](deskd), [Event handlers](Event-Handlers)
- [deskicons](deskicons)
- [desklist](desklist), [Colour mode](Colour-Mode)
- [deskpanel](deskpanel)
- [desklaunch](desklaunch)
- [deskprefs](deskprefs)
- [desknotify](desknotify)
- [deskpolkit](deskpolkit)
- [deskscreen](deskscreen)
- [desksettings](desksettings)
- [deskstart](deskstart)
- [desktoys](desktoys)
- [deskwin](deskwin)
- [gsh_assets](gsh_assets)
- [Optional apps](Optional-Apps): the Gambas Playground
- [Settings](Settings)
- [The desktop segment](Desktop-Segment): writing your own desktop programs
- [Status and plans](Status-and-Plans)

## License

gsh_desktop is free software under the [GNU General Public License version 2](https://github.com/justlostintime/gsh_desktop/blob/master/LICENSE) or (at your option) any later version.
