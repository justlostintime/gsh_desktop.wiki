# deskprefs, the gsh Settings window

The gsh desktop's settings, in one window: a list of pages on the left, the page picked on the right, the gsh logo
faint over the whole window. Each change takes effect at once; there is no Apply (only the Displays page asks to
keep a new layout). It replaces MATE's settings windows for the gsh desktop, and the settings windows our own
programs had (the menu's, the screensaver's, deskdisplay).

```
deskprefs [segment]               the window (a second start brings the open one forward)
deskprefs --page NAME [segment]   the window at that page (an open window turns to it)
deskprefs --check NAME...         compile pages and print their errors, without a window
```

Opened by **Settings** at the bottom of the [applications menu](deskmenu), by **gsh Settings** under Preferences,
and by the other programs at their page: the [panel](deskpanel)'s Displays and Sound Settings, the
[desktop](deskicons)'s Change the Background and Displays, the menu's right click (Menu), the screensaver's
`--settings`. It is dark by default and follows the [colour mode](Colour-Mode). Colours (the background, the panel's
own colour) are chosen in a pop-up under their box, with a light frame so it stands out on the dark page.

## The pages

Each page is a script of its own, `<name>-page`, compiled with gb.scripter the first time it is shown (a second or
two). A page that fails to compile or to build says why on the page itself, and in `~/.gshdesktop/deskprefs.log`;
the other pages work. Pages are looked for in `~/.gshdesktop/prefs`, then `~/.local/share/gsh-desktop/deskprefs`
(installed), then the source's `share/deskprefs`. Opening a page never changes a setting.

Settings that MATE's tools also change stay in MATE's settings store (gsettings), shared by the two desktops; the
gsh desktop's own are in `~/.gshdesktop/config` (see [Settings](Settings)). The program concerned follows each
change at once: deskpanel, deskicons and deskscreen read their file again on `SIGUSR2` (the page sends it; the
panel restarts only when its place, size or background changed), deskd, desknotify and desksettings when the
file's date changed, deskmenu each time it opens.

