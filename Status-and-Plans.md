# Status and plans

**In development.** The first iteration: helpers that run inside MATE on X11.

## Working

- [deskd](deskd): windows, active window, workspaces, theme; variables, events and handlers; starts at login.
- [deskwin](deskwin): every action tested on a test window. `showdesktop` not yet tried on a live desktop.
- [desklist](desklist): the window list with its right-click menu, starts at login, one per segment.
- [Colour mode](Colour-Mode): dark, light or system, kept across logins.
- [desklaunch](desklaunch): search, start, pin, move; waits in the background for its shortcut.
- [Settings](Settings) in `~/.gshdesktop/config`, shared values in the segment.

## Plans

- A panel: pinned programs, open windows, workspaces, a clock.
- Then, step by step, less of MATE.

Dark colours stay the default for every part.
