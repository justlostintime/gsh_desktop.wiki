# deskscreen, the screensaver

When the computer has been idle for a while, deskscreen covers every screen until a key is pressed or the mouse
moves. It also locks the screen, with the help of **xsecurelock**, a small locker made for exactly this.

```
deskscreen [segment]             run it (at login, 3 seconds after the session starts)
deskscreen --settings [segment]  the Screensaver Settings window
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

deskscreen draws, it does not lock. The lock is xsecurelock's: deskscreen starts it on its own, so the screen stays
locked even if deskscreen ends or crashes. Type your password to unlock; the time and date show on the lock screen.

The screen locks:

- from the menu's **Lock Screen** button (see [deskmenu](deskmenu));
- before the computer sleeps, whatever starts the sleep: the menu's Suspend, the Power box, a suspend key,
  `systemctl suspend`. deskscreen holds the sleep back (a logind "delay" lock, at most a few seconds) until the lock
  screen is up, so nothing of your desktop shows when the computer wakes;
- with `deskscreen --lock`, or **Lock Now** in the settings window;
- when the screensaver starts, if you turn that on, at once or after it has run for some minutes;
- when a program asks through D-Bus (`org.freedesktop.ScreenSaver.Lock`, `org.mate.ScreenSaver.Lock`).

xsecurelock is not installed with Linux Mint. Install it once:

```
sudo apt install xsecurelock
```

## In place of mate-screensaver

deskscreen answers on the session D-Bus as `org.freedesktop.ScreenSaver` and `org.mate.ScreenSaver` (Lock,
Inhibit, UnInhibit, GetActive, SetActive, GetActiveTime, SimulateUserActivity, the ActiveChanged signal), so
programs that talk to MATE's screensaver talk to it.

Only one screensaver can own those names. Once xsecurelock is installed, deskscreen turns mate-screensaver off: it
puts a disabled copy of its login entry in `~/.config/autostart` (as MATE's *Startup Applications* would) and
stops the running one. `./install.sh --uninstall` removes that copy, and mate-screensaver starts again at the next
login.

Until xsecurelock is there, mate-screensaver stays in charge of idle and locking; deskscreen only shows its
preview and its settings, and waits for the names.

## Screensaver Settings

Open it from the panel's right-click menu (**Screensaver Settings…**), from **Preferences → Screensaver** in the
menu, or with `deskscreen --settings`. Every change is saved at once.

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
