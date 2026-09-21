# Installation

* <a href="https://apps.apple.com/us/app/quicklook-video/id6759566961"><img
src="https://github.com/Marginal/QLVideo/raw/master/img/appstore.svg" alt="Download on the Mac App
Store" width="90"/></a> or download the `.dmg` file of the [latest release](https://github.com/Marginal/QLVideo/releases/latest) (requires macOS 26 "Tahoe" or later).
* Older versions:
  - macOS 12 "Monterey" and later on a late-2013 or newer Mac:
      Download the `.dmg` file of [Release 2.24](https://github.com/Marginal/QLVideo/releases/tag/rel-224).
  - macOS 10.13 "High Sierra" - macOS 12 "Monterey":
      Download the `.dmg` file of [Release 1.991](https://github.com/Marginal/QLVideo/releases/tag/rel-1991).
* Open it.
* Copy the **QuickLook Video** app to your **Applications** folder (or **Applications** → **Utilities** if you prefer).
* Run the app from where you copied it.

Alternatively, if you have [Homebrew](http://brew.sh/) installed:
* Install with:
   ```
   brew install --cask quicklook-video
   ```
* Run the **QuickLook Video** app in your **Applications** folder.

After installation you may experience higher than normal CPU and disk usage for a few minutes while
Spotlight re-indexes all of your "non-native" audio and video files.

# Usage

## Thumbnails

Press the **Refresh** button to clear QuickLook's thumbnail cache and restart Finder to make it
refresh *its* thumbnail cache.

You don't need to keep this app open - Finder will automatically generate thumbnails for video files
from now on.

### Cover Art

Thumbnails show [cover art](https://en.wikipedia.org/wiki/Cover_art) if the video file contains
cover art. Use the **File** → **Cover Art** menu item to add, replace or remove cover art from
`.mkv`, `.webm`, `.mp4`, and unencrypted `.m4v` files.

Please check that the new video file plays well before deleting the original.

### Snapshot

If the video file doesn't have cover art, the thumbnail shows a snapshot taken from the video.

* For thumbnails supplied by this app the snapshot is taken approximately a quarter of the way into
  the video.
* For `.mov`, `.mp4` and `.m4v` files macOS always takes the snapshot at 10 seconds into the video.

Press the **Refresh** button to generate thumbnails. You may need to relaunch Finder or log out and
back in again for Finder to start displaying the thumbnails.

## Quick Look
In Finder, use the Space bar or **File** → **Quick Look** to preview audio and video files.

Subtitles, chapter markers and switching audio tracks aren't supported. For these features please
use a dedicated media player app e.g. [VLC](http://www.videolan.org/vlc/) or
[IINA](https://iina.io). Some files can also be opened in Quicktime Player, but these features
aren't supported in Quicktime Player either.

## Contact Sheet
In Finder, select a video file and choose **Finder** → **Services** → **View Contact Sheet**.

You can create a keyboard shortcut for this under **Finder** → **Services** → **Services Settings**
→ **Files and Folders**.

## Previews

Previews in Finder's **File** → **Get Info** window and in Column and Gallery views are shown starting
at the beginning of the video. Lots of movies start with a black screen, so for these files
unfortunately that's all you'll see until you start playing the preview.

## Metadata
Finder's **File** → **Get Info** window shows dimensions, durations, codecs etc for non-native
media as for natively-supported media.

After installing this app it will take Spotlight a few minutes to index media metadata. During this
time you may experience higher than normal CPU and disk usage.
