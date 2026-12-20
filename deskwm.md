# deskwm, the window manager

The window manager of the gsh desktop, in place of MATE's marco: it frames the windows, moves and sizes them, and
keeps track of which is in front. Written in Gambas over Xlib, Xft and Xrandr.

```
deskwm [--replace] [segment]   run it; --replace takes over from the window manager running now
deskwm -q [segment]            stop it: every window is given back as it is
```

In the **gsh desktop** session [desksession](desksession) starts it at login as the session's window manager; in
the **MATE** session marco does. See [Installation](Installation#two-desktops-at-login).

## Windows

- A title bar with the title, and minimize, maximize and close; borders to size the window by.
- Drag the title bar to move, the borders and corners to size; Alt+drag anywhere in a window moves it, Alt+right drag
  sizes it (MATE's mouse modifier setting). A click focuses and raises; a double click on the title does what MATE's setting says (maximize, as set here).
- Dialogs stay above their window, the [panel](deskpanel) on top, the [desktop](deskicons) at the bottom.
- A new window opens where the program asked (a dialog too), else centred over the window it belongs to (a dialog),
  else in the middle of the screen with the pointer.
- Minimized windows, and windows on another workspace, are unmapped as ICCCM says; a restore shows the window first and
  then tells it it is no longer minimized, as marco does (Qt programs, Gambas Qt programs among them, follow that order).
- A panel counts as the screen's edge: dragging a window to a top panel makes it full screen as soon as the pointer
  reaches the panel, a left or right panel gives that half. A dragged window may go under a panel but never out of
  reach: its title bar stays below a top panel and above a bottom one, and at least 64 pixels stay out from under a
  left or right panel; edges with no panel stay open, so windows move freely between screens.
- Maximized windows keep clear of the panel's strip. Any number of screens, followed as they are plugged in or out.
- Programs that draw their own title bar (GTK headerbars) move and size through the standard hints.
- The title bar's look is the window theme's (below).

## The window theme

The title bars look the way the window theme says: the theme marco is set to (`org.mate.Marco.general theme`, the
**Window frames** choice on the [gsh Settings](deskprefs) window's Appearance page). A change is followed at once:
every frame is drawn again.

- **Colours:** the title bar's and the title's colours for active and inactive windows, and the line along the top,
  from the theme's GTK colours (`wm_bg`, `wm_bg_unfocused`, `wm_title`, `wm_unfocused_title`, `wm_highlight` in its
  `gtk-3.0/gtk.css`), the colours marco's themes use.
- **Buttons:** the pictures the theme's `metacity-1` file draws for close, maximize (unmaximize on a maximized window)
  and minimize: for active and inactive windows, normal, under the pointer and pressed. A theme whose buttons are
  drawn otherwise (lines, coloured pictures) gives its `xfwm4` pictures instead (`close-active.png`...,
  `maximize-toggled-*` for a maximized window). The buttons are as wide as the pictures and a small margin.
- **Title:** centred when the theme centres it (metacity's title position, or xfwm4's `title_alignment`), else at
  the left; cut with an ellipsis before the buttons.
- What a theme does not give is the desktop's own: the [colour mode](Colour-Mode)'s colours, buttons drawn as lines
  with a coloured box under the pointer.

Rounded corners, gradients and pictures across the title bar are not drawn: the title bar is one colour.

## Snapping to the screen's edges

Drag a window by its title bar until the pointer touches an edge of the screen (where the [panel](deskpanel) is, the
panel counts as the edge: touching the panel is enough):

| Edge | Let go there |
|---|---|
| **top** | maximized on that screen |
| **left** | the left half of that screen |
| **right** | the right half of that screen |

While the pointer is at the edge an outline in the highlight colour shows where the window will go; move away from
the edge and it goes. Drag a maximized or snapped window away again and it gets its own size back, under the
pointer. A plain click on its title leaves it as it is. Escape during a drag puts the window back where it was.

## Keys

The keys are marco's own settings (`org.mate.Marco` global and window keybindings, the commands, the mouse
modifier), so MATE's *Keyboard Shortcuts* window changes them for both desktops; a change takes effect at once.

| Key (MATE's defaults) | Does |
|---|---|
| **Alt+Tab** | the window switcher: the windows with their icons, the last used first; Tab on, Shift+Tab or the arrows back, letting go of Alt switches, Escape cancels |
| **Alt+Space**, or a right click on the title bar | the window menu: only what applies, each with its key |
| **Alt+F4** | close |
| **Alt+F7**, **Alt+F8** | move, size by the arrows (Ctrl: one pixel); Enter or a click ends, Escape puts it back |
| **Alt+F9**, **Alt+F10** | minimize, maximize |
| **Ctrl+Alt+arrows** | another workspace |
| **Alt+F1**, **Alt+F2** | the [applications menu](deskmenu), the [launcher](desklaunch) |
| **Ctrl+Alt+Tab**, **Ctrl+Alt+Escape** | the keyboard to the panel, then the desktop, and round again |

and the rest of marco's list: fullscreen, always on top, on every workspace, to a workspace by number or way, to a
side, corner, the middle or another screen, tiling, raise and lower, show desktop, the terminal, screenshots, the
run-command keys. Not done: shading, renaming a workspace.

## In the session

Started by the session manager ([desksession](desksession), or mate-session) as its window manager, deskwm registers
with it over D-Bus, so the rest of the session starts at once (without it mate-session waited 30 seconds), and it
lets logging out go on.

A window that becomes a dock or the desktop after it was shown (the panel shows its window, then sets its type and
the strip it keeps) is let go and taken again as one: on every workspace, above the others, its strip kept clear.

`deskwm --replace` takes over from whichever window manager runs (marco, or another deskwm after an update): the old
one gives every window back and ends, and the new one frames them, with no gap.

## Log

`~/.gshdesktop/deskwm.log`: the start, the screens, every window taken and let go, every key used, and errors with
the event, window and key that caused them. After an error the keyboard and pointer are always let go.
