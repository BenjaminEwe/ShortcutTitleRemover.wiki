# Shortcut renaming
The script works by renaming all shortcut files (.url and .lnk) on the desktops chosen to spaces. This in effect makes it seem like they do not have a name.

[A backup is made](https://github.com/BenjaminEwe/ShortcutTitleRemover/wiki/Manual-Restore#icon-names--shortcuts) of all files before modifying them to make it easier to undo.

# Shortcut arrow
The shortcut arrow is made blank by setting a registry value pointing to a blank .ico file, that windows will use instead of the default shortcut arrow.

Many guides recommend setting the shortcut icon to ```%windir%\System32\shell32.dll,-50```
While this often works largely fine it can cause the iconcache.db to corrupt. This can lead to the shortcut arrow being replaced by a giant black box, or shortcuts losing their icons instead becoming blank files. Setting it to a custom blank icon seems to be more stable.

![Corrupted File](https://github.com/BenjaminEwe/ShortcutTitleRemover/blob/main/Images/corrupted.png)

# Recycle bin
Both the rename and remove functionality work by setting different registry keys.