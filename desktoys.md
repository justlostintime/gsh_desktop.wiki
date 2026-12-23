# desktoys, the desktop toys

Small things that live on your desktop: just above its icons and below every window, on every workspace, and still
there with Show Desktop. None is installed at first.

**Install** them on the **Desktop Toys** page of [gsh Settings](deskprefs) (Settings at the bottom of the
[applications menu](deskmenu)): each toy has Install, then Settings and Remove. Drag a toy to move it: its place is
kept. A right click on it has **Settings** and **Remove**. They follow the desktop's [colour mode](Colour-Mode), or
are always dark or light if you like, and most can be made as see-through as you want.

| Toy | |
|---|---|
| **Clock** | hands or digits, seconds, the date, 12 or 24 hours |
| **Shrimp** | the logo's shrimp swims along the bottom or all over the desktop, blows bubbles and shoots away backwards from the pointer. With several screens it can swim across them all (a setting, off at first). After three flights it is tired for five seconds: then you can catch it. Bubble noises, if you turn them on |
| **System monitor** | dials for the processor, memory, network and disks |
| **Temperatures and drives** | [below](#temperatures-and-drives) |
| **Network info** | a dial for each connection: its name, address, router, speed, data in and out; with Wi-Fi the ring is the signal |
| **Calendar** | the month with today marked, just its text or on a round plate; arrows show other months |
| **Music player** | [below](#music-player) |
| **Weather** | [below](#weather) |
| **Sticky notes** | [below](#sticky-notes) |
| **Gambas farm** | [below](#gambas-farm) |

## Music player

It finds and plays your music by itself; no other player is needed.

- **Find Music**: click the magnifying glass on the dial (or anywhere on it while there is no music) and type a part of
  a song, an artist or an album. Accents do not matter: "cafe" finds "Café".
- Click a **song**: it plays, then the rest of its album. Click an **album** or an **artist**: all of it plays.
- **Shuffle** plays what is found in random order, or all your songs when nothing is typed.
- **Folders...** has the folders it looks in, with the folders inside them: your Music folder at first, and as many
  more as you add. A folder on a network drive that is off keeps its songs in the list.
- On the dial: the title, below it the artist and the title by turns, the time, previous, play or pause, next. The ring
  is how far the song is; a click on it goes there. The keyboard's **media keys** work.
- The album's **cover** is behind it when there is one in the song's file, or a picture named cover, folder, front or
  album beside it. Nothing is fetched from the Internet.

It plays MP3, M4A, FLAC, Ogg, Opus, WAV and what else GStreamer can. The list of songs is kept in
`~/.cache/gsh-desktop/music-index`: the first time reads every song (a few minutes for thousands on a network drive;
leave Find Music open), later only new and changed ones. No song is ever changed.

It also shows and steers the other players (Rhythmbox, Celluloid, VLC, Spotify, Firefox...: all with the desktop's
media controls, MPRIS). Only one plays at a time: a song from here pauses the other, and the other way round.

## Sticky notes

Click the pad for a new note, click a note to write on it, press Escape or click anywhere else when done. Drag a note to
move it, drag its folded corner to change its size. A note left empty goes away.

| You write | It shows |
|---|---|
| `# Shopping` | a title |
| `## Later` | a smaller title |
| `**Call Bob**` | **Call Bob** |

A right click on a note has its colour, **Print...**, **Email...** (a new message in your mail program with the note in
it; it is sent only when you send it), Help and **Delete Note** (to the Trash). The notes are text files in
`~/.gshdesktop/notes`; they stay when the toy is removed.

## Temperatures and drives

A dial for the processor and one for the graphics card, when they tell their temperature. A dial for each drive: the
outer ring is how full it is, the inner one how hot, if the drive tells (an NVMe SSD does; a SATA disk needs the
kernel's module `drivetemp`). Orange when it gets hot or full, red when it is too much. Network drives are not shown;
others can be left out by name. Celsius or Fahrenheit. A graphics card with NVIDIA's own driver is not shown.

## Weather

Type a town in its settings; for one of several towns of the same name add the state or country (`Paris, Texas`). A
click on the dial shows the next four days. The data is by [Open-Meteo.com](https://open-meteo.com/) (CC BY 4.0, free,
no account), asked every half hour. Nothing is asked before you type a town; then the service learns your computer's
address and the town, nothing else.

## Gambas farm

Programs from the [Gambas software farm](https://gambasfarm.org). The dial shows the newest one; its ring turns pink,
with a number, when programs you installed have a newer version (asked every 6 hours, or not at all: a setting). Click
it to open the farm:

- **Search** by a program's name or description, its maker's name, or the maker's user name on the farm. The farm itself
  cannot search for user names, so the first such search may take two or three minutes; what it learns is kept.
- **Kinds** at the left: Installed, Games, Utilities and so on. **My Programs** has those you published: by the maker's
  name in the Gambas editor's settings, or by your user name when you are logged in. It is there when one of them is known.
- The list shows how often each program was **downloaded**: this version / all versions together.
- Click a program to read about it. **Install** gets its source, checks it against the farm's checksum, compiles it here
  and puts it in the applications menu; no administrator is needed. Then there are **Run**, **Remove** and, for a newer
  version, **Update**. **Download** only puts the source in your Downloads folder.
- **Log In...** is only needed to vote and to find your own programs. The password is kept in the desktop's keyring if
  you want, never in a file. The window's title shows who is logged in. Accounts are made, and programs published, in the Gambas editor.

Anybody can publish on the farm and nobody checks the programs: install what you trust. When a program does not compile
or needs a part of Gambas that is not installed, nothing is changed and the toy says why. Old ones that need Qt 4 cannot
be installed.

The folders are those of the Gambas editor's own farm window (`~/.local/share/gambas3`): what one installs the other
knows. If you changed a program's source there, Update and Remove put it in the Trash.

## How it works

```
desktoys [segment]              run it (its startup entry does this at login)
desktoys -q [segment]           stop it
desktoys -r [segment]           start it again: every toy afresh (after an edit)
desktoys -l [segment]           the toys there are, and which are installed
desktoys --check NAME...        compile toys and print their errors
```

Each toy is a process of its own, so none can stop another. desktoys starts them and watches them: one that crashes or
hangs is started again, and left out after 4 times in 2 minutes; [deskd](deskd) keeps desktoys itself running. With no
toy installed it does not run. Problems are in `~/.gshdesktop/desktoys.log`, the settings in
`~/.gshdesktop/config/desktoys.conf`. The see-through parts need the compositor (picom).

## Your own toy

A toy is one gsh script whose file name ends in `-toy`. To add your own, save it as `~/.gshdesktop/toys/<name>-toy`,
open the Desktop Toys page in Settings and click Install. The easiest start is a copy of `clock-toy` under a new name.

### Where toys are found

There is no built-in list: these folders are searched for files ending in `-toy`, in this order:

1. `~/.gshdesktop/toys`: your own toys, or your changed copies
2. `share/desktoys` next to the program, when it is run from the source folder
3. `~/.local/share/gsh-desktop/desktoys`
4. `/usr/share/gsh-desktop/desktoys`: the ones from the package

If two folders have a toy with the same name, the first one found is used. So you can copy `clock-toy` into your own
folder and change it, and an upgrade does not overwrite your version.

### What the Settings page shows

The page reads the comments at the top of the file, without running the toy. The toy's name comes from its file name
(`system-monitor-toy` is shown as System monitor), the first line describes it, and each `toy-option:` line is a
setting. From the clock:

```
'' clock: a clock with hands or digits, with the date if you like.
' toy-option: Size | number | 200 | Width | 100, 600, pixels
' toy-option: Seconds | tick | yes | Show the seconds
```

That makes a number box for the width and a tick box for the seconds.
A tick line that ends in `| screens` is shown only when there are several screens.

### Which toys run

A file in one of the folders only puts the toy in the list. Install adds its name to `Toys/Installed` in
`~/.gshdesktop/config/desktoys.conf`, and `desktoys` starts one process for each name there. Remove takes the name out
again and leaves the file alone.

### A small toy

```
'' hello: says hello.
' toy-option: Size | number | 160 | Width | 80, 400, pixels

Use "gb.gtk3"

Private $hHost As Object

Public Sub Start(hHost As Object)
  $hHost = hHost
  Changed()
End

Public Sub Changed()
  $hHost.Resize($hHost.Setting("Size"), 60)
  $hHost.Redraw()
End

Public Sub Draw(iW As Integer, iH As Integer)
  Paint.Background = Color.White
  Paint.DrawText("Hello", 0, 0, iW, iH, Align.Center)
End
```

All a toy can do and ask for is in the header of `desktoys`.
