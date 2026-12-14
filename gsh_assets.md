# gsh_assets, the parts of the desktop

Every part of the gsh desktop is a script you can read and change. gsh_assets lists them from an icon in the panel's
tray (the gsh logo with an orange dot) and opens each in an editor; what you change is saved as your own copy, and
the installed files stay as they are.

```
gsh_assets [segment]       the icon (one per user); started at login, 6 s after the session
gsh_assets --show          open the list (of the icon that runs)
gsh_assets -q [segment]    stop it
```

A click on the icon opens the list, another click closes it. Its menu (right click): show the list, **Start with
the desktop** (unticked: it no longer starts at login, for you only), Quit.

## The list

Three groups, each part with the file in use and its own one-line description:

| Group | The files | Your copy goes to |
|---|---|---|
| Programs | `deskd`, `deskpanel`, `deskwm`… in `/usr/bin` (the package) | `~/.local/bin`, before `/usr/bin` in the PATH |
| gsh Settings pages | `/usr/share/gsh-desktop/deskprefs` | `~/.gshdesktop/prefs` |
| desksettings plugins | `/usr/share/gsh-desktop/desksettings` | `~/.gshdesktop/plugins` |

A part you have a copy of says *your copy*. Installed with `install.sh` instead of the package, the programs are in
`~/.local/bin` themselves: saving one there replaces it.

## The editor

A double click opens the file, in Gambas colours (dark in the dark [colour mode](Colour-Mode), with its own
colours: Gambas's inverted theme leaves the highlighting unreadable).

- **Save local copy** (Ctrl+S): saves your copy (a program made executable).
- **Check**: compiles the text as it is in the editor, the way gsh or the program's host would, and lists the
  compiler's messages under it; a double click on one goes to about its line.
- **Use installed**: deletes your copy, after asking; the installed file is used again.
- **Restart it** (a program that runs): stops it and starts it again with the file now in use. deskwm takes over
  from itself (`--replace`), so the windows stay.
- **Close**: with changes not saved it asks: *Save and close*, *Close without saving* or *Cancel*.

A change takes effect when the program starts again, a page when [gsh Settings](deskprefs) shows it again, a plugin
when [desksettings](desksettings) starts again.
