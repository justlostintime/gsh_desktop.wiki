# deskscreen, the screensaver

When the computer has been idle for a while, deskscreen covers every screen until a key is pressed or the mouse
moves. It also locks the screen, with the login screen's own lock (LightDM), or with **xsecurelock** where there is
no LightDM.

```
deskscreen [segment]             run it (at login, 3 seconds after the session starts)
deskscreen --settings [segment]  the gsh Settings window's Screensaver page
deskscreen --activate [segment]  start the screensaver now (a preview)
deskscreen --lock [segment]      lock the screen now
deskscreen -q [segment]          stop it (a locked screen stays locked)
```

## What it shows

| Choice | On every screen |
|---|---|
| **Nothing** | the screen stays as it is (useful with the lock, or with the displays turned off) |
| **Blank** (the default) | black |
| **A dim clock** | the time and date in grey on black, each screen in its own place, moving every minute so nothing burns in |
| **A slideshow** | the pictures of a folder (your Pictures folder unless you choose another, its subfolders too), in a random order, each fitted to the screen and faded in |

The screensaver covers everything, the panel too, and holds the keyboard and the mouse: the first key or movement
ends it and goes to no window.

It does not start:

- while a program asks the session not to go idle (a film player, a presentation, a call): through
  `org.freedesktop.ScreenSaver.Inhibit` or the session manager;
- while the active window is full screen, unless you turn that off.

## Locking

deskscreen draws, it does not lock. When you logged in through LightDM (Linux Mint's login screen), the lock is
LightDM's (`dm-tool lock`): the login screen comes up on a console of its own, and you unlock by logging in again
as yourself, which takes you back to your desktop as you left it. Nothing of your session can show over it: not the
compositor, not a window that opens while you are away. deskscreen knows the screen is locked while your session is
not the one on the screen (logind).

Without LightDM the lock is xsecurelock's: deskscreen starts it on its own, so the screen stays locked even if
deskscreen ends or crashes; the time and date show on its lock screen. A compositor such as picom can draw over
xsecurelock; xsecurelock then shows "INCOMPATIBLE COMPOSITOR, PLEASE FIX!" across the screen instead of the lock.
GDM and SDDM (GNOME's and KDE's login screens) have no such lock yet; using theirs is planned.

The screen locks:

- from the menu's **Lock Screen** button (see [deskmenu](deskmenu));
- before the computer sleeps, whatever starts the sleep: the menu's Suspend, the Power box, a suspend key,
  `systemctl suspend`. deskscreen holds the sleep back (a logind "delay" lock, at most a few seconds) until the lock
  screen is up, so nothing of your desktop shows when the computer wakes;
- with `deskscreen --lock`, or **Lock Now** in the settings window;
- when the screensaver starts, if you turn that on, at once or after it has run for some minutes;
- when a program asks through D-Bus (`org.freedesktop.ScreenSaver.Lock`, `org.mate.ScreenSaver.Lock`).

xsecurelock comes with the package; with install.sh, install it once (`sudo apt install xsecurelock`): it is the lock
where there is no LightDM.

## In place of mate-screensaver

deskscreen answers on the session D-Bus as `org.freedesktop.ScreenSaver` and `org.mate.ScreenSaver` (Lock,
Inhibit, UnInhibit, GetActive, SetActive, GetActiveTime, SimulateUserActivity, the ActiveChanged signal), so
programs that talk to MATE's screensaver talk to it.

Only one screensaver can own those names: mate-screensaver runs only in the MATE session. With neither LightDM nor
xsecurelock, deskscreen shows its preview and its settings but does not lock.

## Screensaver Settings

The **Screensaver** page of the [gsh Settings](deskprefs) window: from the panel's right-click menu
(**Screensaver Settings…**), from **Preferences → Screensaver** in the menu, or with `deskscreen --settings`. Every
change is saved at once, and deskscreen reads it again at once (the page sends it `SIGUSR2`).

- **Show**: Nothing, Blank, A dim clock, A slideshow; the pictures' folder (Choose…) and how long each picture stays.
- **When**: the idle minutes before it starts (0: never); the minutes before the displays turn off (0: never);
  not while a window is full screen.
- **Lock**: lock when the screensaver starts, at once or after some minutes; lock before the computer sleeps (on).
- **Preview** shows it now; **Lock Now** locks.

## Settings file

`~/.gshdesktop/config/deskscreen.conf`:

| Setting | Default | |
|---|---|---|
| `Saver/Show` | `blank` | `none`, `blank`, `clock` or `slideshow` |
| `Saver/IdleMinutes` | MATE's idle delay (`org.mate.session idle-delay`) | minutes idle before it starts; 0: never |
| `Saver/Folder` | your Pictures folder | the slideshow's pictures |
| `Saver/SlideSeconds` | `12` | seconds each picture shows (3 at least) |
| `Saver/SkipFullscreen` | `true` | not while the active window is full screen |
| `Saver/DisplayOffMinutes` | `0` | turn the displays off after this many idle minutes; 0: never |
| `Lock/OnIdle` | `false` | lock when the screensaver starts |
| `Lock/DelayMinutes` | `0` | ...after it has run this long |
| `Lock/OnSleep` | `true` | lock before the computer sleeps |

[deskd](deskd) keeps deskscreen running: if it crashes it is started again.
