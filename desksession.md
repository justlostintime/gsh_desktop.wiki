# desksession, the session manager

The session manager of the gsh desktop, in place of MATE's `mate-session`. The login screen starts it, it starts the
session's programs, and the session lasts as long as it runs: when it ends, the login screen comes back.

The login screen's **gsh desktop** starts it; **MATE** stays on mate-session (see
[Installation](Installation#two-desktops-at-login)).

```
desksession          run the session (the login screen starts it)
desksession --help
```

## The start

The login screen runs `deskgo`, which shows the first picture ([desksplash](deskstart#desksplash-the-first-picture))
and then becomes desksession.

First it starts the [start-up screen](deskstart), which compiles the shared library the parts use (once, at a first
login), and waits until it says the library is ready (or ends, or 5 minutes pass). Before that it makes the X name
`_NET_SUPPORTED`: on a brand-new X server no window manager has made it yet, gb.gtk3 reads it, and GTK ends the
program on that X error.

Then it starts the programs in mate-session's phases, one after the other:

| Phase | What starts | Waits |
|---|---|---|
| Initialization | the keyring, accessibility | for those that say they register, at most 10 s |
| WindowManager | the window manager ([deskwm](deskwm)) | until it has registered, at most 10 s |
| Panel | (MATE's panel, in the MATE session only) | |
| Application | everything else: ours, the compositor (picom), blueman, the polkit password agent, mintupdate... | |

The programs are:

- the **startup entries** for this desktop: `~/.config/autostart` first, then each `$XDG_CONFIG_DIRS/autostart`
  (`/etc/xdg/autostart`); of two with the same name the first is used. Left out, each with its reason in the log:
  `Hidden=true`, turned off in *Startup Applications*, `OnlyShowIn`/`NotShowIn` for another desktop (this one's
  name is `GSH`, from the login file's `DesktopNames`, in `XDG_CURRENT_DESKTOP`), `TryExec` not installed, an
  `AutostartCondition` that does not hold (`GSettings schema key`, `if-exists`, `unless-exists`), or a name in
  `Session/Skip` (below);
- the **required components**, `Session/Required` in `~/.gshdesktop/config/desksession.conf`
  (`gsh-window-manager.desktop`), found in the applications folders.

So MATE's own programs (settings daemon, screensaver, power manager, volume and network icons, password box), whose
entries say `OnlyShowIn=MATE`, never start here, and ours, which say `OnlyShowIn=GSH`, never start in MATE. What the
gsh desktop needs of the programs the system starts for other desktops only has its own entries, marked `GSH`, running
the same programs: the keyring (passwords, SSH keys, certificates), the on-screen keyboard and the screen reader
(these two when turned on in the accessibility settings).

`Session/Skip`, startup entries never started, names with commas, is `nm-applet.desktop,picom.desktop` by default:
nm-applet's entry is for every desktop but KDE and GNOME, and the [panel](deskpanel)'s network button does its work;
picom's own entry is for every desktop, and `gsh-compositor.desktop` starts picom with the desktop's options. The
[gsh Settings](deskprefs#startup-programs) window's Startup Programs page ticks entries on and off, and edits their startup settings.

Each runs in your home folder with `DESKTOP_AUTOSTART_ID`, so it can register. An entry's delay
(`X-MATE-Autostart-Delay`) starts it that much later. One marked `X-MATE-AutoRestart` is started again when it ends,
at most 3 times a minute; not when it ended well within 5 seconds of its start.

At a login here everything is up within about 5 seconds.

## On D-Bus

It is `org.gnome.SessionManager` on the session bus, as mate-session is, so programs written for MATE or GNOME work
with it:

| Method | Used by |
|---|---|
| RegisterClient | the window manager, the polkit agent, accessibility: they are then asked at the end |
| Inhibit, Uninhibit, IsInhibited | programs holding the logout or the idle back (mintupdate while it checks, a video player); [deskscreen](deskscreen) asks before it starts |
| Setenv | a program passes a variable to the programs started after it |
| Logout, RequestShutdown, RequestReboot | the [applications menu](deskmenu)'s Log Out, Restart and Shut Down |
| Logout (mode 0), Shutdown, Reboot | `mate-session-save --logout-dialog`, the logout key: deskmenu's Power box asks first |

A program that leaves the bus loses its registration and its inhibitors.

**The keyring's variables.** When desksession starts the keyring it reads its answer (`SSH_AUTH_SOCK=...`,
`GNOME_KEYRING_CONTROL=...`) and sets those for every program started after it. A keyring still running from your
last login does not call Setenv itself, so without this the SSH agent was known only after a fresh boot.

**Qt programs** take the GTK theme (dark or light, as the GTK programs) by themselves only in desktops they know,
such as MATE. desksession sets `QT_QPA_PLATFORMTHEME=gtk3` (unless you set it) so they do here too.

## The end

1. Something holds the logout back (an inhibitor)? A notification names it, with **Log Out Anyway** (or Restart,
   Shut Down Anyway) and Cancel.
2. The registered programs are asked (QueryEndSession). One that says no stops the end: they are all told it is
   cancelled, and the notification names it.
3. They are told it ends (EndSession), then stopped (Stop).
4. Every program it started gets SIGTERM, with the processes under it; then desksession ends and the login screen
   comes back. After a shutdown or restart it asks logind for it first.

A forced logout (mode 2), or SIGTERM to desksession, skips the asking.

## Not done

The old X session protocol (XSMP, `SESSION_MANAGER`: programs run without it), saving the session, the Presence
interface, inhibitors for suspend.

## Log

`~/.gshdesktop/desksession.log`: each program started, left out (and why), ended, started again; each registration
and inhibitor; the end step by step.
