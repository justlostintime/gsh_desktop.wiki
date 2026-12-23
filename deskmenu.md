# deskmenu, the applications menu

The applications menu of the gsh desktop, opened by the gsh logo on the [panel](deskpanel). A dark window with a
search box, MATE's categories and the session buttons; the category under the pointer opens its programs in a
second window beside it.

```
deskmenu --hidden [segment]   start it in the background (at login, 5 seconds after the session)
deskmenu [segment]            open it at the pointer, or close it when it is open
deskmenu --at x,y,w,h,side    open it beside a button on a panel at that side (top, bottom, left, right)
deskmenu --settings           the gsh Settings window's Menu page
deskmenu --power              the Power box, as the power button opens it
deskmenu -q [segment]         stop it
```

It is a program of its own, not a menu inside the panel, for two reasons. A Gambas `Menu` item cannot tell a right
click from a left one (gb.gtk3 raises its Click after the menu has closed, without the button), so a right click on
a program started it; the menu's own windows can. And it waits in the background: it opens at once, and when it
fails the panel and its tray icons are not taken with it.

## Using it

| You do | It does |
|---|---|
| click the gsh logo | opens the menu beside the logo (above it on a bottom panel, under it on a top one, beside it at a side); a second click closes it |
| rest the pointer on a category | opens its programs in the window beside the menu (after 180 ms, so crossing a row on the way does not) |
| click a category | opens it at once |
| click a program | starts it, in your home folder |
| right click a program | *Start*, *Add to Desktop*, *Pin to Panel* (or *Unpin from Panel*), *Edit Menu Entry…* |
| type | searches (below) |
| Up, Down | choose a category, or a program once in the programs |
| Right, Left | into a category's programs, and back |
| Enter | starts the chosen program, or goes into the chosen category |
| Escape | clears the search; with nothing typed, closes the menu |
| click anywhere else | closes the menu |
| **Desktop Software** (above Settings) | the [optional apps](Optional-Apps#desktop-software), to install or remove; it says how many have an update |
| **Settings** (above the session buttons) | the [gsh Settings](deskprefs) window |
| right click the gsh logo | its Menu page (below) |

The programs window opens level with the menu's top and is as tall as the menu; a longer list scrolls. The menu is
at least 560 pixels tall (a setting), so a long category has room.

- **Add to Desktop** copies the program's launcher into your Desktop folder; the [desktop](deskicons) shows it
  at once.
- **Pin to Panel** asks the [launcher](desklaunch), which keeps the pins (`desklaunch --pin <id>`); the panel shows
  the new button at once.
- **Edit Menu Entry…** opens MATE's launcher editor (name, command, icon, comment). A program's entry from the
  system (`/usr/share/applications`) is copied to `~/.local/share/applications` first and the copy is edited: your
  copy then takes the system one's place in the menu, and the system file is never changed. The menu shows the
  change the next time it opens.

## Categories and programs

**All Programs** first, then MATE's categories: Accessories, Education, Games, Graphics, Internet, Office,
Programming, Science, Sound & Video, System Tools, Universal Access, Preferences, Other. A category shows only when
it has programs; each is sorted by name, with the program's icon.

The programs are those MATE's menu shows: the `.desktop` files in `~/.local/share/applications` and the
`applications` folder of every `$XDG_DATA_DIRS` folder (your own file of a program wins), less the hidden ones
(`NoDisplay`, `Hidden`, not for MATE by `OnlyShowIn`/`NotShowIn`, a missing `TryExec`, screensavers). A program is in
every category it names (`Categories`), as in MATE: Accessories leaves system, settings and accessibility programs to
their own menus, Preferences leaves system ones to System Tools, Other has what no menu took. The programs are read
again only when an applications folder changes.

## Search

Type a regular expression (PCRE, case ignored) in the box at the top: the programs window shows the programs whose
name, generic name, description, keywords, command or desktop id match it, sorted by name. For example `^g` (names
starting with g), `vnc|remote`, `edit.*text`. While an expression is not complete yet (`(abc`, `[a-`) the list is
empty.

## Lock, log out, shut down

Along the bottom: your login name, then a button for each session action this system allows (logind's
`CanSuspend`, `CanReboot`, `CanPowerOff`). Each button's tooltip names what it acts on, your login name or the
computer's:

| Button | Does |
|---|---|
| **Lock the Screen** | `deskscreen --lock`, the [screensaver](deskscreen)'s lock (else `mate-screensaver-command -l`, else `xdg-screensaver lock`) |
| **Switch to Another User** | `dm-tool switch-to-greeter`: the login screen, your session kept |
| **Log Out brian…** | asks, then MATE's session manager logs out (programs are asked to close first) |
| **Suspend brian-GT-R-PRO…** | asks, then `systemctl suspend`; the [screensaver](deskscreen) locks the screen first (unless turned off there) |
| **Restart brian-GT-R-PRO…**, **Shut Down brian-GT-R-PRO…** | ask, then through the session manager (`RequestReboot`, `RequestShutdown`) |

Without MATE's session manager, log out, restart and shut down go to `loginctl terminate-session` and `systemctl`.

The question is the menu's own box, dark: it names the user and the computer ("Log out brian now?", "Restart
brian-GT-R-PRO now?": on a computer reached remotely you see which one), the go-ahead button (mild green-grey,
Enter) names the action again, Cancel is Esc. Every button there sets its own text colour: gb.gtk3 draws a button's
default text in the theme's selected colour while the pointer is over it, dark on a dark button, which made the
go-ahead button of Gambas's `Message.Question` unreadable.

