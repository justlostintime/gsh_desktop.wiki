# Settings

Every part of the gsh desktop keeps its settings in its own file in `~/.gshdesktop/config`, written with Gambas's
`gb.settings`. Support scripts do the same, as `config/<script>.conf`.

| File | Settings |
|---|---|
| `desktop.conf` | the desktop's: `Desktop/Mode`, the [colour mode](Colour-Mode); `Keep/Programs`, the programs [deskd](deskd) keeps running; `Power/SuspendKey`, `Power/HibernateKey`, what [those keys](deskd#the-power-keys) do; `Log/Level`, how much [every program logs](#logs) |
| `desklaunch.conf` | the [launcher](desklaunch)'s: where it opens, pinned programs, use counts |
| `deskicons.conf` | the [desktop](deskicons)'s: icon size, each icon's place |
| `desknotify.conf` | the [notification pop-ups](desknotify)': how long they stay, which corner |
| `deskmenu.conf` | the [applications menu](deskmenu)'s: its sizes, icon size, hover delay, session buttons left out |
| `desksettings.conf` | the [settings daemon](desksettings)'s: `Plugins/Active`, and each plugin's own section, such as `xrdb/Theme` (the [X resources' colours](desksettings#xrdb)) and `automount/Mount` (the [drives](desksettings#automount), set in [gsh Settings](deskprefs)) |
| `display/` | the screen layouts the [display plugin](desksettings#display) saved, one xrandr script for each set of screens |
| `deskscreen.conf` | the [screensaver](deskscreen)'s: what it shows, the pictures, when, the lock |
| `desktoys.conf` | the [desktop toys](desktoys)': which are installed, each one's place and settings |
| `deskpanel.conf` | the [panel](deskpanel)'s: screen, position, size, background, clock format |

The files are plain text and can be edited by hand while the program does not run:

```
# gsh desktop launcher
[Launch]
Pinned=["org.x.editor.desktop"]
Counts={"geany.desktop":3}

[Window]
Position=[250,180]
```

## Logs

Every program's log is in `~/.gshdesktop`: `deskd.log`, `deskwm.log`, `desksession.log`, `desksettings.log` (its
plugins too), `deskpolkit.log`, `deskpanel.log`. One switch sets how much all of them write, `Log/Level` in
`desktop.conf`. Each program reads it again when the file changes, so no restart is needed:

```
[Log]
Level="errors"
```

| Level | Written |
|---|---|
| `off` | nothing; [deskd](deskd)'s own output, and Gambas's messages when a program dies, go nowhere |
| `errors` (the default) | only problems: errors, failures, crashes, [the keeper](deskd)'s restarts |
| `all` | everything: each window taken, each key used, each program started, each screen change. For finding a problem; it writes a lot |

## Settings and the segment

**The file keeps it, the segment shares it.** A setting only one program uses lives in its file. A value other
programs may use is also put into [the desktop segment](Desktop-Segment), where they read it and are told when it
changes:

| Value | File | Segment |
|---|---|---|
| colour mode | `desktop.conf` | `deskmode` |
| pinned programs | `desklaunch.conf` | `desklaunchpinned` |
| use counts | `desklaunch.conf` | `desklaunchcounts` |
| where the launcher opens | `desklaunch.conf` | (only the launcher uses it) |

The colour mode is changed in the segment (the panel's menu or desklist does it), and [deskd](deskd) saves each change to
`desktop.conf`; when deskd starts it puts the saved mode into the segment.

## Writing settings in a script

```
Use "gb.settings"

Private $hConf As Settings

Public Sub Main()
  Dim aPos As Integer[]

  $hConf = New Settings(User.Home &/ ".gshdesktop/config/myscript.conf", "my script")
  aPos = $hConf["Window/Position", [-1, -1]]        ' read with a default
  ...
  $hConf["Window/Position"] = [100, 200]
  $hConf.Save()
End
```

Things to know, all tested:

- **Read with a literal default**: `$hConf["Group/Key", default]` gives the default when the key is not there.
  `[-1, -1]` is an `Integer[]`, `[0, "x"]` a `Variant[]`, `["k": 0]` a Collection, `CVariant(0)` a Variant.
  `New` is not allowed inside the brackets.
- Saved `Integer[]`, `String[]` and Collections read back as the same type.
- **An empty list is saved as `[]` but reads back as Null, or as the default.** So for a list that may be empty
  (pinned programs, say), read it without a default and make an empty one of Null; a default such as `["x"]` would
  come back after the user removed every item:

  ```
  Dim aPinned As String[] = $hConf["Launch/Pinned"]
  If Not aPinned Then aPinned = New String[]
  ```
