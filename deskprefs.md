# deskprefs, the gsh Settings window

The gsh desktop's own settings, in one window: a list of pages on the left, the page picked on the right. Each
change takes effect at once; there is no Apply. Opened from **gsh Settings** in the menu, or:

```
deskprefs [segment]     the window (a second start brings the open one forward)
```

It is dark by default and follows the [colour mode](Colour-Mode).

## Drives

What happens when a USB stick, SD card or external disk is plugged in. Every partition on the drive that can be
mounted is mounted, each announced by a notification with Open and Eject; eject the drive there before you pull it
out.

```
[x] Mount drives when they are plugged in
      [ ] Open them in the default file manager
[x] Mount the drives already plugged in at login
      [ ] Open them in the default file manager
```

Each Open is shown only while the setting above it is on. The settings are the [automount
plugin](desksettings#automount)'s, in `~/.gshdesktop/config/desksettings.conf`, section `[automount]`.

## Plans

More pages, one at a time: appearance (colour mode, theme, fonts, background), mouse and touchpad, keyboard,
shortcuts, sound, power keys and the lock, the programs started at login, default programs, logging. Settings that
MATE's tools also change stay in MATE's settings store, shared by the two desktops; the gsh desktop's own are in
`~/.gshdesktop/config`.
