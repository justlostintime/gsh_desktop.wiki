# Status and plans

**In development.** X11; two desktops at login: gsh desktop (ours only, on its own session manager desksession) and
MATE (as it was, on mate-session).

## Working

- [deskwm](deskwm): the window manager of the gsh desktop, in daily use on four screens; frames, the mouse,
  snapping to the screen's edges, `--replace` and every key set in marco's settings here (27: Alt+Tab, the window
  menu, close, move, size, minimize, maximize, the switchers, workspaces, show desktop, Alt+F1/F2, the terminal, the
  screenshots) tried by the user.
- [desksession](desksession): tested on a private D-Bus (phases, entries left out, delays, restarts, registration,
  inhibitors, logout asked, told and stopped, a refusal, a forced logout); the gsh desktop's session manager since
  2026-12-13: logins (everything up in about 5 seconds, no mate-session) and logouts from the menu. Restart, Shut
  Down and the power button's box under it not tried yet.
- [deskpolkit](deskpolkit): the password box, the session's polkit agent from login; Synaptic's password asked and
  accepted, a withdrawn request and Cancel tried. A wrong password's second try not yet tried.
- Two desktops at login: each tested; the gsh desktop is up about 5 seconds after login, with only our programs;
  the saved screen layout is set before the desktop draws.