## The Power box

The computer's power button (through [deskd](deskd)) opens a dark box: "The power button was pressed. What should
brian-GT-R-PRO do?" with **Shut Down**, **Restart**, **Suspend**, **Log Out** and **Cancel**. Nothing happens until
you choose, and the choice is not asked again. Cancel has the focus, so Enter does no harm; Esc cancels too. A
session button left out on the Menu page is left out here too, but Shut Down is always there. Pressing the button
again while the box is open brings the same box to the front.

## Menu Settings

**Settings**, a row with a gear between the categories and the session buttons, opens the
[gsh Settings](deskprefs) window. A right click on the gsh logo (or on the session buttons, or `deskmenu --settings`)
opens its **Menu** page:

- **How the menu looks:** its height (at least) and width, the programs window's width, the icon size (the rows
  follow it), how long the pointer rests on a category before it opens; **Back to the defaults**.
- **Session buttons:** a tick for each, untick one and the menu no longer shows it (e.g. Restart and Shut Down on a
  computer used through remote access). The lock before a suspend is on the Screensaver page.

Each change is saved at once and shows the next time the menu opens (the menu reads its file again at each open).

## Settings

`~/.gshdesktop/config/deskmenu.conf`:

| Key | Default | |
|---|---|---|
| `Menu/Height` | `560` | the menu's height at least, pixels (300 to 2000) |
| `Menu/Width` | `290` | the menu's width, pixels |
| `Menu/ProgramsWidth` | `330` | the programs window's width, pixels |
| `Menu/IconSize` | `22` | the icons in the lists, pixels (16 to 64) |
| `Menu/HoverDelay` | `180` | milliseconds the pointer rests on a category before it opens |
| `Session/Hidden` | `""` | the session buttons left out, with commas: `lock`, `switch`, `logout`, `suspend`, `reboot`, `shutdown` |

## How the panel asks it

The panel's logo writes its place and the panel's side (`x,y,w,h,side`, or `settings` for a right click) to
`$XDG_RUNTIME_DIR/deskmenu-<segment>.request` and sends `SIGUSR1` to the pid in
`$XDG_RUNTIME_DIR/deskmenu-<segment>.pid`. When deskmenu does not run, the panel starts it with the same request.

The colours follow the desktop's [colour mode](Colour-Mode): when the mode changed since the menu last opened, it
starts again with the new colours (in the same process) and opens.
