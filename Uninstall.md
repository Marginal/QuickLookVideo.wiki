* Run the Terminal app (found in Applications → Utilities).
* Copy the following and paste into the Terminal app:
   ```
   rm -rf "~/Library/Application Support/QLVideo" "~/Library/QuickLook/Video.qlgenerator" "~/Library/Spotlight/Video.mdimporter"; sudo rm -rf "/Library/Application Support/QLVideo" "/Library/QuickLook/Video.qlgenerator" "/Library/Spotlight/Video.mdimporter"
   ```
* Press Enter.
* Type your password and press Enter.

Alternatively, if you installed via [Homebrew](http://brew.sh/), uninstall with:
   ```
   brew remove --cask qlvideo
   ```