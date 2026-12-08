# desklist, the window list

The window list shows your windows grouped by workspace, with the active window highlighted and minimized ones
dimmed. It is dark by default, whatever your MATE theme is (see [Colour mode](Colour-Mode)). It does not start at login:
the [panel](deskpanel) has its actions, and its window list button opens it. Starting `desklist` again (or the
button) brings the running list to the front instead of opening a second one.

```
desklist [segment]                          open the window list
desklist -m dark|light|system [segment]     set the colour mode and end
```

## Using it

- **Click** a window: bring it to the front, restoring it when it is minimized. Enter or a double click do the same.
- **Right click** a window: its menu, showing only what can be done:
  - *Bring to front*
  - *Minimize* or *Restore*, *Maximize* or *Unmaximize*, whichever applies
  - *Move to workspace*: the other workspaces
  - *Close*: as its close button does
  - *Colours*: Dark, Light, System
- **Right click** a workspace heading: only *Colours*.

The list follows the desktop as [deskd](deskd) publishes it: it changes when windows open, close, change title or
move. When deskd is not running, the list says so and waits for it.

`DESKLIST_DEBUG=1 desklist` prints what the menu does, for finding problems.