| Page | |
|---|---|
| **Drives** | mount drives when they are plugged in (and open them in the default file manager); mount those already plugged in at login (and open them). Every partition that can be mounted is, each announced by a notification with Open and Eject. The [automount plugin](desksettings#automount)'s settings |
| **Appearance** | the colour mode (dark, light, system), the programs' theme, window frames, icons, the pointer and its size; the fonts (programs, documents, fixed width, window titles) and their smoothing, subpixel order, hinting, DPI; the desktop background: **For** all screens or one screen (a picture of [its own](deskicons#a-picture-for-each-screen)), **Picture** (None: a colour, the picture, Choose a picture…), how it is placed (a first picture is stretched), the background colour when there is no picture |
| **Windows** | the number of workspaces, the title bar's double click, the key held to move windows with the mouse, resizing with the right button |
| **Mouse and Touchpad** | left-handed, speed, acceleration, middle click, double click time, drag threshold; the touchpad's section only when there is one (tap to click, scrolling, disable while typing) |
| **Keyboard** | key repeat (delay, rate, a box to try it), key click, the bell, Num Lock as it was; the layouts (add, remove, order), the key that switches them, the keyboard model |
| **Shortcuts** | below |
| **Sound** | the output and input device, their volume and mute, a test sound; event sounds, input feedback sounds, the sound theme |
| **Default Programs** | web, mail, folders, text, pictures, music, videos, PDF (`gio mime`), the terminal |
| **Startup Programs** | below |
| **Panel** | its screen (a connector), side (only sides at the desktop's outer edge), size, background (colour mode, system theme, a colour), the clock's format (presets, with seconds if wanted, or your own) |
| **Menu** | the menu's height (at least) and width, the programs window's width, icon size, how long the pointer rests on a category before it opens, Back to the defaults; the session buttons shown |
| **Desktop Icons** | the icon size, what dropping files does (move or copy; Ctrl+Shift links) |
| **Desktop Toys** | the [toys](desktoys) there are: Install, Remove, and each one's settings in a window of its own |
| **Notifications** | the corner, how long a message stays, a test message |
| **Screensaver** | what it shows (nothing, black, a dim clock, a slideshow of a folder), after how long, the displays off, not over full screen windows; lock when it starts (after a delay), lock before the computer sleeps; Preview, Lock Now. The [screensaver](deskscreen)'s settings |
| **Power** | what the suspend and hibernate keys do (suspend, hibernate, ask, nothing); the power button always asks. The lid is logind's |
| **Displays** | below |
| **System** | the desktop's log (off, problems only, everything), the low disk space warning (how little free space, how often), the thumbnail cache (age, size) |

## Shortcuts

Four lists: **your own** shortcuts (a name, a command, the keys), the window manager's for **windows** and for the
**desktop and workspaces** (only the actions [deskwm](deskwm) does; Run command N only when that command is set),
and **sound, media and programs** (the [media keys plugin](desksettings)).

Click a shortcut, then press the new keys. While it waits it holds the whole keyboard, so keys the desktop uses
(Alt+Tab...) reach it too. **Escape** keeps the old keys, **Backspace** turns the shortcut off. Keys another
shortcut had are taken from it, and the page says which. **Add a shortcut…**, **Change…** (its name and command)
and **Remove** (a second click, "Sure?", removes it) are for your own. Each list writes MATE's own settings
(`org.mate.Marco.*-keybindings`, `org.mate.SettingsDaemon.plugins.media-keys`, `/org/mate/desktop/keybindings/`),
which deskwm and desksettings follow at once.

## Startup Programs

A tick box for each startup entry the gsh desktop would start at login, besides the desktop itself: the quick
start/stop. Unticked, its file name goes in [desksession](desksession)'s `Session/Skip` (default
`nm-applet.desktop,picom.desktop`: the panel's network button does nm-applet's work, and the desktop starts picom
with its own options). After the name, in grey, its settings that are not the usual ones ("after 5 s", "panel
phase", "restarted"). A change counts from the next login.

A click on a name opens its menu (only what applies):

| Item | |
|---|---|
| **Allow** / **Disable** | the same as the tick box |
| **Edit…** | the edit window below |
| **Undo My Changes** | for a system entry you edited: your copy in `~/.config/autostart` is deleted, the entry's own settings count again |
| **Remove…** | asks first. Your own entry (none of that name elsewhere) is deleted; a system entry gets your copy with `Hidden=true`: no desktop starts it (delete that copy to get it back) |

The edit window has every setting desksession reads; each field explains itself, with an example, when the pointer
rests on it:

| Field | Key | |
|---|---|---|
| **Name**, **Command**, **Comment** | `Name`, `Exec`, `Comment` | the command must not be empty; a changed name or comment drops its translations |
| **Start delay** | `X-MATE-Autostart-Delay`, `X-GNOME-Autostart-Delay` | seconds after its phase begins |
| **Phase** | `X-MATE-Autostart-Phase`, `X-GNOME-Autostart-Phase` | Initialization, Window Manager, Panel, Desktop, Application (most programs) |
| **Start it again if it ends** | `X-MATE-AutoRestart`, `X-GNOME-AutoRestart` | for programs that must always run |
| **Wait for it to tell the session it has started** | `X-MATE-Autostart-Notify`, `X-GNOME-Autostart-Notify` | the next phase waits for it, at most 10 s |
| **Start only if** | `AutostartCondition` (and its X-MATE-/X-GNOME- names) | `GSettings schema key` (that setting is true), `if-exists file` / `unless-exists file` (in `~/.config`); empty: always |
| **Installed program** | `TryExec` | started only if this program is installed, e.g. `picom` |
| **Only in desktops** | `OnlyShowIn` | e.g. `GSH;MATE;` (this desktop is GSH) |
| **Not in desktops** | `NotShowIn` | e.g. `KDE;GNOME;` |

Saving writes only what changed, as your copy in `~/.config/autostart` (which overrides the system's entry of the same
name); the other keys of the entry stay. The startup keys are written under both their names, so MATE reads the same.

Entries for other desktops only, or whose installed program is missing, are shown greyed at the end of the list with
the reason ("only in MATE", "picom not installed"), tick box off, and can still be edited or removed. Removed
(hidden) entries and ones turned off in MATE's own startup settings are not listed.

**Add a Program…** at the top opens the same window, empty. **Select…** beside the command opens a list of the
installed programs with their icons and a filter box (every word typed must match the name, comment or command; Enter
picks the first): a picked program fills the command (without its `%U`-style codes), name, comment and its other
startup settings, and is saved as a copy of its own entry (icon and translations kept). **Browse Files…** there picks
any program or script, starting in `/usr/bin`. A command can also be typed. The new entry gets a file name no
startup folder has yet (the program's own, or one made from the name).

## Displays

The top shows every connected screen to scale, named by its connector and the monitor's own name (from its EDID),
with its resolution and refresh rate; the primary one has a ★. Drag a screen to move it: let go, and its edges
snap to the nearest edges of the others (within 48 pixels); the whole layout is then moved so it starts at the top
left. A click picks a screen for the settings below:

| Setting | |
|---|---|
| **Screen** | the screen picked, also by clicking it above |
| **On** | on or off; a screen turned on is placed to the right of the others. One screen at least stays on |
| **Resolution** | the screen's modes, the monitor's preferred one first |
| **Refresh rate** | the rates of that resolution |
| **Rotation** | normal, left, upside down, right |
| **Mirror** | none, left to right, top to bottom, both |
| **Primary** | the primary screen: where the [panel](deskpanel) is, and where new windows and dialogs open |
| **Position** | the exact place, in pixels |

Nothing changes on the screens until **Apply**.

**Apply** sets the layout with one `xrandr` command, then asks *Keep this layout?*. **Keep** keeps it; **Go Back**,
closing the box, or no answer within 15 seconds puts the layout before back, so a layout that leaves the screens
dark cannot stay.

**Identify** shows each screen's connector and monitor name in the middle of it for three seconds.

**Reset** reads the layout the screens show now again, dropping the changes not applied.

Nothing changes on the screens until **Apply**.

**Apply** sets the layout with one `xrandr` command, then asks *Keep this layout?*. **Keep** keeps it; **Go Back**,
closing the box, or no answer within 15 seconds puts the layout before back, so a layout that leaves the screens
dark cannot stay. Going to another page while it asks goes back too.

**Identify** shows each screen's connector and monitor name in the middle of it for three seconds.

**Reset** reads the layout the screens show now again, dropping the changes not applied.

The page saves nothing itself: the [display plugin](desksettings#display) of desksettings sees every new layout
and saves it for the screens connected, whatever set it (this page, arandr, xrandr), and sets it again at login and
when screens are plugged in or out. It needs the `xrandr` command (`x11-xserver-utils`). This was the program
deskdisplay before.
