# Rahul's Mac Toolbelt

A free set of Mac utilities and macOS tweaks in one app, by Rahul Raychaudhuri, a software
developer from Trinidad and Tobago. Built with Claude and DeepSeek.

**[Download the latest version](https://github.com/rahulraychaudhuri/rahulsmactoolbelt/releases/latest)**

## What's in it

Choose the tools you want on first launch. The others stay out of the way, and you can
change your mind at any time in Settings.

| Group | Tool | What it does |
|---|---|---|
| Apps & Privacy | Gatekeeper Cleanup | Removes the "downloaded from the internet" block from apps and repairs their permissions |
| | Permission Auditor | Shows what apps are allowed to do, and tidies it |
| | Updates | App Store, Homebrew and macOS updates on one page |
| Files & Storage | Eject Volumes | Ejects every disk and share in one click |
| | Movie Cleanup | Removes unwanted audio and subtitle tracks without re-encoding |
| | Disk Usage | Shows what is filling your disk |
| | Downloader | Fast, resumable downloads, including web videos |
| Sound | Custom Volume | A new volume slider with a live visualiser |
| | Audio Equalizer | System-wide equaliser with presets and an output booster |
| Keyboard & Mouse | Shortcut Inspector | Finds which app uses a keyboard shortcut |
| | Middle Click | Three or four fingers on the trackpad to middle click |
| | Karabiner Services | Keeps Karabiner-Elements connected |
| Network | Hosts File | View, edit and back up the hosts file |

Settings can back up your choices and EQ presets to a file or iCloud Drive and restore them,
and Audio Equalizer keeps separate settings for each sound output.

There is also a menu bar icon, launch at login, and an option to keep Finder's groups
expanded.

## Requirements

- A Mac with Apple silicon (M1 or later). Intel Macs are not supported.
- macOS 14 or later (14.2 or later for Audio Equalizer).
- Tried only on a 14-inch M4 Pro MacBook Pro running macOS 27. Other Macs and versions
  should work but have not been tested.

## Installing

1. Download the zip from the latest release and open it.
2. Drag **Rahul's Mac Toolbelt** into your Applications folder.
3. Open it. macOS will refuse the first time, because the app is not notarised by Apple.
4. Go to **System Settings ▸ Privacy & Security**, scroll down, and choose **Open Anyway**.

You do this once. Only download the app from this page.

## Permissions

The app asks only for what the tools you choose need:

| Permission | Used by |
|---|---|
| Accessibility | Custom Volume, Middle Click, Finder groups |
| Input Monitoring | Custom Volume |
| Full Disk Access | Disk Usage, Permission Auditor, Shortcut Inspector |
| System Audio Recording | Audio Equalizer, the volume visualiser |

Audio is processed on your Mac and is never recorded or sent anywhere.

## Updates and privacy

The app can ask GitHub once a day, or every 7 days, whether a newer version has been
released, and offers a button to get it. It sends nothing about you or your Mac, and you
can switch it off in Settings. Downloader, the update tools and the links you click
connect to the internet as you would expect.

## Before you use it

Some tools change how your Mac behaves. Gatekeeper Cleanup removes a protection macOS
puts on downloaded apps, on every scan; only choose it if you trust what you download.
Movie Cleanup rewrites movie files, and Hosts File edits a system file. Keep backups.

## Optional add-ons

Some tools use other people's software, which is not included. Settings shows what is
installed and who makes it.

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

Free to use and to share unchanged; not to be sold, altered or reverse engineered; no
warranty. See [LICENSE.txt](LICENSE.txt). © 2026 Rahul Raychaudhuri.

Contact: rahul721@outlook.com
