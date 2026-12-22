# Installation

> ⚠️ **The first login takes longer: please be patient.** Gambas compiles the desktop's shared library and every
> part once, about half a minute (40 s in a 2-processor VM; longer on a slow computer). The gsh logo shows within a
> moment of the login, then the [start-up screen](deskstart): a note that this is the first start, and an icon for
> each part that lights up as the part comes to life. Nothing has crashed: leave it alone until the panel appears. Later
> logins take a few seconds; after an upgrade the changed parts compile again.

## What it needs

- [gsh](https://github.com/justlostintime/gsh) 1.8.5, package revision 16 or later. Its packages bring the shmmem
  library the desktop uses (`westwood-shmmem` 2.4.2 or later, with its notify fix).
- Gambas 3.22 or later with `gb.gtk3`, `gb.desktop`, `gb.desktop.x11` and `gb.dbus` (the panel's tray), libxcb and `xrandr`
  (`x11-xserver-utils`; both are part of every X11 desktop).
- An X11 session. Wayland does not let a program watch other programs' windows, and deskd refuses to start there.
- Tested in MATE on Ubuntu.

## Install as a Debian package (for every user)

The package installs the desktop for every user of the computer and brings everything it needs through apt. It needs
two package sources: gsh's [PPA](https://github.com/justlostintime/ppa), and the Gambas packages of the openSUSE
build service (Ubuntu's own Gambas, 3.19, is too old). On Ubuntu 24.04 or Linux Mint 22:

```
sudo apt install curl gpg
curl -s --compressed "https://raw.githubusercontent.com/justlostintime/ppa/main/ubuntu/KEY.gpg" | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/westwood-archive-key.gpg > /dev/null
echo "deb https://raw.githubusercontent.com/justlostintime/ppa/main/ubuntu ./" | sudo tee /etc/apt/sources.list.d/gsh.list
curl -fsSL "https://download.opensuse.org/repositories/home:/gambas:/master/xUbuntu_24.04/Release.key" | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/home_gambas_master.gpg > /dev/null
echo "deb http://download.opensuse.org/repositories/home:/gambas:/master/xUbuntu_24.04/ /" | sudo tee /etc/apt/sources.list.d/home:gambas:master.list
sudo apt update
```

Then install it from gsh's PPA (apt keeps it up to date from then on):

```
sudo apt install gsh-desktop
```

The same package is attached to each [release](https://github.com/justlostintime/gsh_desktop/releases)
(`sudo apt install ./gsh-desktop_<version>_all.deb` after downloading it). Or build it from the source:

```
git clone https://github.com/justlostintime/gsh_desktop.git
cd gsh_desktop
./build-deb.sh
sudo apt install ./gsh-desktop_$(cat VERSION)_all.deb
```

apt installs gsh, Gambas and its components, picom, xsecurelock, glxinfo (mesa-utils), the tools the desktop runs and
MATE's settings schemas (the desktop keeps its settings in MATE's keys; MATE itself is not needed). The package puts:

- the programs into `/usr/bin`
- the startup entries into `/etc/xdg/autostart`, each `OnlyShowIn=GSH` (the gsh desktop only)
- gsh Settings' pages and desksettings' plugins into `/usr/share/gsh-desktop`
- the menu entries, the "gsh desktop" choice at the login screen with its gsh logo, the icon and the portal settings

Log out and choose "gsh desktop". `sudo apt remove gsh-desktop` removes it. Tested on a fresh Linux Mint 22.3 MATE
in a virtual machine.

> ⚠️ **The first login takes longer: please be patient.** Gambas compiles the desktop's shared library and every
> part once, about half a minute (40 s in a 2-processor VM; longer on a slow computer). The gsh logo shows within a
> moment of the login, then the [start-up screen](deskstart): a note that this is the first start, and an icon for
> each part that lights up as the part comes to life. Nothing has crashed: leave it alone until the panel appears. Later
> logins take a few seconds; after an upgrade the changed parts compile again.

Why: Gambas compiles each program and the libraries it uses (into `~/.cache/gambas3`) the first time they run.
The parts share one big library (shmmem); [deskstart](deskstart) compiles it once before the parts start (26 s on
a virtual machine with 2 processors), so they do not all compile it at the same time (that took over 2 minutes).

Use the package or install.sh, not both: a copy in `~/.local/bin` comes first in your PATH. Before installing the
package on a computer that has install.sh's copy, run `./install.sh --uninstall` (your settings in `~/.gshdesktop`
stay).

## Install for yourself only

```
git clone https://github.com/justlostintime/gsh_desktop.git
cd gsh_desktop
./install.sh
```

`install.sh` installs for your user; only the login screen's choice needs root, and install.sh prints the two
commands for it (below). The screensaver locks with the login screen (LightDM) or else xsecurelock, and the
compositor is picom: install them once yourself: `sudo apt install xsecurelock picom mesa-utils`.


- the programs `deskwm`, `desksession`, `deskpolkit`, `deskd`, `deskicons`, `deskpanel`, `deskmenu`, `desklaunch`, `desklist`, `desknotify`, `deskscreen`, `desksettings`, `deskprefs`, `desktoys`, `deskwin` and `gsh_assets` into `~/.local/bin` (it warns when that is not in your `PATH`)
- eleven autostart entries into `~/.config/autostart`: the [settings daemon](desksettings), the [notification pop-ups](desknotify) and the [password box](deskpolkit) start 1 second after login, deskd 2 seconds after, the
  [desktop](deskicons) and the [screensaver](deskscreen) 3 seconds after login, the [panel](deskpanel) 4 seconds after login, the [launcher](desklaunch) and the [applications menu](deskmenu) hidden 5 seconds after login, the [desktop toys](desktoys) 5 seconds after login (with none installed they end at once), the icon of [gsh_assets](gsh_assets) 6 seconds after login. The [window list](desklist) is
  installed but not started: the panel's window list button opens it. And five entries of the gsh desktop's own for
  programs the system starts for other desktops only: the keyring (three), the on-screen keyboard and the screen
  reader. And the compositor, picom (`picom --backend glx --vsync`: windows and videos drawn without tearing; no
  shadows or fading without a `~/.config/picom.conf`, as MATE's compton). When OpenGL is drawn in software
  (`glxinfo -B` names llvmpipe, softpipe or swrast: a virtual machine, no graphics driver) it runs
  `picom --backend xrender` instead: picom on software OpenGL made the whole desktop slow and left windows unpainted. Each says `OnlyShowIn=GSH`: it starts in
  the gsh desktop only.
- the menu entries Screensaver, Displays (pages of gsh Settings) and gsh Settings (under Preferences), and the session's window manager component, into
  `~/.local/share/applications`.
- the portal settings `gsh-portals.conf` (which programs answer file dialogs, settings and secrets for the desktop
  name `GSH`: the same as MATE's) into `~/.config/xdg-desktop-portal`.
- desksettings' plugins into `~/.local/share/gsh-desktop/desksettings`, the gsh Settings window's pages into
  `~/.local/share/gsh-desktop/deskprefs`. An old `deskdisplay` in `~/.local/bin` is removed (now a page).
- the gsh logo as the icon `gsh-desktop`, into `~/.local/share/icons/hicolor/scalable/apps`.

## Two desktops at login

The login screen offers **gsh desktop** and **MATE**. In the gsh desktop only these programs run: [deskwm](deskwm)
as the window manager, the panel, menu, desktop, settings daemon, screensaver, notifications and password box, all
started by its own session manager, [desksession](desksession). MATE is MATE's
own desktop as it was, on mate-session: marco, mate-panel, caja's desktop, mate-settings-daemon and the rest, and
none of ours. The two share MATE's settings: the theme, fonts, keyboard, mouse, screens and shortcuts are the same
in both.

The choice at the login screen needs two files only root may install; install.sh prints the commands:

```
sudo install -m 644 share/xsessions/gshdesktop.desktop /usr/share/xsessions/gshdesktop.desktop
sudo install -m 644 share/icons/gsh-desktop.svg /usr/share/slick-greeter/badges/gshdesktop.svg
```

The badge gives the session the gsh logo on Linux Mint's login screen (slick-greeter); without them a session
shows a dot. Log out, pick "gsh desktop" in the session list, log in.

How it works: each desktop has a name (`XDG_CURRENT_DESKTOP`), `GSH` for the gsh desktop (the login file's
`DesktopNames`), `MATE` for MATE, and every startup entry says which desktops it is for (`OnlyShowIn`), as KDE and
MATE do on a system with both. desksession and mate-session read the same startup folders, and each starts only the
entries for its own desktop: ours say `GSH`, MATE's own programs say `MATE`. install.sh changes nothing of MATE's.
desksession starts the window manager (deskwm) itself. Programs marked for MATE only (caja, MATE's settings windows) are still in the
gsh desktop's [menu](deskmenu) and [launcher](desklaunch): it uses them.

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

stops the programs, removes them, the autostart entries, the session component, the portal settings and the
icon (and the D-Bus service file and deskchoose of earlier versions). It prints the `sudo rm` for the two login screen files. MATE was never changed.

The image file `~/.gshdesktop/<user>desk.image` (the saved [desktop segment](Desktop-Segment), for example your
[colour mode](Colour-Mode)) stays, with the rest of `~/.gshdesktop`: your [settings](Settings), handlers and the log. Delete the folder to
start afresh.