- [deskd](deskd): windows, active window, workspaces, theme; variables, events and handlers; starts at login.
- [deskwin](deskwin): every action tested on a test window; showing the desktop works on the live desktop (the
  panel's button uses the same call).
- [desklist](desklist): the window list with its right-click menu, one per segment; opened from the panel, not at login.
- [Colour mode](Colour-Mode): dark, light or system, kept across logins.
- [desklaunch](desklaunch): search, start, pin, move; waits in the background for its shortcut.
- [Settings](Settings) in `~/.gshdesktop/config`, shared values in the segment.
- [deskmenu](deskmenu): the applications menu in its own windows: categories opened by hovering, a regular
  expression search, session buttons; a right click on a program: start, add to desktop, pin to the panel, edit its
  entry; a Settings row above the session buttons.
- [deskpanel](deskpanel): the gsh logo for the applications menu, launcher button, show
  desktop, pinned programs, window buttons, workspaces, system tray (D-Bus status icons and the X11 tray), clock; a
  dock on any outer side of any screen, its size and background chosen from its right-click menu. It covers
  everything MATE's bottom panel does.
- [deskd](deskd) keeps the desktop running: a crashed or killed desksettings, deskicons, deskpanel, deskmenu, desklaunch or deskscreen is
  started again (three times a minute at most, then a notification), the panel does the same for deskd; tested by
  killing them.
- deskpanel's network button: every device by kind, Wi-Fi networks and passwords, the Networking switch and
  Reset Network; follows every change, with a notification when a connection comes up or goes down (tested with a
  bridge of its own); asks a saved Wi-Fi's changed password. Replaces nm-applet (in the gsh desktop).
- deskpanel's sound button: volume, mute, the output; follows every change. Replaces MATE's volume icon (in the gsh desktop).
- [deskicons](deskicons): the desktop in place of caja's: background, icons kept clear of the panel, select, open,
  move, trash, rename, new folder or document, icon size, edit and new launchers, files dropped from other programs.
- [desknotify](desknotify): the notification pop-ups in place of MATE's daemon, started at login (kept by deskd); tested with
  notify-send and direct D-Bus calls (markup, actions, critical, replace, close, expiry, focus kept).
- [deskscreen](deskscreen): the screensaver (nothing, blank, a dim clock, a slideshow) on every screen, the lock
  (LightDM's login screen, else xsecurelock), the D-Bus screensaver names; tested: clock and slideshow on four screens, the settings window.
  Locks before every sleep. Replaces mate-screensaver.
- [deskd](deskd#the-power-keys) handles the power button (a Power box: shut down, restart, suspend, log out, cancel;
  confirmed with the real button) and the suspend and hibernate keys. Replaces mate-power-manager.
- [desksettings](desksettings): the settings daemon, plugins compiled and loaded by gb.scripter; the xsettings
  plugin publishes the theme, fonts and cursor in place of MATE's (identical, 41 settings; changes followed; checked
  in a new program). The display plugin remembers the screen layout for each set of screens (tested: reading the
  four screens here, saving, declining while MATE's plugin is on, setting it at a restart, a cable pulled and put
  back). The keyboard plugin sets repeat, click, bell, layout and options, and keeps Num Lock (tested: identical to
  MATE's, a changed delay followed, Num Lock saved from its key, a keyboard unplugged and plugged in). The mouse
  plugin sets mice and touchpads (tested with a mouse: identical to MATE's, left-handed and speed followed, a
  replug; touchpads untested). The shortcuts plugin runs your own shortcuts (tested with the launcher's
  Ctrl+Alt+Space). The media-keys plugin does the volume, player and program keys (tested: volume, mute, Play/Pause
  on a player, the Calculator key). The xrdb plugin gives old X programs the colour mode's colours or a theme's
  (tested: dark at the takeover, light and back).
- desksettings' automount plugin: a USB stick mounted at a restart and when plugged in, opened, ejected from the
  notification. [deskprefs](deskprefs), the gsh Settings window: the Drives page tried by the user; a change
  there reaches the running plugin (Open ticked, the stick plugged in: it opened). All 17 pages (2026-12-13):
  each opened on the live desktop and checked against the settings before and after (opening a page changes
  nothing); the Shortcuts page's key capture, the menu's Settings row, a screen's own background and the colour
  pop-up tried by the user. The Displays page is the former deskdisplay (tested with four screens).
- The Debian package (`build-deb.sh`, 2026-12-13): installed with apt on a fresh Linux Mint 22.3 MATE in a virtual
  machine, gsh from its PPA and Gambas 3.22 from the openSUSE build service; every program and page compiles there,
  the gsh desktop logs in and works. Found there and fixed: picom on software OpenGL (the VM) made everything slow
  (now XRender there), and icons in folders the programs did not search (Mint-Y's `legacy/24`: they now read each
  theme's own folder list). No Bluetooth icon in a VM without a Bluetooth adapter (blueman shows none).
- [gsh_assets](gsh_assets) (2026-12-13): the icon, the list and the editor (changing, closing with and without
  saving, the dark colours) tried by the user.
- The panel no longer lists itself: deskwm keeps a dock's state when it takes it again, and deskd leaves docks and
  the desktop out of the window list (confirmed by the user).
- The gsh logo background at a first login: seen at a first login in a fresh Linux Mint 22.3 VM.
- [deskstart](deskstart), the start-up screen (2026-12-14): seen at a first login in the VM with empty caches: the
  library compiled in 26 s, all parts up 33 s after the login (before: over 2 minutes of blank screen).
- [desksplash](deskstart#desksplash-the-first-picture) (0.1.7, 2026-12-14): the logo within a moment of the login in the
  VM (before: 10 s of black screen while gsh compiled itself), all parts up 40 s after the login.
- 0.1.8.5 (2026-12-16): the panel's pinned buttons no longer flash while a window title changes, Delete works on
  selected desktop icons, and [gsh_assets](gsh_assets) has a version column, a right-click menu, Help from the
  files' help comments and a revert that offers to save your copy first (all tried by the user).
- 0.1.8.6 (2026-12-20): [deskwm](deskwm) opens a window where the program asked (dialogs were always centred on
  their main window; tried by the user), and minimized Qt programs come back from the panel (they minimized
  themselves again; tried by the user).
- 0.1.8.7 (2026-12-20): [deskwm](deskwm): a panel counts as the screen's edge for full screen and the halves, and
  dragged windows stay within reach of a panel at any side (tried by the user).
- 0.1.8.8 (2026-12-20): the desktop forms behind the [start-up screen](deskstart) instead of flashing through it
  (tried by the user at a login in the VM: much better).
- 0.1.8.9 (2026-12-20): desksplash sets the saved screen layout before it shows anything: the start-up screen no
  longer changes size at login (tried by the user at a login in the VM: much smoother).
- 0.1.8.10 (2026-12-20): the [Startup Programs](deskprefs#startup-programs) page edits every startup setting (menu
  on each name, edit window with help on each field, greyed entries for other desktops, Add a Program… with a
  program picker); tried by the user in the VM.
- 0.1.8.11 (2026-12-20): [gsh Settings](deskprefs) ends when its window closes (a closed Settings window's program
  kept running, unseen, until logout); tested in the VM.
- 0.1.8.12 (2026-12-20): the desktop's first background is the gsh logo in [full colour](deskicons) (the original
  picture, not the traced copy with few colours); seen in the VM, liked by the user.
- 0.1.8.13 (2026-12-20): the gsh logo itself is a fine colour trace of the original picture, so the panel, menu,
  start-up picture and login badge are in full colour too; the extra picture of 0.1.8.12 dropped (package ~550 KB
  again); confirmed by the user in the VM.
- 0.1.8.14 (2026-12-21): [deskicons](deskicons): icons can be dragged onto other programs' windows, files dropped from
  a file manager arrive on the desktop again, and a file of the same name is never overwritten without asking (Keep
  Both, Replace, Skip); the copy setting of Drop Files Action works; tested with Dolphin and caja, confirmed by the user.
- 0.1.8.15 (2026-12-21): [deskicons](deskicons): the keys held while dropping files on the desktop work: Ctrl copies,
  Shift moves, Ctrl+Shift links (before, Ctrl moved them); tested with Dolphin and caja, confirmed by the user.
- 0.1.8.16 (2026-12-22): the [desktop toys](desktoys): clock, shrimp, system monitor, temperatures and drives, network
  info, calendar, music player, weather and sticky notes, on a new page of [gsh Settings](deskprefs); tried by the user
  in the VM, the music player on a real computer too; the start at login tested in the VM.
- 0.1.8.17 (2026-12-22): [deskpanel](deskpanel#the-system-tray): a tray icon whose program hangs no longer stops the
  panel when it is clicked; found on the user's desktop, tested in the VM.
- 0.1.8.18 (2026-12-22): [desksettings](desksettings) sleeps until a key, the clipboard or the screens want it, in place
  of looking up to 40 times a second (4.5 % of a processor core before, 0.2 % after), and with gsh 1.8.5-17 so do the gsh
  processes behind each part; tested in the VM.
- 0.1.8.19 (2026-12-22): the password box ([deskpolkit](deskpolkit)) and the notifications ([desknotify](desknotify)) have
  proper margins, and the password box's list of users follows the colour mode; users had complained of the spacing;
  tested in the VM.
- 0.1.8.20 (2026-12-22): the shrimp ([desktoys](desktoys)) can swim across all screens, a setting shown only when there
  are several; tried on a computer with four screens, simulated for hours, the package tested in the VM.
- 0.1.8.21 (2026-12-22): the volume pop-up of [deskpanel](deskpanel) opens with the volume (it opened at 0 until the
  sound changed); the old and the new panel compared in the VM, the package tested there.
- 0.1.8.22 (2026-12-23): a new toy, [Gambas farm](desktoys#gambas-farm): finds, installs, updates and removes programs of
  the Gambas software farm; tested in the VM with the real farm and a stand-in server, confirmed by the user.
- 0.1.8.23 (2026-12-23): the first of the [optional apps](Optional-Apps), packages of their own: the
  [Gambas Playground](Optional-Apps#gambas-playground), 108 small Gambas programs to browse, change and run; the
  desktop recommends it, and it can be removed; the examples, the upgrade and the removal tested in the VM.
- 0.1.8.24 (2026-12-23): [Desktop Software](Optional-Apps#desktop-software) in the main menu: the optional apps to
  install, update, open and remove, the number of updates in the menu's row; tested in the VM.
- 0.1.8.25 (2026-12-25): [deskicons](deskicons): after a file icon had been dragged, all the icons flashed whenever the
  pointer moved over one; now only the icon under the pointer is redrawn; measured in the VM.

## Plans

- Done in the gsh desktop: MATE's panel, desktop (caja's), volume icon, notification daemon, screensaver, network
  icon, power manager, settings daemon (what is not done is listed on the [desksettings](desksettings#not-done)
  page), window manager and password box (polkit agent). MATE stays as a second desktop at login.
- Done too: the session manager ([desksession](desksession)); MATE's session is MATE's own again.
- Next, toward a desktop that installs without MATE: perhaps its own settings schemas.

Dark colours stay the default for every part.
