# Status and plans

**In development.** The first iteration: helpers that run inside MATE on X11.

## Working

- [deskd](deskd): windows, active window, workspaces, theme; variables, events and handlers; starts at login.
- [deskwin](deskwin): every action tested on a test window; showing the desktop works on the live desktop (the
  panel's button uses the same call).
- [desklist](desklist): the window list with its right-click menu, starts at login, one per segment.
- [Colour mode](Colour-Mode): dark, light or system, kept across logins.
- [desklaunch](desklaunch): search, start, pin, move; waits in the background for its shortcut.
- [Settings](Settings) in `~/.gshdesktop/config`, shared values in the segment.
- [deskpanel](deskpanel): launcher button, show desktop, pinned programs, window buttons, workspaces, system tray
  (D-Bus status icons and the X11 tray), clock; a dock at the top of the first screen. It covers everything MATE's
  bottom panel does.

## Plans

- More in the [panel](deskpanel): a panel on every screen.
- Then, step by step, less of MATE: next, the session without MATE's panel.

Dark colours stay the default for every part.
