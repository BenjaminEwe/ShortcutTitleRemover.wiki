### Remove shortcut name
Copy an invisible character like this one: ```ㅤ ```

Start renaming shortcuts one by one with an increasing amount of invisible characters

### Remove the shortcut arrow
1. Download a blank .ico file ([Like this one](Images/Blank.ico)) and place it somewhere it can stay permanently

2. Go to the registry key ``HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\``

3. Make a new key under that called "Shell Icons"

4. In that key, make a new string with the name "29". Set the value to the location for the image. 

5. Log out an in again or restart computer (or restart explorer.exe)

![Example](Images/ManualArrowChange.png)

### Remove the name of the recycling bin
Right-click the recycling bin, rename, press space, done

### Remove the recycling bin
1. Open settings>Themes (or open ``ms-settings:themes`` in your browser)

2. Press "Desktop Icon Settings"

3. Uncheck Recycle Bin