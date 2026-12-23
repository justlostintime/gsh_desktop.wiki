# Optional apps

Programs for the gsh desktop that are packages of their own, all named `gsh-app-` and a name. They are in the same
package source (PPA) as the desktop, so apt finds, updates and removes them like any other program, and the desktop
stays small.

| App | Package | |
|---|---|---|
| [Gambas Playground](#gambas-playground) | `gsh-app-playground` | browse, change and run 108 small Gambas programs |

## Desktop Software

**Desktop Software**, in the [applications menu](deskmenu) just above Settings, lists these apps and nothing else:

- **Install**, **Update** (when there is a newer version), **Open** and **Remove** for each app. An app comes with
  everything it needs.
- **Check for New** asks the package sources for new apps and versions. Without it the list is the one the system
  already has.
- Looking and opening need no password. For the rest the [password box](deskpolkit) asks.
- **Remove** asks first. The app's icons on your desktop (every `.desktop` file there that starts one of its commands)
  go to the trash; its settings and your files stay.

When apps have a newer version, the menu says how many: "Desktop Software (1 update)". They are ordinary packages, so
the system's own updates (Update Manager, `apt upgrade`) have them too. The command is `desksoftware`.

## Install and remove in a terminal

```
apt search gsh-app-                       # which ones there are
sudo apt install gsh-app-playground
sudo apt remove gsh-app-playground
```

The desktop *recommends* the playground: `apt install gsh-desktop` and `apt upgrade` install it too. Once removed, it
stays away, and the desktop does not need it. Your own files (settings, your copies of the examples) are kept when an
app is removed. Removed in a terminal, it leaves its icon on your desktop: delete it by hand.

## Gambas Playground

The Gambas Playground was a website to try small Gambas programs. The site is gone; this program brings its examples
back, most of them by Charlie Ogier. Open it from the applications menu (Development), with a right click on the
desktop, or by its icon there. [deskicons](deskicons) puts that icon on the desktop once, at the next login;
deleted, it stays away. The command is `gsh_playground`.

The list is at the left, the code in the middle, the result at the right.

- **The list** is from A to Z, or with **Suggested Learning Order** ticked by topic, from first steps to harder
  problems. The search box finds an example by its name. `3×` is how often you ran one; those with no number are the ones you
  have not run yet. A dot marks the ones you changed.
- **Run** (F5) clears the result and runs the code. An error names its line. When the code asks for something, click in
  the result and type. Wide results scroll sideways.
- **Stop** (Esc) ends a run. After 2 minutes it is ended in any case.
- **Reset** removes your copy with its changes and shows the original again.
- **Help** (F1) explains all this and lists the keys.

Your copies are plain files in `~/.gsh_desktop_playground`. The examples are fetched from
[their repository](https://github.com/justlostintime/gambas-playground-examples) when you open them; those opened once
also work without a connection. The code runs as you and can do all that you can do.

## Making an optional app

An app lives in a repository of its own and follows these names (`playground` as the example):

| | Rule | Example |
|---|---|---|
| Package | `gsh-app-<name>` | `gsh-app-playground` |
| Command | `gsh_<name>` | `gsh_playground` |
| Menu entry | `gsh-<name>.desktop` | `gsh-playground.desktop` |
| Settings | `~/.gshdesktop/config/gsh_<name>.conf` | `gsh_playground.conf` |

Debian allows no `_` in a package's name, so the package has `-`. The package lists everything the app needs itself
(gsh, the Gambas components), so that it also installs without the desktop. The playground's
[`app` folder](https://github.com/justlostintime/gambas-playground-examples/tree/master/app) is a small example:
the script, its menu entry and icon, `DEPENDS`, `VERSION` and `build-deb.sh`.
