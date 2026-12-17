![West 9 Studios — Mac Utility](Screenshots/header.png)

# Mac Utility

**Audio Workstation Maintenance Utility.** Mac Utility is a free macOS app from West 9 Studios that finds what is taking up space, lists your audio plugins and what's set to start with your Mac, and checks that macOS's built-in protection is switched on.

[**Download Mac Utility 1.11.3**](https://github.com/west9studios/Mac-Utility-Releases/releases/latest) · macOS 13 or later · 4.8 MB · Free, no account or licence key

## What it does

![Mac Utility Audio search, grouped by folder](Screenshots/audio.png)

- **Large Files & Folders:** choose any folder and see what is taking up the space, biggest first. Show files or folders only, narrow files down by type (audio, video, images, archives, documents) and group results under their parent folder.
- **Find files and folders by name:** search the whole Mac, one drive or one folder for files or folders by name, or by part of a name, with * and ? for wildcards.
- **Audio search:** find the sound files in a folder, grouped under the folders they are in, with their format, channels, sample rate and bit depth. Handy for tidying a sample library.
- **Plugins:** every Audio Unit, VST, VST3 and AAX plugin installed on your Mac, with the space each one takes, sorted by name or size.
- **Plugin health:** see which plugins won't run natively on your Mac, which are old VST2 plugins and which are installed in several formats, and run Apple's own Audio Unit check on every Audio Unit.
- **Sample library checks:** Audio search marks files whose sample rate or bit depth doesn't match the rest of their folder.
- **Reports:** save any list (large items, audio files, plugins, startup items) as a spreadsheet for Numbers or Excel.
- **Startup Items:** the helpers set to start with your Mac, grouped by who it belongs to, with a search box — and the apps that open when you log in. (The "Allow in the Background" list in System Settings can only be read by an administrator, so it isn't shown; Login Items Settings… opens it.)
- **Applications:** every app on your Mac with its size and when you last opened it, and a proper uninstaller: it finds the settings, caches and other files an app leaves behind, shows every file with a tick box, and moves what you choose to the Trash. Put Back returns it. Apple's apps you could also remove in Finder (GarageBand, Logic Pro, Pages...) can be uninstalled too, keeping the sound libraries they share; the apps built into macOS can't be removed by any app.
- **Security:** whether your Mac's built-in malware protection is up to date and System Integrity Protection is turned on.
- **Straight to Finder:** right-click any result to reveal it in Finder or copy its location.
- **Copy results:** right-click one result, or several, and choose Copy to… to copy them to a folder you pick, or drag them onto the Desktop or into a Finder window. Mac Utility asks first, checks there is room, never replaces anything, and never changes the originals.
- **Safe by design:** searching only looks. Mac Utility changes things only when you ask: moving files and folders you choose to the Trash (it asks first, lists what will move, and never touches the Mac's own folders), uninstalling plugins and apps you choose, with the leftovers you tick (everything to the Trash, every file shown first, Put Back available), copying files and folders you choose to a folder you choose (it asks first, never replaces anything, and never changes the originals), renaming files, and changing the tags of sound files, in File Tools (every change shown first, undo available).
- **File Tools:** rename many files at once with patterns, find & replace, tidying and numbering, including names built from sample rate, bit depth and channels. See every new name first, and undo the last rename.
- **Tag editing:** change or remove the title, artist, BPM, key and other tags of WAV, AIFF, MP3, FLAC and M4A files, one file or hundreds at once, including Broadcast WAV information. See every change first, and undo the last change.
- **At a glance:** live CPU, memory and disk meters at the top of the window.
- **Dark by default**, like the other West 9 Studios apps, with Light and Match the Mac options.
- **Native on every Mac:** runs on Apple silicon and Intel Macs.

## See it in action

<table>
  <tr>
    <td width="50%"><img src="Screenshots/plugins.png" alt="Mac Utility plugin list with plugin health" /></td>
    <td width="50%"><img src="Screenshots/large.png" alt="Mac Utility large files and folders" /></td>
  </tr>
  <tr>
    <td align="center"><sub>Plugins and plugin health</sub></td>
    <td align="center"><sub>Large files and folders</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="Screenshots/rename.png" alt="Mac Utility batch renaming with preview" /></td>
    <td width="50%"><img src="Screenshots/metadata.png" alt="Mac Utility tag editing" /></td>
  </tr>
  <tr>
    <td align="center"><sub>Rename many files, with a preview</sub></td>
    <td align="center"><sub>Edit the tags of sound files</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="Screenshots/startup.png" alt="Mac Utility startup items" /></td>
    <td width="50%"><img src="Screenshots/security.png" alt="Mac Utility security status" /></td>
  </tr>
  <tr>
    <td align="center"><sub>What starts with your Mac</sub></td>
    <td align="center"><sub>Built-in protection at a glance</sub></td>
  </tr>
</table>

## What's new

- Small fixes and improvements, so everything works as it should.

The full history is in the app under **Help > What's New**.

## Install

1. Download the DMG from the [latest release](https://github.com/west9studios/Mac-Utility-Releases/releases/latest).
2. Open it and drag **Mac Utility** into **Applications**.
3. Launch the app. If macOS blocks the first launch, open **System Settings > Privacy & Security** and choose **Open Anyway**.

To see inside folders macOS protects, give Mac Utility **Full Disk Access** in **System Settings > Privacy & Security > Full Disk Access**. Without it, those places are listed as ones that could not be looked at.

Once installed, Mac Utility checks for new versions when it starts. Choose **Update & Relaunch** when the orange notice appears and the app updates itself. Each release also publishes a `.sha256` file if you want to verify your download.

Version 1.11.3 was released on 17 December 2026. DMG SHA-256: `3be14875e139020b489f64581477010e652c21c9f8c57b42f6e5267625b7b6f7`

## More from West 9 Studios

- [Studio Lab](https://github.com/west9studios/Studio-Lab-Releases): batch process samples, mix and arrange music, finalise DJ mixes.
- [Mix Reference](https://github.com/west9studios/Mix-Reference-Releases): compare your mix with a reference track.
- [Mac Utility](https://github.com/west9studios/Mac-Utility-Releases): audio workstation maintenance: disk space, plugins, startup items and sample-library tidying.
- [Sample Analyzer](https://github.com/west9studios/Sample-Analyzer-Releases): analyse sample libraries and song stems.
- [Screen Audio](https://github.com/west9studios/Screen-Audio-Releases): capture your screen and your Mac's sound from the menu bar.
- [Film Deck](https://github.com/west9studios/Film-Deck-Releases): edit video on your Mac.
- [Film Player](https://github.com/west9studios/Film-Player-Releases): watch your films in almost any format, right where they are.
- [Code Desk](https://github.com/west9studios/Code-Desk-Releases): lightweight code-editing for your mac.

## Licence

MAC UTILITY — PLAIN-LANGUAGE LICENCE NOTICE

Mac Utility is free to use. It remains the property of West 9 Studios.

You may not redistribute, resell, modify, or reverse-engineer Mac Utility, or
claim it as your own. No licence key or payment is required to use the app.

Mac Utility is provided “as is”, without any warranty, express or implied.
West 9 Studios is not responsible for loss or damage arising from its use.

OPEN-SOURCE COMPONENTS

Mac Utility contains no third-party or open-source code. It is built only on
the frameworks that come with macOS.

PRIVACY

Mac Utility does not collect, store or send any personal information. It looks
at files, folders, plugins, startup settings and security settings on your Mac
only to show them to you, and nothing it finds leaves your Mac. It changes
nothing on your Mac except moving files and folders you choose to the Trash,
after asking you, copying files and folders you choose to a folder you
choose, after asking you (the originals are never changed and nothing is
replaced), uninstalling plugins and apps you choose (and the files you tick that they
leave behind) by moving them to the Trash, after showing you every file,
renaming files you choose, after showing you every new
name, and changing or removing the tags of sound files you choose, after
showing you every change. The only connection it makes is the
update check: when the app starts, it asks GitHub (github.com) whether a newer
version exists, and it downloads the update from GitHub if you choose to
install it. Like any web request, this lets GitHub see your network address;
GitHub's own privacy policy applies to that. West 9 Studios receives nothing
from these checks. GitHub counts how many times each release is downloaded;
those counts contain no information about who downloaded it.

This is a plain-language notice, not legal advice. It does not replace any
rights or obligations that may apply under the law.
