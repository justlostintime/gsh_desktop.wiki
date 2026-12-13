# desksettings, the settings daemon

The settings daemon of the gsh desktop, in place of MATE's `mate-settings-daemon`, taking over one area at a time.
Like MATE's, it is one program that loads plugins; here each plugin is a gsh script, compiled and loaded by
gb.scripter into desksettings' own process.

```
desksettings [segment]              run it (at login, 1 second after the session starts)
desksettings -q [segment]           stop it
desksettings -r [segment]           start it again: every plugin compiled and loaded afresh (after an edit)
desksettings -l [segment]           the plugins: where each is found, and how the running one is doing
desksettings --run <plugin> <method> [args...]
                                    load one plugin in this process, without starting it, and print what one of
                                    its methods returns
```

## Plugins

| Plugin | In place of MATE's | Does |
|---|---|---|
| **xsettings** | xsettings | the theme, icons, fonts, font smoothing, DPI and cursor every GTK program reads (below) |
| **display** | xrandr | the screen layout, remembered for each set of screens and set again at login and when screens are plugged in or out (below) |
| **keyboard** | keyboard | key repeat, click, bell, the keyboard layouts and options, Num Lock (below) |
| **mouse** | mouse | mice and touchpads: left-handed, speed, acceleration, middle button, tapping, scrolling (below) |
| **shortcuts** | keybindings | your own keyboard shortcuts (below) |
| **media-keys** | media-keys, mpris | volume, the player keys, the program keys, lock, power (below) |
| **xrdb** | xrdb | the X resources: old X programs' colours, from the colour mode or a theme (below) |
| **clipboard** | clipboard | the clipboard manager: what you copied stays when the program closes (below) |
| **housekeeping** | housekeeping | the low disk space warning and the thumbnail cleanup (below) |
| **automount** | (caja's automount) | drives plugged in: mounted, announced with Open and Eject, opened if you like (below) |

Each plugin takes over that area from MATE's (rfkill: airplane mode is the
radio keys below and the [panel](deskpanel)'s switch; the background is [deskicons](deskicons)').

## In place of mate-settings-daemon

