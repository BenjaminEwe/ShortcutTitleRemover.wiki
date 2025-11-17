# Icon names / Shortcuts
Before renaming any shortcuts the script will make a backup of the shortcuts with their original names.
- Shortcuts on the user desktop are backed up to ``C:\Users\<username>\.DesktopBackup`` (Hidden folder)
- Shortcuts on the public desktop are backed up to ``C:\Users\Public\.DesktopBackup`` (Hidden folder)

# Restoring shortcut arrow
Delete the registry item (folder) ``Computer\HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\Shell Icons``
<img width="760" height="287" alt="image" src="https://github.com/user-attachments/assets/de66453c-9a6b-44c0-9e83-fdc6b03c1b8d" />


# Recycle bin
## Restoring name
You can just rename it manually to the desired name, or get the default name by:

1. Delete the registry key called ``(Default)`` under ``Computer\HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Explorer\CLSID\{645FF040-5081-101B-9F08-00AA002F954E}``
<img width="620" height="179" alt="image" src="https://github.com/user-attachments/assets/85bfe706-3e65-4837-adf3-24ceeee2c8a2" />

2. Either refresh your desktop, restart explorer.exe, or restart your computer
<img width="189" height="103" alt="image" src="https://github.com/user-attachments/assets/9979bcd7-ca1b-49e9-87e9-1ba58105a51b" />

Recycle bin should now have its default name again

## Restoring the recycle bin icon
1. Delete the registry item (folder) ``Computer\HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Policies\NonEnum``
<img width="642" height="296" alt="image" src="https://github.com/user-attachments/assets/9f2756cb-9acb-42c2-b90f-e7011382999a" />

2. Restart explorer.exe or restart the computer

# Cleanup
The script creates the following files:

**When removing shortcut arrow**

A folder ``C:\ProgramData\ShortcutHider`` with a single transparent .ico file ``BlankIconForHidingShortcutArrow``

A registry key ``HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\Shell Icons``

**When renaming icons**

A folder ``C:\Users\<username>\.DesktopBackup`` when renaming current user icons and a folder ``C:\Users\Public\.DesktopBackup`` when renaming *all* icons.