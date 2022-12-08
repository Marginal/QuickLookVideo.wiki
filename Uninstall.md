Uninstalling version 2.xx
-------------------------
Drag the **QuickLook Video** app to the Trash.

Alternatively, if you installed using [Homebrew](http://brew.sh/), uninstall with:
   ```
   brew remove --cask qlvideo
   ```

Uninstalling version v1.xx
--------------------------
Older versions of QuickLook Video were installed and uninstalled in a different way. To uninstall, copy the following and paste into the Terminal app, press Enter, and enter your password:
```
rm -rf ~/Library/Application\ Support/QLVideo ~/Library/QuickLook/Video.qlgenerator ~/Library/Spotlight/Video.mdimporter
sudo rm -rf /Library/Application\ Support/QLVideo /Library/QuickLook/Video.qlgenerator /Library/Spotlight/Video.mdimporter
```
Alternatively, if you installed using [Homebrew](http://brew.sh/), uninstall with:
   ```
   brew remove --cask qlvideo
   ```
