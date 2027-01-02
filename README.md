![West 9 Studios — Mac Utility](Screenshots/header.png)

# Mac Utility

**Audio Workstation Maintenance Utility.** Mac Utility is a free macOS app from West 9 Studios that finds what is taking up space, lists your audio plugins and what's set to start with your Mac, and checks that macOS's built-in protection is switched on.

[**Download Mac Utility 1.11.11**](https://github.com/west9studios/Mac-Utility-Releases/releases/latest) · macOS 13 or later · 5.9 MB · Free, no account or licence key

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
- **Safe by design:** searching only looks. Mac Utility changes things only when you ask: moving files and folders you choose to the Trash (it asks first, lists what will move, and never touches the Mac's own folders), uninstalling plugins and apps you choose, with the leftovers you tick (everything to the Trash, every file shown first, Put Back available), copying files and folders you choose to a folder you choose (it asks first, never replaces anything, and never changes the originals), renaming files, and changing the tags of sound files, in File Tools (every change shown first, undo available). Repairing a bass overload saves a new copy and never changes the original.
- **File Tools:** rename many files at once with patterns, find & replace, tidying and numbering, including names built from sample rate, bit depth and channels. See every new name first, and undo the last rename.
- **Tag editing:** change or remove the title, artist, BPM, key and other tags of WAV, AIFF, MP3, FLAC and M4A files, one file or hundreds at once, including Broadcast WAV information. Remove Content Credentials (C2PA), the signed record AI music services and some apps add, or remove everything except the sound. See every change first, and undo the last change.
- **Check:** see what each sound file really is, not what it says it is: whether its high sound stops where an MP3's would, and whether it was converted from a lower bit depth or sample rate. Read everything a file carries, check its Content Credentials, and find and repair a runaway bass.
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

Version 1.11.11 was released on 2 January 2027. DMG SHA-256: `9917aea5d5b4da3906b83705d955dd0d08d1874330f900cb5b4ef3144cb4468a`

## More from West 9 Studios

### Apps

- [Studio Lab](https://github.com/west9studios/Studio-Lab-Releases): batch process samples, mix and arrange music, finalise DJ mixes.
- [Mix Reference](https://github.com/west9studios/Mix-Reference-Releases): compare your mix with a reference track.
- [Sample Analyzer](https://github.com/west9studios/Sample-Analyzer-Releases): analyse sample libraries and song stems.
- [Mac Utility](https://github.com/west9studios/Mac-Utility-Releases): audio workstation maintenance: disk space, plugins, startup items and sample-library tidying.
- [Screen Audio](https://github.com/west9studios/Screen-Audio-Releases): capture your screen and your Mac's sound from the menu bar.
- [Film Deck](https://github.com/west9studios/Film-Deck-Releases): edit video on your Mac.
- [Film Player](https://github.com/west9studios/Film-Player-Releases): watch your films in almost any format, right where they are.
- [Code Desk](https://github.com/west9studios/Code-Desk-Releases): lightweight code-editing for your Mac.
- [Wire Desk](https://github.com/west9studios/Wire-Desk-Releases): draw screens as wireframes that people and AIs can build from.
- [Wax Lyrical](https://github.com/west9studios/Wax-Lyrical-Releases): write songs with rhymes, syllables and ideas beside you.

### VST3 plugins

- [SL Groove Accomplice](https://github.com/west9studios/SL-Groove-Accomplice-Releases): patterns, chords and melodies for any instrument, in time with your song.
- [SL Instrument](https://github.com/west9studios/SL-Instrument-Releases): play your own SFZ instruments and SoundFonts where they are, and build new ones.
- [SL Print](https://github.com/west9studios/SL-Print-Releases): reverse, mirror, whip and fold back the notes of any VST3 instrument.
- [SL One Shot](https://github.com/west9studios/SL-One-Shot-Releases): play one-shots from your own folders, and single hits straight out of loops.
- [SL MIDI Pro](https://github.com/west9studios/SL-MIDI-Pro-Releases): preview MIDI files in place, take them apart, extract their voices, and rebuild them into new files.

## Licence

MAC UTILITY — PLAIN-LANGUAGE LICENCE NOTICE

Mac Utility is free to use. It remains the property of West 9 Studios.

You may not redistribute, resell, modify, or reverse-engineer Mac Utility, or
claim it as your own. No licence key or payment is required to use the app.

Mac Utility is provided “as is”, without any warranty, express or implied.
West 9 Studios is not responsible for loss or damage arising from its use.

OPEN-SOURCE COMPONENTS

Mac Utility contains no third-party or open-source code. It is built only on
the frameworks that come with macOS. It includes the public lists of trusted
signers and time stamp services from the Coalition for Content Provenance and
Authenticity (github.com/c2pa-org/conformance-public), used under the Creative
Commons Attribution 4.0 licence (creativecommons.org/licenses/by/4.0) and
repacked to fit the app.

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
name, changing or removing the tags and Content Credentials of sound
files you choose, after showing you every change, and saving repaired copies of
sound files you choose beside the originals, after asking you (the originals are
never changed and nothing is replaced). The only connection it makes is the
update check: when the app starts, it asks GitHub (github.com) whether a newer
version exists, and it downloads the update from GitHub if you choose to
install it. Like any web request, this lets GitHub see your network address;
GitHub's own privacy policy applies to that. West 9 Studios receives nothing
from these checks. GitHub counts how many times each release is downloaded;
those counts contain no information about who downloaded it.

This is a plain-language notice, not legal advice. It does not replace any
rights or obligations that may apply under the law.
