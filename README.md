# Rahul's Mac Toolbelt

Hey, I'm Rahul, a software developer from Trinidad and Tobago. This is the app I made for my
own MacBook, with help from Claude and DeepSeek. It's free, and you might find some of it useful
too.

**[Download the latest version](https://github.com/rahulraychaudhuri/rahulsmactoolbelt/releases/latest)**
(Apple silicon, macOS 14 or later)

![The Audio Equalizer page](screenshots/audio-equalizer.png)

## What's in it

You pick the tools you want the first time you open it. The rest stay hidden, and you can
change your mind later in Settings.

| Group | Tool | What it does |
|---|---|---|
| Apps & Privacy | Gatekeeper Cleanup | Stops macOS blocking apps you've downloaded. With System Integrity Protection off, it also fixes permissions that break after an update |
| | Permission Auditor | Shows what each app is allowed to do. Tidying it up needs System Integrity Protection off |
| | Updates | App Store, Homebrew and macOS updates on one page |
| Files & Storage | Eject Volumes | Ejects every drive and network share in one click |
| | New File | Adds New File to Finder's right-click menu, and lets you name the file straight away |
| | Movie Cleanup | Removes audio and subtitle tracks you don't need, without re-encoding |
| | Disk Usage | Shows what's filling your disk |
| | Downloader | Faster downloads that carry on after a dropped connection, including web videos |
| Sound | Custom Volume | A different volume slider, with a visualiser. Choose how far each key press moves it, with a smaller first step up from silence |
| | Audio Equalizer | A Parametric Audio Equalizer for everything your Mac plays: Apple's presets, or your own with the gain, frequency and Q of every band, set by typing or by dragging dots over a live spectrum. Includes a volume booster, an output level meter, and a limiter for headphones and other outputs |
| | Mic Mute | One shortcut mutes your microphone in every app |
| Keyboard & Mouse | Shortcut Inspector | Finds which app has taken a keyboard shortcut |
| | Middle Click | Three or four fingers on the trackpad to middle click |
| | Karabiner Services | Keeps Karabiner-Elements connected |
| Network | Hosts File | Edit your hosts file, with a backup every time you save |

It also has a menu bar icon, can open at login, and can keep Finder's groups expanded.
Settings can back up your choices and EQ presets to a file or iCloud Drive.

## Screenshots

| Choosing your tools | Movie Cleanup |
|---|---|
| ![Choosing tools](screenshots/choose-tools.png) | ![Movie Cleanup](screenshots/movie-cleanup.png) |

| Downloader | Mic Mute |
|---|---|
| ![Downloader](screenshots/downloader.png) | ![Mic Mute](screenshots/mic-mute.png) |

| New File | Custom Volume |
|---|---|
| ![New File](screenshots/new-file.png) | ![Custom Volume settings](screenshots/custom-volume-page.png) |

The volume slider:

![Custom Volume](screenshots/custom-volume.gif)

## Installing

1. Download the disk image (`.dmg`) from the latest release and open it.
2. Drag **Rahul's Mac Toolbelt** onto the Applications folder beside it.

   <img src="screenshots/installer.png" width="520" alt="The disk image: drag the app onto Applications">

3. Open it from Applications. macOS will refuse, because the app isn't notarised by Apple.
4. Go to **System Settings ▸ Privacy & Security**, scroll down and choose **Open Anyway**.

You may need to do step 4 again when you install a new version. Only download the app from
this page.

## What you need

- A Mac with Apple silicon (M1 or later). It won't run on Intel Macs.
- macOS 14 or later (14.2 for the Audio Equalizer).

Changing other apps' permissions only works with **System Integrity Protection** off. That means
the permission fix in Gatekeeper Cleanup, and repairing or removing in Permission Auditor. Macs
come with it on. Everything else works either way.

I've only tried it on a 14-inch M4 Pro MacBook Pro running macOS 27. It should work on other
Macs, but I haven't tested them.

## Permissions

It only asks for what the tools you pick need.

| Permission | Used by |
|---|---|
| Accessibility | Custom Volume, Middle Click, New File, Finder groups |
| Input Monitoring | Custom Volume |
| Full Disk Access | Disk Usage, Permission Auditor, Shortcut Inspector |
| System Audio Recording | Audio Equalizer, the volume visualiser |
| Control Finder (Automation) | New File, to start renaming the new file |

Sound is processed on your Mac. It isn't recorded or sent anywhere.

## Before you use it

A few tools change how your Mac behaves, so choose them on purpose:

- **Gatekeeper Cleanup** removes a protection macOS puts on downloaded apps, every time it
  scans. Only use it if you trust what you download.
- **Movie Cleanup** rewrites movie files. The original goes to the Trash.
- **Hosts File** changes a system file.

## Questions

**I closed the window and it's still running.** Some tools work in the background. Press ⌘Q,
or choose Quit from the menu bar icon.

**A tool isn't doing anything.** If a macOS setting or a missing permission is in the way, its
tab says so and tells you how to fix it. If you've only just allowed a permission, quit the app
and open it again.

**My sound is odd or silent.** Switch off the Audio Equalizer, or quit the app.

**My microphone isn't picking anything up.** Check Mic Mute. Quitting the app also unmutes.

**Will it drain my battery or keep my Mac awake?** It's built to sit quietly when it has
nothing to do. The Downloader has a button that keeps your Mac awake until downloads finish.

**How do I update?** The app checks GitHub once a day or once a week and tells you when
there's a new version. Download it and drag it over the old one. Your settings stay. You can
switch the check off.

## Removing it

1. In Settings, switch off **Launch at login**.
2. Quit the app and move it to the Trash.
3. To remove your settings too, delete these:
   - `~/Library/Application Support/Rahul's Mac Toolbelt`
   - `~/Library/Preferences/local.rahul.MacToolbelt.plist`
4. Remove it from the lists in **System Settings ▸ Privacy & Security**.

Changes you made with it stay, such as edits to your hosts file.

## Privacy

The update check sends nothing about you or your Mac.

**App Analytics (User Count).** No tracking at all. Nothing about you, your Mac or how you use
the app is collected; it only adds one to an anonymous total of users. It does that by fetching
a tiny file from GitHub once after you install it and at most once a week after that, and I only
see the total. You can turn it off in **Settings ▸ App Analytics (User Count)**.

Apart from those two, the app only goes online when you use something that needs it, such as
the Downloader, Updates or a link.

## Found a problem?

[Open an issue](https://github.com/rahulraychaudhuri/rahulsmactoolbelt/issues) and say which
version you have (bottom left of the window) and which macOS. **Show Log** in the same corner
opens the log. Read it before you attach it, because it can include file names from your Mac.

## Other people's software

Some tools use software that isn't included. Settings shows what you have installed.

| App | Used for | Made by | Terms |
|---|---|---|---|
| [Homebrew](https://brew.sh) | Updates | Max Howell and the Homebrew contributors | BSD 2-Clause |
| [FFmpeg](https://ffmpeg.org) | Movie Cleanup, Downloader | The FFmpeg developers | GPL 3 or later |
| [mas](https://github.com/mas-cli/mas) | App Store updates | Andrew Naylor, Ross Goldberg and the mas contributors | MIT |
| [yt-dlp](https://github.com/yt-dlp/yt-dlp) | Downloader | The yt-dlp contributors | Unlicense |
| [Deno](https://deno.com) | Needed by yt-dlp | Deno Land Inc. and the Deno authors | MIT |
| [Karabiner-Elements](https://karabiner-elements.pqrs.org) | Karabiner Services | Fumihiko Takayama | Unlicense |
| [StableBar](https://github.com/Seb-GRAF/StableBar) | Downloader, optional | Sebastien Graf and Steve Mendes Reis | MIT |

## Licence

Free to use, and to share unchanged. You can't sell it, change it or reverse engineer it, and
it comes with no warranty. See [LICENSE.txt](LICENSE.txt). © 2026 Rahul Raychaudhuri.

Contact: rahul721@outlook.com
