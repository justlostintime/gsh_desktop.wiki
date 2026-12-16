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

Three groups. Each part shows its **version** (the date and commit of its version stamp, in grey), the file in use
and **what it is**: the summary line at the top of the file (see [Help comments](#help-comments)).

| Group | The files | Your copy goes to |
|---|---|---|
| Programs | `deskd`, `deskpanel`, `deskwm`… in `/usr/bin` (the package) | `~/.local/bin`, before `/usr/bin` in the PATH |
| gsh Settings pages | `/usr/share/gsh-desktop/deskprefs` | `~/.gshdesktop/prefs` |
| desksettings plugins | `/usr/share/gsh-desktop/desksettings` | `~/.gshdesktop/plugins` |

A part you have a copy of says *your copy*. Installed with `install.sh` instead of the package, the programs are in
`~/.local/bin` themselves: saving one there replaces it.

## The right-click menu

A right click on a part offers what applies to it, and nothing else:

- **Edit**: opens the file in the editor, as a double click does.
- **Check**: opens the editor and checks the file there (the messages are listed in the editor).
- **Restart** (a program that runs): stops it and starts it again with the file now in use.
- **Revert to distribution version** (when you have your own copy): see below.
- **Help** (when the file has help comments): its summary and full description, usage included, in a window.

## The editor

A double click opens the file, in Gambas colours (dark in the dark [colour mode](Colour-Mode), with its own
colours: Gambas's inverted theme leaves the highlighting unreadable).

- **Save local copy** (Ctrl+S): saves your copy (a program made executable).
- **Check**: compiles the text as it is in the editor, the way gsh or the program's host would, and lists the
  compiler's messages under it; a double click on one goes to about its line.
- **Revert to distribution version**: deletes your copy, after asking; the installed file (the package's) is used
  again. The question offers **Save a copy first**: a Save dialog, by default in `~/.gshdesktop/saved`, named after
  the file with the date and time. Your copy is deleted only once it is saved; text not yet saved in the editor is
  what gets saved.
- **Restart it** (a program that runs): stops it and starts it again with the file now in use. deskwm takes over
  from itself (`--replace`), so the windows stay.
- **Close**: with changes not saved it asks: *Save and close*, *Close without saving* or *Cancel*.

A change takes effect when the program starts again, a page when [gsh Settings](deskprefs) shows it again, a plugin
when [desksettings](desksettings) starts again.

## Help comments

Every program, gsh Settings page and desksettings plugin starts with Gambas help comments, the same marks the Gambas
IDE uses for its help:

```
'' deskpanel: the panel of the gsh desktop.
''' A bar along the top of a screen with the launcher button, the pinned programs, ...
'''
''' Usage:  deskpanel [segment]     run the panel
'''         deskpanel -q [segment]  stop it
'
' Copyright (C) 2026 Brian G
```

The `''` line is the summary (one sentence after the name): the list's *what it is*. The `'''` lines are the full
description, usage and settings, laid out as written (at most 116 characters a line): what **Help** shows. The
licence stays in ordinary `'` comments. A page or plugin of your own can start the same way to get both.
