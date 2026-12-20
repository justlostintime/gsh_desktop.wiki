# deskstart, the start-up screen

The screen you see while the gsh desktop starts. [desksession](desksession) starts it before any other part.

```
deskstart --parts deskwm,deskd,...   (desksession starts it so)
deskstart --demo                     show it, pretending the parts come to life; starts nothing
deskstart -h
```

## What it does

1. **Prepares the shared library.** Every part uses one big library (shmmem, the desktop's shared memory). Gambas
   compiles it to fast machine code the first time it is used, and keeps the result in `~/.cache/gambas3/gb.jit`.
   deskstart compiles it once, then tells desksession to go on ("ready" on its output). Without this, every part
   compiled it at the same time at a first login: over 2 minutes of blank screen on a 2-processor VM, now 26 s.
   Later logins find it compiled: a moment.
2. **Shows each part coming to life.** A row of icons, one for each part desksession starts (window manager,
   settings, notifications, password box, deskd, desktop, screensaver, panel, menu, launcher, gsh_assets): grey
   while the part starts, bright once its pid file appears.

The screen covers the primary screen: dark, the gsh logo, "Starting the gsh desktop", a spinner while the library
compiles. At a first start a note says that this compiles every part once and can take a few minutes, and that
nothing has crashed. It appears only when the start takes more than a second, closes when every part is up, and a
click hides it (the desktop still starts). After 10 minutes it gives up and a notification names the parts missing.

The desktop forms behind it: while it shows, its window is named in the root window's `_GSH_STARTSCREEN`, and
[deskwm](deskwm) keeps that window above every window it stacks (the desktop, the panel, new windows); it also puts
itself on top again every 50 ms, for any window the window manager does not stack (0.1.8.8; before, it did so once a
second and the desktop flashed through it).

## desksplash, the first picture

gsh itself needs some seconds to compile its own parts the first time, before it can run any gsh script (desksession
included): about 10 s of black screen in a 2-processor VM. So the login screen runs `deskgo`, a shell script that
starts **desksplash** and then becomes desksession. desksplash is a small Gambas program, already compiled, run by
`gbr3` with nothing to compile: the gsh logo and "Starting the gsh desktop" over the primary screen, within a moment
of the login. deskstart ends it once its own screen is up (same logo, same place); it also ends by itself when the
panel is up, after 5 minutes, or on a click.

- It is compiled at install time for the Gambas installed there: the package's install script into
  `/usr/share/gsh-desktop/desksplash.gambas`, install.sh into `~/.local/share/gsh-desktop/desksplash.gambas`. Both use
  Gambas's `gbc3` and `gba3` (gambas3-dev-tools). Without it the desktop starts the same, the screen black until
  deskstart's.
- It draws with plain Xlib and Xft, not GTK: on a brand-new X server GTK ends a program on an X error (it reads
  `_NET_SUPPORTED`, a name no window manager has made yet). desksplash makes that name and keeps its connection, so
  the GTK programs after it start.
- Before it shows anything it sets the screen layout the [display plugin](desksettings) saved for the screens
  connected, while the screen is still black (since 0.1.8.9): set later by the plugin, it made the start-up screen
  change size in front of the user (in a VM: from the login screen's 1280x800 to the saved 1920x1080). It finds the
  saved file the same way as the plugin; nothing saved, or the display plugin not in desksettings' list: the screens
  stay as they are. It and deskstart still follow the screens' size if it changes later.

## Notes

- The compile options cannot be lowered to save time: Gambas puts them in the cached file's name, so the parts,
  which use the default options, would not find it and would compile it again (tried: `-O1` would compile in 22 s
  instead of 33 s, but every part then compiled again).
- Log: `~/.gshdesktop/deskstart.log`, problems only.
