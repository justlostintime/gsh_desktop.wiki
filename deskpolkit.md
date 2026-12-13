# deskpolkit, the password box

The password box of the gsh desktop, in place of MATE's (`polkit-mate-authentication-agent-1`). When a program needs
the administrator for one action, polkit asks the session's **authentication agent** to check that someone allowed
is at the keyboard. That agent is deskpolkit.

What asks for it here, for example:

- installing updates (Update Manager, Software Manager), Synaptic, Timeshift, GParted, anything run with `pkexec`;
- adding or changing a printer;
- mounting an internal disk, formatting one in Disks;
- a system-wide network connection, the date and time, some Bluetooth and power actions.

```
deskpolkit [segment]                run it, as the agent of this login session (started at login)
deskpolkit -q [segment]             stop it
deskpolkit --process PID [segment]  the agent of that one process only: for tests, the session keeps its own
```

## The box

A dark box (it follows the [colour mode](Colour-Mode)), as tall as what it shows, centred on the screen the pointer
is on:

- polkit's message, such as *Authentication is needed to run `/usr/sbin/synaptic' as the super user*;
- the program asking and the action's name;
- **As**: who may answer. Usually you; when the system has several administrators, a choice, you first;
- the password field; Enter or **Authenticate** sends it, Escape or **Cancel** refuses.

A wrong password says *That did not work. Try again.* and asks again. When the program asking ends (or polkit
withdraws the request), the box closes by itself. Several requests at once are shown one after the other.

## How it works

1. At login it registers with polkit (on the system bus) as the agent of your session.
2. polkit calls it with the message, the details, who may answer, and a cookie naming the request.
3. deskpolkit runs polkit's own helper, `polkit-agent-helper-1` (setuid root), for the chosen user and gives it the
   cookie. The helper asks PAM; PAM's question ("Password:") comes back and is shown by the field.
4. The password goes to the helper through a pipe, and the field is cleared. The helper checks it and tells polkit
   itself; deskpolkit only hears SUCCESS or FAILURE, and answers polkit's call.

deskpolkit never checks a password, never writes it to the log and does not keep it.

Its system-bus connection is libdbus-1 by Extern, not gb.dbus: polkit waits while the box is open, and gb.dbus can
answer a call only inside its handler; it also serves objects on the system bus only after taking a bus name,
which users may not. When polkit restarts, deskpolkit registers again. An error in the box refuses that request
and the agent goes on.

## Starting and stopping

It starts at login in the gsh desktop (`gsh-deskpolkit.desktop`, after 1 s); MATE's agent starts in the MATE session
only (see [Installation](Installation#two-desktops-at-login)). [deskd](deskd)'s keeper starts it again if it crashes:
without an agent, programs needing the administrator are simply refused.

Only one agent per session: when another one has it, deskpolkit says so in its log and ends.

## Log

`~/.gshdesktop/deskpolkit.log`: registering, each request (action, program, who may answer), and how it ended
(allowed as whom, refused, withdrawn by polkit). Never the password.
