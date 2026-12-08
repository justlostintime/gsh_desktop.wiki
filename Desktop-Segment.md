# The desktop segment

The parts of the gsh desktop share their state through a shared memory segment of their own, `<user>desk`, made
with the shmmem library (`westwood.shmmem`). It is separate from gsh's own variables, and has its own image file,
`~/.gshdesktop/<user>desk.image`:

- [deskd](deskd) makes the segment when it starts (8 MB, 2000 variables) and loads the image into it.
- When deskd ends, it frees its own variables and saves the image. What other programs keep in the segment, such as
  `deskmode` (the [colour mode](Colour-Mode)), lasts until the next login.
- The last program to leave removes the segment.

## Writing a desktop program

A desktop program is a Gambas script with a `Main`, started by gsh:

```
#!/usr/bin/env -S gsh -u --
Class Shm
Class ShmMem
Use "westwood.shmmem:2.4"

Public Sub Main()
  If Not Exist("/dev/shm/" & User.Name & "desk_Data") Then Return   ' deskd is not running
  Shm.Begin(User.Name & "desk", 0, 0, "", True)                       ' attach only
  Print Shm["deskactivetitle"], Shm["desktheme"]
  Shm.End(False)
End
```

Things to know:

- **Check that the segment exists before attaching.** Attaching to a missing segment crashes the Gambas JIT
  instead of raising an error that `Try` can catch.
- **Each read returns a copy.** `Shm["deskwindows"]` gives a new Collection each time: read it once into a variable
  and use that.
- **Use `gsh -u`.** `gsh -u` runs a Gambas program and opens no gsh segment. `gsh -S` is for gsh command-line
  scripts: it gives them a private copy of gsh's own variables, not the desktop segment.
- **Notifications.** `Shm.Notify(name, object, "Method")` calls `Method(Name As String, Value As Variant, TimedOut
  As Boolean)` of the object when the variable changes; this is how [desklist](desklist) follows deskd without
  polling. The object can be a class written in the same script:

  ```
  ClassRef Shm          ' ClassRef, not Class: a script with a Class ... End Class block
  ClassRef ShmMem       ' reads a plain "Class X" line as the start of another class
  ...
  Class Watcher
    Public Sub Changed(Name As String, Value As Variant, TimedOut As Boolean)
      Print Name; " changed"
    End
  End Class
  ```

- Writing is as simple: `Shm["myvalue"] = 42`. Pick names that do not start with `desk`; those are deskd's and
  desklist's.
- **Arrays come back as `ShmArray`.** An array stored in the segment (such as `desklaunchpinned`) reads back as a
  `ShmArray`: count and items as stored, but not the methods of `String[]` such as `Join`. Loop over it.
- In a script with a `Class ... End Class` block, write `ClassRef Shm` and `ClassRef ShmMem`, with no comment on
  those lines.
- **Settings** a program keeps go in its own file, see [Settings](Settings); what other programs may use goes into
  the segment as well.
