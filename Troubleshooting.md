Troubleshooting
---------------
* First, please check that you're running the [latest version](https://github.com/Marginal/QLVideo/releases/latest) for your version of macOS, log out of macOS and back in again and see if the problem remains.

Finder doesn't show thumbnails and/or previews for any "non-native" video files
-------------------------------------------------------------------------------
* Re-run the QuickLook Video app. This reminds Finder, QuickLook and Spotlight that the app and its extensions exist in case they have forgotten.
* Under **System Settings** → **General** → **Login Items & Extensions** scroll to near the bottom and you should find **QuickLook Video** listed twice. Press the **ⓘ** button next to each in turn and try unchecking and checking these settings: <img src="https://github.com/Marginal/QLVideo/raw/master/img/prefs-media.jpeg" alt="Media extensions" width="470"/>
* Note: On older versions of macOS the settings are **Video previews** and **Video thumbnails** under **System Settings** → **Privacy & Security** (scroll to the bottom) → **Extensions** → **Quick Look**.
* In the QuickLook Video app press **Refresh**. This tells QuickLook to clear its thumbnail cache and then restarts Finder to make it refresh *its* thumbnail cache.

QuickLook doesn't show previews for some "native" video files
-------------------------------------------------------------
* Unfortunately macOS doesn't allow this app to handle displaying previews of the following "native" file types: `.avi`, `.dv`, `.m4v`, `.mov`, `.mp2`, `.mp4`, `.mts`, `.ts`, `.vob`.

Finder doesn't show metadata for "non-native" video files
---------------------------------------------------------
* If the problematic files reside on an external or remote volume check that you have write access to the volume - see [Change permissions for files, folders or disks on Mac](https://support.apple.com/guide/mac-help/mchlp1203/mac). Once you've granted yourself write access, you'll need to force Spotlight to re-index the files as described below.
* Ensure that you haven't disabled Spotlight indexing using any of the methods discussed [here](https://superuser.com/questions/89556/how-to-disable-creating-spotlight-v100-and-trash-folders-on-external-drive).
* Spotlight can be slow to notice new plugins:
  - Under **System Settings** → **General** → **Login Items & Extensions** scroll to near the bottom and you should find **QuickLook Video** listed twice. Press the **ⓘ** button next to each in turn and try unchecking and checking this setting: <img src="https://github.com/Marginal/QLVideo/raw/master/img/prefs-spotlight.jpeg" alt="Spotlight extension" width="470"/>
  - Note: On older versions of macOS you can check by typing `mdimport -L` in the Terminal and checking whether `"/Applications/QuickLook Video.app/Contents/Library/Spotlight/Video.mdimporter"` is listed.
* If the QuickLook Video Spotlight extension isn't listed, then check whether you have any other copies of the QuickLook Video app lying around (Spotlight doesn't like multiple copies). You may have to log out and back in again.
* If you see a message in the QuickLook Video app about high CPU and disk usage then Spotlight has found the plugin and the app has asked it to re-index video files. Re-indexing happens in the background so it may take a few minutes before you can see the metadata in Finder.
* Once Spotlight has found the plugin:
  * You can force it to re-index video files by copying the following, pasting in the Terminal app, and pressing Enter:
    ```
    mdimport -r "/Applications/QuickLook Video.app/Contents/Library/Spotlight/Video.mdimporter"
    ```
  * Alternatively, you can force Spotlight to re-index all the files in a folder with `mdimport -i /path/to/folder`

"QuickLook Video requires a late-2013 Mac or newer, with AVX2 support"
----------------------------------------------------------------------
* Recent versions require macOS 12 "Monterey" or later on a late-2013 or newer Mac. The last version to support hardware older than this is [Release 1.991](https://github.com/Marginal/QLVideo/releases/tag/rel-1991).

Can't delete a file on an external volume, and/or can't unmount the volume
--------------------------------------------------------------------------
* You can't delete a file while QuickLook is thumbnailing or Spotlight is re-indexing it. And you can't Unmount a volume while QuickLook is thumbnailing or Spotlight is re-indexing files on it.
  Unfortunately you'll have to be patient until QuickLook and Spotlight settle down.

Thumbnails on an external volume are regenerated every time I attach to the volume
----------------------------------------------------------------------------------
This happens when Finder can't store its thumbnail cache on the drive. Which can happen for several reasons:
* The external volume is formatted as "MS-DOS (FAT)" or "ExFAT". Please reformat your external volume as "Apple File System (APFS)" or "Mac OS Extended" if possible (which will give you better performance under macOS in general).
* You have told Finder not to save the `.DS_Store` files that it uses to cache thumbnails. You can check this using the Terminal app:
  ```
  defaults read com.apple.desktopservices DSDontWriteUSBStores
  ```
  or
  ```
  defaults read com.apple.desktopservices DSDontWriteNetworkStores
  ```
  Both will show `1` if you've disabled the `.DS_Store` files, and `0` or `The domain/default pair ... does not exist` if you haven't.
  You can re-enable the `.DS_Store` files with:
  ```
  defaults write com.apple.desktopservices DSDontWriteUSBStores -bool FALSE
  ```
  or
  ```
  defaults read com.apple.desktopservices DSDontWriteNetworkStores -bool FALSE
  ```

**File** → **Cover Art** doesn't let me add / replace / remove cover art, or the resulting file is not playable
---------------------------------------------------------------------------------------------------------------
- You may have better results with a specialised editing tool such as [Subler](https://subler.org) for MP4/M4V files, or [MKVToolNix](https://mkvtoolnix.download/downloads.html#macosx) for MKV/WEBM files.

To report an issue
------------------
* From the QuickLook Video app's **Help** menu, choose **Report an Issue**.
* Drop any problematic file and press **Send**.
* Give the new Issue a title, describe the problem and press **Submit new issue**.
