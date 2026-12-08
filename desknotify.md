# desknotify

The notification pop-ups of the gsh desktop. Programs show notifications through the session D-Bus name
`org.freedesktop.Notifications` (notify-send, libnotify, mail clients, update managers...). desknotify owns that
name and shows each notification as a small dark pop-up in a corner of the primary screen.

```
desknotify [segment]      run it (D-Bus normally does this for you)
desknotify -q [segment]   stop it
```

## How it starts

There is no autostart entry. `install.sh` puts `org.freedesktop.Notifications.service` into
`~/.local/share/dbus-1/services`. D-Bus looks there before the system's folders, so when a program sends the
first notification, D-Bus starts desknotify instead of MATE's `mate-notification-daemon`. The program's
notification waits until desknotify is ready, so none is lost.

Only one program can own the name. If another daemon already has it (for example MATE's, started before the
service file was installed), desknotify says which program has it and ends. Log out and in, or stop the other
daemon, and the next notification starts desknotify.

## The pop-ups

- The program's icon (or the picture the notification names), the summary in bold, and the body. Bold, italic
  and underline in the body are kept; other markup is left out.
- A button for each action the program offers.
- The newest is nearest the corner, the older ones move along. At most 6 are shown; the oldest goes first.
- They follow the desktop's [colour mode](Colour-Mode): dark (the default), light or system.
- They never take the keyboard focus: you keep typing where you were.

| You do | It does |
|---|---|
| left click | runs the notification's default action, if it has one, and closes it |
| click a button | runs that action and closes it |
| right click | closes it |
| pointer over it | holds it open while the pointer stays |

A pop-up closes by itself after its time: the program's, or `Notify/Timeout` when the program leaves it to the
server. A critical notification (urgency 2) has a red edge and stays until you close it. A program can also
replace a notification's text (the same pop-up changes) or close it.

## What programs get back

Spec version 1.2. `GetCapabilities` answers `actions`, `body`, `body-markup`, `icon-static`. The signals
`NotificationClosed` (reason 1 expired, 2 closed by you, 3 closed by the program) and `ActionInvoked` (the
action's key) go out as the specification says.

## Settings

`~/.gshdesktop/config/desknotify.conf`:

| Key | Default | |
|---|---|---|
| `Notify/Timeout` | 6000 | milliseconds a pop-up stays when the program leaves it to the server |
| `Notify/Corner` | `top-right` | `top-right`, `top-left`, `bottom-right` or `bottom-left` of the primary screen |

The primary screen is the one the [panel](deskpanel) is on; the pop-ups stay clear of the panel.

## Try it

```
notify-send "Hello" "A <b>test</b> notification"
notify-send -A open=Open -A later=Later "Test" "Click a button"
notify-send -u critical "Critical" "Stays until clicked"
```
