MBMP can be controlled by your keyboard in a manner similar to MPlayer and derivatives.  In fact the default keybinds match the MPlayer ones where they could. While running the program a popup "cheatsheet" of your current keybinds is available.  As shipped there are two keys which may be used to toggle the cheatsheet: **F1** or **?**.

The file to define key binds is located in the user's home directory.  This file is meant to be edited and by doing so you may change any keybind.  The file is heavily commented describing the layout and what each entry means. The keybind file is located at:

    ~/.config/mbmp/mbmp.keys

If for some reason the mbmp.keys file becomes corrupt, or you wish to revert back to the "as shipped" key binds, just delete the file and it will be regenerated first time you run MBMP again.

### Special Handling for Shifted Keys
The key accelerators are based on the QKeySequence class.  This may be a slight bit different from keybinding in other programs you might be familiar with.  Major differences are that for standard letter keys there is no case.  With a QKeySequence 'A' is the same as 'a'.

The other difference comes in with shifted characters.  If you want a character that is only available by using the _Shift_ key you need to specify that with the QKeySequence.  For instance the QKeySequence for **?** would be **Shift+?**.  We find this inconvienent so we have provided special handling for these shifted characters. The config file contains this line at the end:

    shifted_keys = ~!@$%^&*()_+{}|:<>?"

This line should be used to list all characters on your local keyboard that are only avalilable by using the _Shift_ key.  Then in the keybind area just list the character you want.  In the default file a good example is the **?** key used to toggle the cheatsheet.  The list of shifted keys as shipped is based on a standard US keyboard.     

