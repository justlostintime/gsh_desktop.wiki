# Event handlers

When something happens on the desktop, [deskd](deskd) runs `~/.gshdesktop/handlers/<event>` and then `~/.gshdesktop/handlers/any`, when
they exist and are executable. It does not wait for them: a slow handler does not hold up the desktop.

| Event | Arguments |
|---|---|
| `window_opened`, `window_closed`, `window_activated`, `window_title`, `window_state` | the window id, the title |
| `workspace_changed`, `workspaces_changed` | the workspace number (from 0), or how many there are |
| `theme_changed` | `dark` or `light`, the GTK theme |
| `any` | the event name first, then that event's arguments |

The environment of a handler has `DESK_EVENT`, `DESK_WINDOW`, `DESK_TITLE`, `DESK_WORKSPACE` and `DESK_THEME`.

A handler can be any program. Two examples:

```
#!/bin/sh
# ~/.gshdesktop/handlers/window_opened: log every new window
echo "$(date +%T) opened $1 $2" >> ~/desk-windows.log
```

```
#!/usr/bin/env -S gsh -u --
' ~/.gshdesktop/handlers/workspace_changed: show the title of the active window on the new workspace
Class Shm
Class ShmMem
Use "westwood.shmmem:2.4"

Public Sub Main()
  If Not Exist("/dev/shm/" & User.Name & "desk_Data") Then Return
  Shm.Begin(User.Name & "desk", 0, 0, "", True)
  Print "workspace "; Args[1]; ": "; Shm["deskactivetitle"]
  Shm.End(False)
End
```

Make them executable: `chmod +x ~/.gshdesktop/handlers/window_opened`.
