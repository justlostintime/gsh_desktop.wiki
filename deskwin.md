# deskwin, window actions

deskwin acts on windows from the command line or a script. It talks to X11 directly; [deskd](deskd) does not have to
run.

```
deskwin list                              the windows: id, workspace, state, position and size, title; * = active
deskwin activate <window>                 bring it to the front and give it the focus
deskwin close <window>                    ask it to close, as its close button does
deskwin minimize <window> [on|off|toggle]
deskwin maximize <window> [on|off|toggle]
deskwin fullscreen <window> [on|off|toggle]
deskwin sticky <window> [on|off|toggle]   on every workspace
deskwin shade <window> [on|off|toggle]    rolled up to its title bar
deskwin move <window> <x> <y> [<w> <h>]
deskwin resize <window> <w> <h>
deskwin send <window> <workspace>         put it on another workspace, from 0
deskwin workspace [<n>]                   print the current workspace, or switch to n, from 0
deskwin workspaces [<n>]                  print how many workspaces there are, or set it
deskwin showdesktop [on|off|toggle]       hide every window to show the desktop, or bring them back
```

`<window>` is one of:

- `active`: the window with the focus
- an id, as deskd and wmctrl write it (`0x03e00007`) or as a number
- a piece of the title, upper and lower case alike. A piece that matches more than one window is an error that
  lists them: give more of the title, or the id.

`on` is the default for minimize, maximize and the others. Exit code 0 when done, 1 for an error (no such window,
several match), 2 for a wrong command line.

```
deskwin list
deskwin maximize firefox
deskwin send "Text Editor" 1
deskwin minimize active toggle
```
