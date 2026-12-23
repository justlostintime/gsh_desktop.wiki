# deskicons

The desktop of the gsh desktop: the background and the icons, in one window that lies under all the others and
spans every screen. It takes the place of caja's desktop.

```
deskicons [segment]      run it (it starts at login, 3 seconds after the session)
deskicons -q [segment]   stop it
```

## Caja's desktop

Two programs cannot both draw the desktop: caja's own desktop is turned off in MATE's settings
(`org.mate.background show-desktop-icons`), so caja, wherever it runs, only shows folders.

## The background

It follows MATE's background settings (`org.mate.background`), and changes as soon as they change:

- the colour (`primary-color`)
- the picture (`picture-filename`), placed as `picture-options` says: `zoom` (fills the screen, cut to fit),
  `scaled` (all of the picture), `stretched`, `centered`, `wallpaper` (tiled) or `spanned` (one picture across all
  screens); each screen gets its own copy except with `spanned`
- The [gsh Settings](deskprefs) window's Appearance page (or MATE's own) changes them: *Change the Background…* in
  the desktop's menu opens that page.

### The gsh logo

In place of MATE's picture, every screen can show the gsh logo, 3 inches wide (measured from the monitor's own
size; at most four fifths of the screen), in its middle, on the background colour, in full colour (the logo
`gsh-desktop.svg`, a fine trace of the original picture). A new user sees it: at a first
login (`~/.gshdesktop/config/deskicons.conf` does not exist yet) deskicons writes `Picture/Default="gsh"` there.
On the Appearance page it is **The gsh logo (3 inches, on the colour)** in the Picture list; for all screens,
picking *None* or a picture turns it off again. MATE's own setting is not touched.

### A picture for each screen

Any screen can show a picture of its own in place of MATE's. They are kept by the screen's connector (the panel
follows a connector the same way) in `~/.gshdesktop/config/deskicons.conf`:

| Key | |
|---|---|
| `Picture/Default` | `gsh`: the gsh logo on every screen without its own picture, in place of MATE's |
| `Picture/<connector>` | the picture's file, `gsh`: the gsh logo, or `none`: only the background colour on that screen |
| `Placed/<connector>` | how it is placed: `stretched` (the default), `zoom`, `scaled`, `centered`, `wallpaper` |

A screen without one shows MATE's picture (with `spanned`, its part of it). The colour is one for all screens. On
the Appearance page pick the screen in **For**, then its **Picture**: *As all screens*, *None: a colour*, its own
picture, or *Choose a picture…*. deskicons draws the change at once (the page sends it `SIGUSR2`).

Gradients (`color-shading-type`) are not drawn yet: the first colour fills the background.

## The icons

- An icon for each file and folder in your Desktop folder (`xdg-user-dir DESKTOP`; hidden files and backups ending
  in `~` are left out), plus **Computer**, **Home**, **Network** and **Trash** (shown full when there is something
  in it).
- Launchers (`.desktop` files) show their own name and icon; pictures show a small copy of themselves; other
  files show the icon of their type from your icon theme.
- Names longer than the space under an icon take two lines and end with `…`.
- The folder is watched: a file added, removed or renamed by any program shows up at once.
- To put a program on the desktop: right click it in the [applications menu](deskmenu), the [launcher](desklaunch)
  or a pinned button on the [panel](deskpanel), *Add to Desktop*; or drag a launcher from a file manager onto it.

### Where icons go

Icons sit on a grid. **No icon is ever under a panel**: the space docks keep (their struts, such as the
[panel](deskpanel)'s strip) is left free. When an icon ends up there, because a panel moved, got bigger or a
screen went away, it moves to the nearest free place on the same screen. New files go into the first free place,
column by column from the top left of the primary screen, then the other screens.

The places are saved, so icons stay where you put them. The first time deskicons runs, it takes over the places
caja had, where they are on a screen and free.

## Using it

| You do | It does |
|---|---|
| click an icon | selects it |
| Ctrl + click | adds it to the selection, or takes it out |
| drag on empty space | selects the icons in the rectangle (with Ctrl: adds them) |
| double click, or Enter | opens the selected icons: a launcher starts its program, a file opens in its program, a folder in the file manager |
| drag icons | moves them to where they are dropped, snapped to the grid; an icon already there stays, the dropped one takes the nearest free place |
| drag onto **Trash** | moves them to the trash |
| drag onto a folder or **Home** | moves the files into it |
| drag onto another program's window (a file manager, an editor…) | drops the files there; that program copies, moves or links them (Dolphin asks; caja copies, or moves with Shift). Computer, Home, Network and Trash only move on the desktop |
| drop files from another program (a file manager, a browser's link…) | puts them into the Desktop folder, their icons where dropped: moved, or copied (the *Drop Files Action* setting); held until the drop, Ctrl copies, Shift moves, Ctrl+Shift links. Dropped onto Trash or a folder, they go there |
| Delete | moves the selected icons to the trash |
| F2 | renames the selected icon |
| Ctrl + A | selects all |
| Escape | selects none |
| Ctrl + mouse wheel | makes the icons bigger or smaller |

### A file of that name is already there

Nothing is overwritten: when a file or folder is dropped on the desktop, a folder icon or Home and one of its name is
there, a box shows the size and date of both and asks:

- **Keep Both** (Enter): the new one gets a free name, `report (2).txt`
- **Replace**: the old one goes to the trash first, then the new one takes its place
- **Skip** (Escape): both stay where they are

With several such files, a tick box gives the rest the same answer.

### Right click on an icon

- **Open** (or *Open N Items*)
- **Edit Launcher…** on a launcher (a `.desktop` file): MATE's launcher editor opens it: name, command, icon (with
  its icon picker), comment, run in a terminal. It comes up in the desktop's [colour mode](Colour-Mode), dark by
  default, whatever your GTK theme is. When you save, the icon's name and picture change at once.
- **Rename…**: a dark box asks for the new name, with the name selected without its extension; the icon keeps
  its place
- **Empty Trash…** on the Trash icon when it has something, after a question
- **Move to Trash**

### Right click on empty space

- **New Folder**, **New Empty Document**: made where you clicked, then their name is asked
- **New Launcher…**: the same launcher editor, for a new launcher in the Desktop folder; its icon appears where you
  clicked
- **Open the Desktop Folder**: in the file manager
- **Open a Terminal Here**: your terminal (`org.mate.applications-terminal exec`), in the Desktop folder
- **Gambas Playground**: opens it, when this [optional app](Optional-Apps#gambas-playground) is installed
- **Arrange Icons by Name**: every icon again, column by column, sorted by name
- **Icon Size**: Small (32), Normal (48), Large (64), Extra Large (96). Each icon keeps its column and row, the
  grid grows or shrinks with the icons
- **Drop Files Action**: *Move Them Here* (default) or *Copy Them Here*, for files dropped from other programs
- **Change the Background…**: the [gsh Settings](deskprefs) window's Appearance page
- **Displays…**: its [Displays](deskprefs#displays) page, the screens' layout

Menus and dialogs follow the desktop's [colour mode](Colour-Mode): dark by default. The icon names are light with a
shadow, so they read on any background.

## Settings

`~/.gshdesktop/config/deskicons.conf`:

| Key | |
|---|---|
| `Icons/Size` | the icon size: 32, 48 (default), 64 or 96 |
| `Icons/Names`, `Icons/Places` | each icon's place on the desktop, `x,y` |
| `Icons/Imported` | caja's places were taken over (only once) |
| `Drop/Action` | files dropped from other programs: `move` (default) or `copy` |

## Not yet

Mounted drives on the desktop (caja shows them), and gradients.
