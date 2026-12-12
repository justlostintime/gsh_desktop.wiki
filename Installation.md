# Installation

## What it needs

- [gsh](https://github.com/justlostintime/gsh) 1.8.5, package revision 15 or later. Its packages bring the shmmem
  library the desktop uses (`westwood-sharedmem` 3.25 or later).
- Gambas 3 with `gb.gtk3`, `gb.desktop`, `gb.desktop.x11` and `gb.dbus` (the panel's tray), libxcb and `xrandr`
  (`x11-xserver-utils`; both are part of every X11 desktop).
- An X11 session. Wayland does not let a program watch other programs' windows, and deskd refuses to start there.
- Tested in MATE on Ubuntu.

## Install

```
git clone https://github.com/justlostintime/gsh_desktop.git
cd gsh_desktop
./install.sh
```

`install.sh` installs for your user only, nothing needs root. The screensaver locks with xsecurelock, which you
install once yourself: `sudo apt install xsecurelock`.


- the programs `deskd`, `deskicons`, `deskpanel`, `deskmenu`, `desklaunch`, `desklist`, `desknotify`, `deskscreen`, `desksettings`, `deskdisplay` and `deskwin` into `~/.local/bin` (it warns when that is not in your `PATH`)
- seven autostart entries into `~/.config/autostart`: the [settings daemon](desksettings) starts 1 second after login, deskd 2 seconds after, the
  [desktop](deskicons) and the [screensaver](deskscreen) 3 seconds after login (the desktop turns caja's desktop off, the screensaver turns mate-screensaver off once xsecurelock is installed), the [panel](deskpanel) 4 seconds after login, the [launcher](desklaunch) and the [applications menu](deskmenu) hidden 5 seconds after login. The [window list](desklist) is
  installed but not started: the panel's window list button opens it.
- the D-Bus service file `org.freedesktop.Notifications.service` into `~/.local/share/dbus-1/services`: D-Bus
  starts [desknotify](desknotify) with the first notification, instead of MATE's notification daemon.
- the menu entries Screensaver and Displays (under Preferences) into `~/.local/share/applications`.
- desksettings' plugins into `~/.local/share/gsh-desktop/desksettings`.
- the gsh logo as the icon `gsh-desktop`, into `~/.local/share/icons/hicolor/scalable/apps`. MATE's *Startup Applications* lists them and can turn either off.

To start them now without logging out:

```
desksettings &
deskd > /dev/null &
deskicons &
deskscreen &
deskpanel &
desklaunch --hidden &
deskmenu --hidden &
```

## A keyboard shortcut

The launcher opens with any key you choose: in MATE, *Control Center → Keyboard Shortcuts → Add*, name it
"gsh desktop launcher", command `desklaunch`, then click its shortcut and press the keys (for example
Ctrl+Alt+Space). install.sh does not change your settings. The [shortcuts plugin](desksettings#shortcuts) of
desksettings runs the shortcuts made there.

The installed programs are copies. After changing anything in the clone, run `./install.sh` again.

## Remove

```
./install.sh --uninstall
```

stops deskd, the desktop, the window list, the panel, the launcher and the notification pop-ups and removes the programs, the
autostart entries, the D-Bus service file and the icon (MATE's notification daemon then shows notifications again), and turns caja's desktop back on, which
[deskicons](deskicons) turned off, and MATE's settings daemon on again (its plugins, and its start at login, which
[desksettings](desksettings) turned off). Log in again and MATE's own parts are as they were.

The image file `~/.gshdesktop/<user>desk.image` (the saved [desktop segment](Desktop-Segment), for example your
[colour mode](Colour-Mode)) stays, with the rest of `~/.gshdesktop`: your [settings](Settings), handlers and the log. Delete the folder to
start afresh.
