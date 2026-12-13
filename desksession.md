# desksession, the session manager

The session manager of the gsh desktop, in place of MATE's `mate-session`. The login screen starts it, it starts the
session's programs, and the session lasts as long as it runs: when it ends, the login screen comes back.

While it is being tried it has its own choice at the login screen, **gsh desktop (desksession)**; **gsh desktop**
stays on mate-session (see [Installation](Installation#two-desktops-at-login)).

```
desksession          run the session (the login screen starts it)
desksession --help
```

## The start

It starts the programs in mate-session's phases, one after the other:

| Phase | What starts | Waits |
|---|---|---|
| Initialization | the keyring, accessibility | for those that say they register, at most 10 s |
| WindowManager | the window manager ([deskwm](deskwm), through `deskwmstart`) | until it has registered, at most 10 s |
| Panel | (MATE's panel, in the MATE session only) | |
| Desktop | the file manager (caja, without its desktop) | until it has registered, at most 10 s |
| Application | everything else: ours, blueman, the polkit password agent, mintupdate... | |

The programs are:

- the **autostart entries** that apply: `~/.config/autostart` first, then each `$XDG_CONFIG_DIRS/autostart`
  (`/etc/xdg/autostart`); of two with the same name the first is used. Left out, each with its reason in the log:
  `Hidden=true`, turned off in *Startup Applications*, `OnlyShowIn`/`NotShowIn` for another desktop (this one is
  named by `XDG_CURRENT_DESKTOP`, MATE), `TryExec` not installed, an `AutostartCondition` that does not hold
  (`GSettings schema key`, `if-exists`, `unless-exists`);
- the **required components**, `Session/Required` in `~/.gshdesktop/config/desksession.conf`
  (`gsh-window-manager.desktop,gsh-file-manager.desktop`), found in the applications folders.

Each runs in your home folder with `DESKTOP_AUTOSTART_ID`, so it can register. An entry's delay
(`X-MATE-Autostart-Delay`) starts it that much later. One marked `X-MATE-AutoRestart` is started again when it ends,
at most 3 times a minute; not when it ended well within 5 seconds of its start (`deskchoose` for the other session).

At a login here everything is up within about 5 seconds.

## On D-Bus

It is `org.gnome.SessionManager` on the session bus, as mate-session is, so programs written for MATE or GNOME work
with it:

| Method | Used by |
|---|---|
| RegisterClient | the window manager, caja, the polkit agent, accessibility: they are then asked at the end |
| Inhibit, Uninhibit, IsInhibited | programs holding the logout or the idle back (mintupdate while it checks, a video player); [deskscreen](deskscreen) asks before it starts |
| Setenv | the keyring passes `SSH_AUTH_SOCK` to the programs started after it |
| Logout, RequestShutdown, RequestReboot | the [applications menu](deskmenu)'s Log Out, Restart and Shut Down |
| Logout (mode 0), Shutdown, Reboot | `mate-session-save --logout-dialog`, the logout key: deskmenu's Power box asks first |

A program that leaves the bus loses its registration and its inhibitors.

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
