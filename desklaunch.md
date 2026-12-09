# desklaunch, the launcher

Type part of a program's name, press Enter, and it starts. A line that is no program runs as a command.

```
desklaunch [segment]            show the launcher (start it when it does not run yet)
desklaunch --hidden [segment]   start it without showing it, as at login
desklaunch -q                   stop the running launcher
desklaunch --pin <id>           pin a program (its desktop id, e.g. firefox.desktop)
desklaunch --unpin <id>         unpin it
```

The launcher starts hidden at login and waits in the background, so it appears at once when you call it. A second
`desklaunch` shows the running one and ends: give your keyboard shortcut the command `desklaunch` (see
[Installation](Installation#a-keyboard-shortcut)).

## Using it

- **Type** to search: the name, generic name, keywords, command and description of every program count, the name
  most. "text ed" finds Text Editor first, then the other editors.
- **Up** and **Down** choose, **Page Up** and **Page Down** jump, **Enter** or a click starts.
- **Escape**, or a click anywhere else, closes it.
- **Right click** a program: *Start*, *Pin to the top* or *Unpin*, whichever applies, and *Add to Desktop* (a copy
  of its launcher in your Desktop folder).
- The last line, **Run**, runs what you typed as a command (`sh -c`, without a terminal); when no program
  matches, it is the only line.
- With nothing typed, the list shows the pinned programs, then the 8 you use most, then all of them.
- **Drag the bar** at the top (⠿ gsh launcher) to move it. It opens there again next time; when that place is on
  no screen any more, it opens in the middle of the screen of the active window.

## Which programs

The ones MATE's menu shows: the `.desktop` files in `~/.local/share/applications` and in the `applications` folder
of each `$XDG_DATA_DIRS` folder (Flatpak's included). A file in your own folder hides the system one of the same
name. Hidden entries, entries for other desktops and screensavers are left out. When a folder changes (a program
installed or removed), the list is read again the next time the launcher opens.

The icons come from your icon theme (MATE's `icon-theme` setting), the themes it inherits and hicolor.

Programs are started with `gio launch`, which handles the details of `.desktop` files, and get the environment the
launcher was started with: they keep their own theme, not the launcher's [colours](Colour-Mode).

## Settings and what it shares

Its [settings](Settings), in `~/.gshdesktop/config/desklaunch.conf`:

| Key | |
|---|---|
| `Window/Position` | where you moved it, `[x, y]` |
| `Launch/Pinned` | the pinned programs, by desktop id |
| `Launch/Counts` | how often each program was started |

The pinned programs and the counts are also published in [the desktop segment](Desktop-Segment) for other
programs: `desklaunchpinned` (desktop ids) and `desklaunchcounts` (desktop id → times started).

Other programs pin through it, so the pins stay the launcher's own: `desklaunch --pin <id>` and `--unpin <id>`
write the request to `$XDG_RUNTIME_DIR/desklaunch-<segment>.request` and send `SIGUSR2` to the running launcher;
when none runs, they change `desklaunch.conf` themselves. The [applications menu](deskmenu)'s *Pin to Panel* uses it.