mate-settings-daemon runs only in the MATE session (its startup entry says `OnlyShowIn=MATE`, see
[Installation](Installation#two-desktops-at-login)), desksettings only in the gsh desktop. Should both run at once,
each plugin waits while MATE's own for its area is on.

### Not done

Of mate-settings-daemon's plugins these have no gsh counterpart (none was in use here, 2026-12-11); each could become
a plugin when wanted:

| MATE's plugin | What it did | Without it |
|---|---|---|
| a11y-keyboard | sticky keys (Ctrl, Shift, Alt one at a time), slow keys, bounce keys, mouse keys (the number pad moves the pointer), toggle keys (a beep on Caps or Num Lock), from `org.mate.accessibility-keyboard` | they stay as the X server starts them: off |
| typing-break | started `mate-typing-monitor`, rest breaks after a time of typing, when `org.mate.typing-break` is on | put `mate-typing-monitor` in Startup Applications yourself |
| smartcard | locked the screen or logged out when a smart card was pulled out (`removal-action`) | nothing happens; logging in with a card is PAM's, not this |
| sound | refreshed PulseAudio's cached event sounds when the sound theme changed | a new sound theme shows after the next login |
| a11y-settings | accessibility settings for GTK programs | — |
| media keys: magnifier, screen reader, on-screen keyboard | started those programs | the keys do nothing |

`Plugins/Active` in `~/.gshdesktop/config/desksettings.conf` lists the plugins loaded, in order, with commas
(at first `xsettings,display,keyboard,mouse,shortcuts,media-keys,xrdb,clipboard,housekeeping,automount`). A plugin is found in the first of:

1. `~/.gshdesktop/plugins/<name>`: your own plugin, or your copy of one to change;
2. `~/.local/share/gsh-desktop/desksettings/<name>`: the installed ones;
3. `share/desksettings/<name>` beside `bin/`: the source, when desksettings runs from it.

`desksettings -l` shows which file each one comes from and whether it runs. The log is
`~/.gshdesktop/desksettings.log`.

## Writing a plugin

A plugin is a gsh script without a `#!` line, written as a class: its variables and subs, with

```gambas
Public Sub Start(Host As Object)     ' take over: read the settings, start timers, watch for changes
Public Sub Stop()                    ' let go: stop it all, give back what was taken
```

and any public methods you like (they can be called with `desksettings --run <plugin> <method>`). It loads the
components it uses itself, at the top of `Start`: `Component.Load("gb.dbus")` and so on. Timers and processes it
starts raise their events in the plugin, as in any class.

What `Host` gives it:

| | |
|---|---|
| `Host.Name` | the plugin's name |
| `Host.Log(text)` | a line in the log, with the plugin's name |
| `Host.Setting(key, default)`, `Host.Save(key, value)` | its own section of `desksettings.conf` |
| `Host.Notify(summary, body)` | a notification |

All plugins share one process. An error a plugin does not catch ends it, and [deskd](deskd) starts desksettings
again. A plugin that ends the process while it starts is left out the next time, with a notification, so the
others run; `desksettings -r` tries it again. A plugin that does not compile is left out, and the compiler's
messages are in the log.

## xsettings

Programs read their look from the XSETTINGS manager: the owner of the X selection `_XSETTINGS_S0`, which keeps the
settings in a property of its window. The xsettings plugin is that manager. It publishes MATE's own settings, the
same keys `mate-settings-daemon` reads, so nothing changes in looks:

- `org.mate.interface`: the GTK theme, icon theme, font, toolbar style, cursor blink, images in menus and buttons,
  the decoration layout and the other GTK habits;
- `org.mate.peripherals-mouse`: double-click time, drag threshold, cursor theme and size;
- `org.mate.sound`: the sound theme and event sounds;
- `org.mate.font-rendering`: smoothing, hinting, sub-pixel order and DPI (0: the screen's own).

It follows their changes as they happen (`gsettings monitor`), and writes the font and cursor settings into the X
resources too (`Xft.dpi`, `Xft.antialias`, `Xcursor.theme`...) for programs that read those.

While another manager holds the selection (MATE's xsettings plugin), it waits and takes over as soon as the
selection is free. To hand it over:

```
gsettings set org.mate.SettingsDaemon.plugins.xsettings active false
```

(`true` gives it back to MATE; `./install.sh --uninstall` does that.)

To compare:

```
desksettings --run xsettings Dump      what the running manager publishes, one line per setting
desksettings --run xsettings Preview   what the plugin would publish
```

When it took over here, the two were identical: 41 settings.

## display

The display plugin keeps the screen layout: which screens are on, their resolution, refresh rate, place, rotation,
mirroring and the primary one. Arrange the screens once, in the [Displays page](deskprefs#displays) of gsh Settings, arandr or with `xrandr`,
and the plugin keeps that layout for those screens.

- **Remembering is automatic.** It watches the X server's screen events (RandR). When the layout changes while the
  same screens stay connected, the new layout is saved for them. There is no save step.
- **A set of screens** is known by each one's connector and EDID (the description every monitor sends): another
  monitor on the same cable is another set, with its own layout.
- **At login, and when a screen is plugged in or out,** it looks up the layout saved for the screens connected now
  and sets it, only when it differs from what the screens show. Nothing saved for them: the screens stay as they
  are (plugging in or out is never saved by itself).
- The very first time, with nothing saved at all, the layout of the moment is saved as the starting point.

The layouts are in `~/.gshdesktop/config/display/`, one shell script for each set of screens, named after the
connectors, with a comment naming the screens and a single `xrandr` command: you can run one by hand, and arandr can
open it.

While mate-settings-daemon's own xrandr plugin is on, the display plugin saves layouts but never sets one: MATE
sets the layout at login and on plugging, from its `~/.config/monitors.xml`. To hand it over:

```
gsettings set org.mate.SettingsDaemon.plugins.xrandr active false
```

To look, without setting anything:

```
desksettings --run display Current     the screens connected now, their layout, and the file it is saved in
desksettings --run display Saved       every saved layout, the one for the screens connected now marked *
desksettings --run display Remember    save the layout of the moment for the screens connected now
```

## keyboard

The keyboard plugin sets what MATE's *Keyboard* preferences hold, read from the same settings, so that window keeps
working:

- `org.mate.peripherals-keyboard`: key repeat (on or off, delay, rate), key click and its volume, the bell (on or
  off, pitch, duration), and whether Num Lock is remembered;
- `org.mate.peripherals-keyboard-xkb.kbd`: the layouts with their variants, the keyboard model and the XKB options
  (such as `grp:win_space_toggle`, Win+Space between layouts). No layouts, model or options set: the system's own
  from `/etc/default/keyboard`, as the console and the login screen use.

It sets them with `xset` and `setxkbmap`, follows their changes as they happen (`gsettings monitor`), and sets it
all again when a keyboard is plugged in or out (a new keyboard starts with the system's defaults).

**Num Lock:** when its key turns Num Lock on or off, the state is saved (`numlock-state`), and set again at the next
login and on a keyboard plugged in.

While mate-settings-daemon's own keyboard plugin is on, it sets nothing. To hand it over:

```
gsettings set org.mate.SettingsDaemon.plugins.keyboard active false
```

(`./install.sh --uninstall` turns MATE's back on.) To compare, without setting anything:

```
desksettings --run keyboard Current    what the X server has now: repeat, click, bell, model, layout, options, Num Lock
desksettings --run keyboard Preview    what the plugin would set, the same lines
```

When it took over here, the two were identical. The accessibility keys (sticky, slow and bounce keys) are a
separate MATE plugin, still MATE's.

## mouse

The mouse plugin sets what MATE's *Mouse* preferences hold, read from the same settings, on each pointer device's
libinput properties (with `xinput`). A device is a touchpad when it can tap.

| Device | From | Set |
|---|---|---|
| Mouse | `org.mate.peripherals-mouse` | left-handed; speed (`motion-acceleration`, 1 to 10, as libinput's -1 to 1; -1 is the default, 0); acceleration profile (adaptive, flat; default leaves the device's own); middle button emulation |
| Touchpad | `org.mate.peripherals-touchpad` | on or off; tap to click, and whether two fingers give the right button and three the middle one or the other way; natural scrolling; two-finger or edge scrolling, and horizontal scrolling; disable while typing; left-handed (or as the mouse is); speed; acceleration profile |

Only a property that differs from the device's is set. It follows the settings' changes as they happen, and sets
them again when a mouse or touchpad is plugged in. The cursor theme and size, the double-click time and the drag
threshold are the [xsettings](#xsettings) plugin's. MATE's *locate pointer* (circles around the pointer when Ctrl is
pressed) is not done.

While mate-settings-daemon's own mouse plugin is on, it sets nothing. To hand it over:

```
gsettings set org.mate.SettingsDaemon.plugins.mouse active false
```

(`./install.sh --uninstall` turns MATE's back on.) To compare, without setting anything:

```
desksettings --run mouse Current    each mouse and touchpad, the properties the plugin looks after, as they are now
desksettings --run mouse Preview    the same, as the plugin would set them
```

Tested with a mouse: identical to MATE's, left-handed and speed followed, the receiver unplugged and plugged in. The
touchpad part is untested: the computer it was written on has none.

## shortcuts

The shortcuts plugin runs your own keyboard shortcuts: the custom ones made in MATE's *Keyboard Shortcuts* window,
kept in dconf under `/org/mate/desktop/keybindings/<id>/` as a name, a command (`action`) and a key (`binding`, such
as `<Primary><Alt>space`). That window still adds, changes and removes them.

Each key is grabbed on the whole screen, also with Num Lock and Caps Lock on, so it works whichever window has the
focus; pressing it runs the command in your home folder, apart from desksettings. A key held down runs it once.
A change in that window takes effect at once (`dconf watch`), and a new keyboard layout grabs the keys again, as
their keycodes may move.

The window manager's shortcuts (Alt+Tab, workspaces, the terminal, screenshots, show desktop) are
[deskwm](deskwm)'s; the
volume and other media keys are the [media-keys](#media-keys) plugin's.

While mate-settings-daemon's own keybindings plugin is on, it grabs nothing: a key has one grabber. To hand it over:

```
gsettings set org.mate.SettingsDaemon.plugins.keybindings active false
```

then `desksettings -r`. (`./install.sh --uninstall` turns MATE's back on.) To see what it grabs, without grabbing:

```
desksettings --run shortcuts List    each shortcut: its key, the keycode and modifiers, its command
```

Tested with the launcher's Ctrl+Alt+Space.

## media-keys

The media-keys plugin does the keyboard's special keys. Which key does what is MATE's own setting
(`org.mate.SettingsDaemon.plugins.media-keys`), so the keys can be changed there. Each key is grabbed on every
keycode that carries it (a keyboard may have several Play keys), also with Num Lock and Caps Lock on.

| Key (setting) | Does |
|---|---|
| Volume up, down (`volume-up`, `volume-down`) | the default output louder or softer by `volume-step` %, at most 100 %; louder unmutes; held down, it repeats |
| Mute (`volume-mute`) | the default output muted or not |
| the same with Alt (`…-quiet`) | the same, without the feedback sound |
| Microphone mute (`mic-mute`) | the default input muted or not |
| Play, Pause, Stop, Next, Previous | the music or video player: the one playing, else the one used last, else the first (MPRIS: Firefox, Chrome, VLC, Spotify, Rhythmbox and most others) |
| Calculator, Mail, WWW, Home, Search, Media, Tools, Help | your default program for it: the calculator, the mail program, the web browser, the file manager in your home folder, the search tool, the music player, the Control Center, the help |
| Ctrl+Alt+L (`screensaver`) | lock the screen ([deskscreen](deskscreen) `--lock`) |
| Ctrl+Alt+Delete (`power`) | [deskmenu](deskmenu)'s Power box: shut down, restart, suspend, log out |
| `logout` (no key by default) | MATE's log out dialog |
| Eject | eject the disc |
| Touchpad toggle | the touchpad on or off (MATE's setting, which the [mouse](#mouse) plugin follows) |
| Airplane (`XF86RFKill`) | every radio off (rfkill) when any is on, else every radio on again |
| Wi-Fi, Bluetooth, mobile broadband (`XF86WLAN`, `XF86Bluetooth`, `XF86WWAN`) | that radio alone, the same way |

The radio keys are not in MATE's settings: they are grabbed by their key names whenever `rfkill` is installed. A
notification says what happened ("Airplane mode on: every radio off", "Wi-Fi on"), also when a hardware switch
keeps a radio off. They replace mate-settings-daemon's rfkill plugin, a D-Bus airplane mode service nothing on this
desktop used; the [panel](deskpanel)'s network pop-up has the Airplane mode switch.

The volume keys show the level as a notification in the corner ("Volume 55 %", replacing the one before, when
`enable-osd` is on) and play the feedback sound. The magnifier, screen reader and on-screen keyboard keys are not
done.

While mate-settings-daemon's own media-keys plugin is on, it grabs nothing. To hand it over:

```
gsettings set org.mate.SettingsDaemon.plugins.media-keys active false
```

then `desksettings -r`. (`./install.sh --uninstall` turns MATE's back on.) For tests:

```
desksettings --run media-keys List           each key: its setting, the keycodes and modifiers it is grabbed as
desksettings --run media-keys Players        the MPRIS players running and their state
desksettings --run media-keys Press <name>   do what a key does (volume-up, play...), as if pressed
```

Tested: volume up, down and mute with the level shown, Play/Pause on a player, the Calculator key.

## xrdb

Old X programs (xterm, xcalc, xfontsel, Motif and Athena programs, Tk, Emacs built with the X toolkit) do not read
GTK's theme: they take their colours from the X resources. The xrdb plugin puts a theme's colours there, through the
same templates as MATE, so these programs match the desktop. What it merges, in this order (later wins):

1. `/etc/xrdb/General.ad`, then the other `/etc/xrdb/*.ad` (Motif, Xaw, Tk, Emacs, Editres): templates that use the
   colour names `BACKGROUND`, `FOREGROUND`, `SELECT_BACKGROUND`, `WINDOW_BACKGROUND`, `HIGHLIGHT`, `LOWLIGHT`...;
2. `~/.config/mate/xrdb/*.ad`: your own templates;
3. `~/.Xresources` and `~/.Xdefaults`: your own resources.

They are merged with `xrdb -merge` (which runs them through `cpp`, so `#define` and `#include` work).

**The colours** are a GTK theme's own: `deskcolors` starts GTK with the theme and prints the colours GTK draws it
with. Which theme is the setting `xrdb/Theme` in `~/.gshdesktop/config/desksettings.conf`:

| `xrdb/Theme` | Colours |
|---|---|
| `mode` (the default) | the desktop's [colour mode](Colour-Mode), as every gsh program follows it: dark is Adwaita dark (background `#353535`), light is Adwaita (`#f6f5f4`), system is your own GTK theme |
| a theme's name | that theme, whatever the mode: `Arc-Dark`, `vimix-compact-amethyst`, or `name:dark` for a theme's dark variant |

It merges again within 2 seconds when the colour mode, the GTK theme or one of the files changes. A change of
`xrdb/Theme` itself takes effect at `desksettings -r`. The `Xft.*` and `Xcursor.*` resources are the
[xsettings](#xsettings) plugin's.

While mate-settings-daemon's own xrdb plugin is on, it merges nothing. To hand it over:

```
gsettings set org.mate.SettingsDaemon.plugins.xrdb active false
```

then `desksettings -r`. (`./install.sh --uninstall` turns MATE's back on.) To look, without merging:

```
desksettings --run xrdb Colours    the theme used and its colours
desksettings --run xrdb Preview    every resource it would merge, as xrdb reads them
GTK_THEME=Adwaita:dark deskcolors  a theme's colours
```

It sets the same 186 resources as MATE's plugin. With your own theme the text areas and selections come out in the
theme's real colours, where MATE's (reading GTK 2's style) gave the window grey. Tested: dark at the takeover, then
the colour mode to light and back, followed each time.

## clipboard

In X11 copying puts nothing anywhere: the program you copied from keeps what you copied and hands it over when you
paste. Close the program and it is gone, unless a clipboard manager keeps it. The clipboard plugin is that manager
(the freedesktop clipboard manager specification, as MATE's plugin):

- it owns the selection `CLIPBOARD_MANAGER`, so programs know a manager runs;
- a GTK, Qt or LibreOffice program that closes while it holds the clipboard first asks it to save the clipboard
  (`SAVE_TARGETS`): every format the program offers (plain text, HTML, RTF, images, the program's own) is fetched,
  large ones in pieces (`INCR`), and the plugin holds the clipboard and hands them out to whoever pastes, until
  something else is copied.

More than MATE's: it watches who holds the clipboard (XFixes) and keeps a copy of the text of each copy, so the text
survives a program that closes without asking (an old X program, one killed or crashed). Not when the program marks
it as a password manager's secret (`x-kde-passwordManagerHint`, as KeePassXC does): that is never kept.

While another clipboard manager runs (mate-settings-daemon's), it waits and takes over when that one lets go:

```
gsettings set org.mate.SettingsDaemon.plugins.clipboard active false
```

(`./install.sh --uninstall` turns MATE's back on.) `desksettings --run clipboard Status` shows who holds the
clipboard and its manager, and the formats on offer.

Tested in a nested X server (Xephyr): a GTK program that copies and exits, xclip killed with text copied, 2.6 MB of
text both ways (identical), a password manager's secret (not kept); then on the desktop: LibreOffice closed with a
copy, all 11 formats kept, the paste worked.

## housekeeping

Two jobs, with MATE's own settings (`org.mate.SettingsDaemon.plugins.housekeeping`, `org.mate.thumbnail-cache`),
followed as they change.

**Low disk space.** Every minute each mounted disk is looked at: not the system's own (proc, tmpfs, efivars,
snaps...), not read-only ones, not those under a path in `ignore-paths`. Each disk is read by its own `df`, cut off
after 10 seconds, so a network share whose server hangs holds up only its own check, never desksettings. Shares of
one server with the same size are one disk (one warning, not one per share).

| Setting | Default | |
|---|---|---|
| `free-percent-notify` | 0.05 | warn under 5 % free... |
| `free-size-gb-no-notify` | 2 | ...and under 2 GB free (big disks do not nag) |
| `free-percent-notify-again` | 0.01 | warn again only after a further 1 % fall... |
| `min-notify-period` | 10 | ...and 10 minutes after the last warning |
| `ignore-paths` | `[]` | mount points never looked at |

The warning (through [desknotify](desknotify), critical: it stays until answered) has the buttons that apply:
**Examine** (the disk usage analyser on that disk), **Empty Trash** (when the trash holds files; empties it for good),
**Ignore** (no more warnings about that disk until the next login). A warning still open when the plugin stops is
closed with it, so its buttons never act on a plugin that has gone.

**Thumbnails.** Five minutes after the start, then every hour, the previews file managers keep in
`~/.cache/thumbnails` older than `maximum-age` days (180) are deleted, then the oldest until the cache is under
`maximum-size` MB (512). -1 is no limit.

While mate-settings-daemon's housekeeping plugin is on, it does nothing:

```
gsettings set org.mate.SettingsDaemon.plugins.housekeeping active false
```

(`./install.sh --uninstall` turns MATE's back on.) To look, nothing warned or deleted:

```
desksettings --run housekeeping Disks         each disk: free space, and whether it would be warned about
desksettings --run housekeeping Thumbnails    what the cleanup would delete
```

Tested: every disk read as df reads it, `/home` warned about under test limits, the warning closed at the plugin's
stop, the thumbnail count matched `find` (13 older than 180 days, deleted at the first cleanup).

## automount

Drives plugged in (USB sticks, SD cards, external disks: what udisks2 marks `HintAuto`) are mounted, as caja does in
MATE. Every partition of the drive with a file system is mounted, but not those udisks2 marks to be ignored (such as
boot partitions); the internal disks never. udisks2 is watched and read through gb.dbus; mounting and ejecting run
`udisksctl`, so desksettings never waits on a slow drive. An encrypted drive (LUKS) is not unlocked: the file
manager asks for its passphrase.

Each partition mounted is announced for 30 seconds through [desknotify](desknotify), with two buttons: **Open** (the
mount point in the default file manager) and **Eject** (every partition of that drive unmounted, then the drive
powered off; a second notification says when it can be pulled out). The drives already plugged in at login are
mounted without a notification.

Its settings, in `config/desksettings.conf`, section `[automount]`, set in the [gsh Settings](deskprefs) window's
Drives page and followed at once (desksettings reads its file again when it changed):

| Setting | Default | |
|---|---|---|
| `Mount` | True | mount drives when they are plugged in |
| `Open` | False | and open each one in the default file manager |
| `AtLogin` | True | mount the drives already plugged in at login |
| `AtLoginOpen` | False | and open each of those in the default file manager |

MATE's own `org.mate.media-handling` settings stay MATE's: caja follows them in the MATE session. To look, nothing
mounted:

```
desksettings --run automount Drives     each drive and partition: whether it would be mounted, and why not
```

Tested with a USB stick: mounted at a restart of desksettings (no notification), and when plugged in (opened,
announced; Eject unmounted it and powered it off).
