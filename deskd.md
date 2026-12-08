# deskd, the desktop daemon

deskd watches the X11 desktop: the windows, which one is active, the workspaces and whether the theme is dark or
light. It publishes what it sees as variables in [the desktop segment](Desktop-Segment) and runs your
[handler scripts](Event-Handlers) when something changes. It starts at login (see [Installation](Installation)).

```
deskd [-v] [segment]    run it; -v prints each event
deskd -q [segment]      stop the deskd running for that segment
deskd -p [segment]      print the variables it publishes
```

Only one deskd runs for a segment. The segment is `<user>desk` unless you name another, for example a test
segment: `deskd -v zqtest`.

## Variables

Kept up to date while deskd runs, freed when it ends.

| Variable | Value |
|---|---|
| `deskwindows` | Collection: window id → Collection of `title`, `desktop`, `x`, `y`, `w`, `h`, `minimized`, `maximized`, `fullscreen`. Windows marked "skip taskbar" (the desktop, panels) are left out. `desktop` is -1 for a window on every workspace. |
| `deskactive` | the id of the active window, `""` when none of yours is |
| `deskactivetitle` | its title |
| `deskworkspace` | the current workspace, counted from 0 |
| `deskworkspaces` | how many workspaces there are |
| `desktheme` | `dark` or `light`: the colour scheme the desktop portal reports when it is set, else dark when MATE's GTK theme has "dark" in its name |
| `deskthemename` | MATE's GTK theme |
| `deskevent` | the last event, for example `window_opened 0x03e00007` |
| `deskpid` | deskd's process id |

Window ids are written as wmctrl writes them: `0x` and 8 hex digits.

deskd writes a variable only when its value changes, and checks titles at most twice a second: a terminal's
busy indicator changes its title many times a second.

```
$ deskd -p
deskwindows
  0x0080214b  brian@host: ~  desktop 0  353,456 1213x590
  0x00800006  Donut script graphical Gambas port  desktop 0  1920,35 1920x1045  maximized
deskactive  0x0080214b
...
```

## Events

`window_opened`, `window_closed`, `window_activated`, `window_title`, `window_state` (minimized, maximized or
fullscreen changed), `workspace_changed`, `workspaces_changed`, `theme_changed`. See
[Event handlers](Event-Handlers) to run your own scripts on them. `deskd -v` prints them as they happen.

## When it stops

At logout, or with `deskd -q`, deskd frees its own variables and saves the segment's image, so what other desktop
programs keep there (such as the [colour mode](Colour-Mode)) lasts until the next login.
