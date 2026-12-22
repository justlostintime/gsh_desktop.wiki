# deskd, the desktop daemon

deskd watches the X11 desktop: the windows, which one is active, the workspaces and whether the theme is dark or
light. It publishes what it sees as variables in [the desktop segment](Desktop-Segment) and runs your
[handler scripts](Event-Handlers) when something changes. It starts at login (see [Installation](Installation)).

```
deskd [-v] [segment]    run it; -v prints each event
deskd -q [segment]      stop the deskd running for that segment
deskd -p [segment]      print the variables it publishes
deskd -l [segment]      print the path of its log file
```

Only one deskd runs for a segment. The segment is `<user>desk` unless you name another, for example a test
segment: `deskd -v zqtest`.

## Files and log

deskd keeps the desktop's files in `~/.gshdesktop`:

| File | |
|---|---|
| `<user>desk.image` | the saved [desktop segment](Desktop-Segment) |
| `handlers/` | your [event handlers](Event-Handlers) |
| `deskd.log` | the log |
| `config/desktop.conf` | the [colour mode](Colour-Mode): deskd puts it into the segment at start and saves each change |
| `config/` | the [settings](Settings): deskd keeps the colour mode in `config/desktop.conf` |

The log keeps when deskd started and stopped, every failure and every handler error; with `-v` the events too.
How much it writes follows `Log/Level` in `config/desktop.conf`, the switch for [every log](Settings#logs): at
`errors` (the default) only the failures, at `off` nothing (and its output goes nowhere).
Started at login, without a terminal, all of deskd's output goes there, Gambas's own error messages included, so a
problem leaves a trace. When deskd starts, a log over 1 MB is moved to `deskd.log.1`. Another segment has its own
log, `deskd-<segment>.log`. `deskd -l` prints the path:

```
$ tail ~/.gshdesktop/deskd.log
2026-12-08 08:07:32 deskd: started, segment <user>desk, 2 windows, handlers in /home/<user>/.gshdesktop/handlers
```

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

## Keeping the desktop running

deskd also keeps the desktop's programs running: [deskicons](deskicons), [deskpanel](deskpanel),
[deskmenu](deskmenu), [desklaunch](desklaunch), [deskscreen](deskscreen) and [desksettings](desksettings). Every two seconds it looks at their pid files in
`$XDG_RUNTIME_DIR` (`deskpanel-<segment>.pid` and so on):

- **No pid file:** the program was stopped on purpose (`-q` or a signal removes the file), or never started. It is
  left alone.
- **A pid file whose process is gone:** the program crashed or was killed. deskd starts it again (`deskmenu` and
  `desklaunch` with `--hidden`), in your home folder, with deskd's environment, which is the session's. It only
  does so for a program it saw running itself, so a file left over from an old session starts nothing.
- **Three restarts within a minute:** at the next death deskd gives up on that program and shows a notification
  ("deskpanel keeps crashing"). Start the program by hand and it is watched again, with a fresh count.

Every restart is written to the log (`deskd -l`), for example

```
2026-12-09 14:57:17 deskd: deskmenu (pid 1458816) ended without being stopped: started again (1 in the last minute)
```

A restarted program's output goes to the same log, so the next time it dies its last messages are there too.

The list is `Keep/Programs` in `~/.gshdesktop/config/desktop.conf`, names with commas, by default
`desksettings,deskpolkit,desknotify,deskicons,deskpanel,deskmenu,desklaunch,deskscreen,desktoys`. An empty list keeps nothing.

The [panel](deskpanel) keeps deskd the same way, so neither stays down for long.

A program stuck on an error box is still running, so it is not restarted: stop it with `kill -9` (its pid file
then stays and deskd starts it again).

### X errors

Every desktop program ignores X errors. Reading a property of a window that has just closed raises one, and GTK
ends a program on an X error it did not expect, quietly: no core dump, no message box. That is how the desktop
once went away while the panel restarted. Each program installs a do-nothing error handler first thing (libc's
`getpid`, as Gambas cannot make a C callback); GTK still puts its own handler in place around the errors it checks
itself. The helper processes the programs start (`gsettings monitor`, `pactl subscribe`) run under
`setpriv --pdeathsig TERM`, so they end with their program even when it crashes.

## The power keys

deskd handles the computer's power button and the suspend and hibernate keys, in place of MATE's power manager
(`mate-power-manager`, which runs only in the MATE session).

| Key | Does |
|---|---|
| **The power button** | opens the Power box of the [applications menu](deskmenu): Shut Down, Restart, Suspend, Log Out, Cancel. Nothing happens until you choose; Cancel has the focus |
| **The suspend key** (XF86Sleep, XF86Suspend) | `Power/SuspendKey` |
| **The hibernate key** (XF86Hibernate) | `Power/HibernateKey` |

Both settings are in `~/.gshdesktop/config/desktop.conf`: `suspend`, `hibernate`, `ask` (the Power box) or
`nothing`. Until they are set, they do what MATE's power manager was set to do. A held key counts once.

How: deskd holds a lock of logind's on these keys (`systemd-inhibit --what=handle-power-key:handle-suspend-key:handle-hibernate-key`,
listed by `systemd-inhibit --list` as "gsh desktop"), so logind does not shut down or suspend by itself, and takes the
keys on X. A laptop's lid is left to logind. Before any sleep the [screensaver](deskscreen) locks the screen.

If the power button does nothing, look in the journal: logind writes "Power key pressed short." for every press it
gets (`journalctl -b | grep "Power key"`). No line means the press never reached Linux.

## When it stops

At logout, or with `deskd -q`, deskd frees its own variables and saves the segment's image, so what other desktop
programs keep there (such as the [colour mode](Colour-Mode)) lasts until the next login.
