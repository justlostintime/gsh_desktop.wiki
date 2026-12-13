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

`install.sh` installs for your user; only the login screen's choice needs root, and install.sh prints the two
commands for it (below). The screensaver locks with xsecurelock, which you install once yourself:
`sudo apt install xsecurelock`.


- the programs `deskwm`, `deskwmstart`, `deskchoose`, `deskd`, `deskicons`, `deskpanel`, `deskmenu`, `desklaunch`, `desklist`, `desknotify`, `deskscreen`, `desksettings`, `deskdisplay` and `deskwin` into `~/.local/bin` (it warns when that is not in your `PATH`)
- seven autostart entries into `~/.config/autostart`: the [settings daemon](desksettings) starts 1 second after login, deskd 2 seconds after, the
  [desktop](deskicons) and the [screensaver](deskscreen) 3 seconds after login, the [panel](deskpanel) 4 seconds after login, the [launcher](desklaunch) and the [applications menu](deskmenu) hidden 5 seconds after login. The [window list](desklist) is
  installed but not started: the panel's window list button opens it.
- the D-Bus service file `org.freedesktop.Notifications.service` into `~/.local/share/dbus-1/services`: D-Bus
  starts [desknotify](desknotify) with the first notification in the gsh desktop, MATE's notification daemon in MATE.
- the menu entries Screensaver and Displays (under Preferences), and the session's window manager and file manager
  components, into `~/.local/share/applications`.
- desksettings' plugins into `~/.local/share/gsh-desktop/desksettings`.
- the gsh logo as the icon `gsh-desktop`, into `~/.local/share/icons/hicolor/scalable/apps`. MATE's *Startup Applications* lists them and can turn either off.

## Two desktops at login

The login screen offers **gsh desktop** and **MATE**. In the gsh desktop only these programs run: [deskwm](deskwm)
as the window manager, the panel, menu, desktop, settings daemon, screensaver, notifications, and caja as the file
manager without its desktop. MATE is MATE's own desktop as it was: marco, mate-panel, caja's desktop,
mate-settings-daemon and the rest, and none of ours. Both run on MATE's session manager (mate-session) and share
MATE's settings: the theme, fonts, keyboard, mouse, screens and shortcuts are the same in both.

A third choice, **gsh desktop (desksession)**, is the gsh desktop with its own session manager,
[desksession](desksession), in place of mate-session, while that is tried.

Each choice at the login screen needs two files only root may install; install.sh prints the commands:

```
sudo install -m 644 share/xsessions/gshdesktop.desktop /usr/share/xsessions/gshdesktop.desktop
sudo install -m 644 share/icons/gsh-desktop.svg /usr/share/slick-greeter/badges/gshdesktop.svg
sudo install -m 644 share/xsessions/gshdesktop-session.desktop /usr/share/xsessions/gshdesktop-session.desktop
sudo install -m 644 share/icons/gsh-desktop.svg /usr/share/slick-greeter/badges/gshdesktop-session.svg
```

The badges give the sessions the gsh logo on Linux Mint's login screen (slick-greeter); without them a session
shows a dot. Log out, pick "gsh desktop" in the session list, log in.

How it works: the login manager names the session (`DESKTOP_SESSION=gshdesktop`, or `gshdesktop-session`), and `deskchoose` runs each program
in its own kind of session only. Every autostart entry of ours is `deskchoose --gsh ...`; install.sh puts user
copies of MATE's own entries that ours replace (mate-settings-daemon, mate-screensaver, mate-power-manager, the
volume and network icons, MATE's password box, mate-panel) in `~/.config/autostart` as `deskchoose --mate ...`; and the session's window
manager (`deskwmstart`: deskwm or marco) and file manager (caja with or without its desktop) choose by session the
same way. What install.sh changes in MATE's settings is kept in `~/.gshdesktop/*.before-gsh`.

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

stops the programs, removes them, the autostart entries, the session components, the D-Bus service file and the
icon, and puts back what it changed of MATE's session (the copies of MATE's entries go, mate-session's window
manager, file manager and panel are as before). It prints the `sudo rm` for the two login screen files. Log in
again and MATE is as it was.

The image file `~/.gshdesktop/<user>desk.image` (the saved [desktop segment](Desktop-Segment), for example your
[colour mode](Colour-Mode)) stays, with the rest of `~/.gshdesktop`: your [settings](Settings), handlers and the log. Delete the folder to
start afresh.
