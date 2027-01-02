# Changelog

All notable changes to Rahul's Mac Toolbelt. Versions are MAJOR.MINOR.PATCH: a new
feature or visible change raises MINOR, a fix raises PATCH. Entries up to 1.5.0 were
written afterwards from the project notes; the app itself called all of them 1.0.

## 1.21.0 — 2027-01-02

- The app now comes as a disk image: open it and drag the app onto Applications.
- Custom Volume: choose how far each press moves the volume (1% to 10%), and start from
  silence with a smaller first step (2% to begin with, never more than the step).
- Custom Volume: at 0% the sound is now fully off. Before, the speakers could still be heard
  faintly, more so with the output booster.
- **App Analytics (User Count):** no tracking at all. Nothing about you, your Mac or how you use
  the app is collected; it only adds one to an anonymous total of users, by fetching a tiny file
  from GitHub once after you install it and at most once a week. Turn it off in Settings.
- Audio Equalizer: the output level bar now shades from green through amber to red, so a high
  level is easy to see.

## 1.20.0 — 2027-01-01

- Audio Equalizer: editing the ready-made **MacBook Pro Custom (Recommended)** preset now makes
  a copy and changes that instead, as with Apple's presets. The original stays as it was, and
  can no longer be renamed.

## 1.19.0 — 2027-01-01

- Audio Equalizer: the ready-made **MacBook Pro Custom (Recommended)** preset can no longer be
  deleted. It can still be edited and renamed.
- The line listing every band's gain under the sliders is gone.

## 1.18.1 — 2027-01-01

- Audio Equalizer: letting go of a graph dot outside the graph no longer leaves it lit.

## 1.18.0 — 2027-01-01

- Audio Equalizer: **drag the dots** on the graph, sideways for frequency and up or down for
  gain. Pinch, or Option-drag, to change Q. The graph now starts at 10 Hz, so every band can
  be reached.
- A **live spectrum** of what is playing, shaped by your curve, sits behind the graph. It
  runs only while the page can be seen.
- An **output level** bar with a clip light.
- A **limiter** for every output except the built-in speakers (headphones, Bluetooth, USB,
  HDMI and so on): it holds back peaks that would clip and adds 5 ms. Sound below full
  scale passes through unchanged.
- The built-in speakers get no limiter and no clip light, because macOS already processes
  them with its own compression and speaker protection after the equaliser.

## 1.17.0 — 2027-01-01

- Audio Equalizer is now a **parametric** equaliser for your own presets: every band has
  its own frequency and Q as well as its gain. Type them under each slider (125, 2.5k,
  ↑ and ↓ to nudge, Tab to move along), or pick a band and use the Q slider.
- **Reset Frequencies & Q** puts the bands back where they were, keeping your gains.
- Apple's presets and presets you saved before sound exactly as they did: Q starts at 1.4.

## 1.16.0 — 2027-01-01

- New File: a new file now starts out ready to be named. It can be switched off on the
  New File page. The first time, macOS asks whether Toolbelt may control Finder.

## 1.15.0 — 2027-01-01

- New tool, New File: right-click in a Finder window or on the desktop to make a new
  text, Word, Excel, PowerPoint, HTML, CSS, Python, CSV or JSON file, and more. Each
  has its own icon in the menu.
- Add, edit, delete and reorder the formats, and choose or edit the file that new
  ones are copied from. The menu follows at once.

## 1.14.2 — 2027-01-01

- Tables now share the window's width between their columns: short columns are as
  wide as what is in them and the long ones take the rest. Before, some columns sat
  mostly empty while others ran off the edge.

## 1.14.1 — 2027-01-01

- The sidebar says what it is reporting, in words under the tool's name (for example
  "1 update waiting"), instead of a number on its own.
- Shortcut Inspector names the shortcut a Karabiner rule takes from an app, and calls
  it "Taken by Karabiner" instead of "Routed".

## 1.14.0 — 2027-01-01

- Gatekeeper Cleanup and Permission Auditor now say that changing permissions needs System
  Integrity Protection to be off. Macs come with it on.
- With it on, broken permissions are listed but not changed: no password is asked for, and
  the repair and revoke buttons are off. Everything else works as before.
- A tab now says when a macOS setting or a missing permission is stopping it, and how to fix
  it, with a button to the right page of System Settings. Middle Click also notices Look up
  on a three-finger tap, three-finger drag and a trackpad that is ignored while a mouse is
  connected.

## 1.13.1 — 2026-12-31

- Mic Mute and Middle Click now notice when the app they replace quits, and take over
  without Toolbelt being restarted.

## 1.13.0 — 2026-12-31

- New tool under Sound, Mic Mute: turn the microphone off in every app with ⇧⌘W (or a
  shortcut you choose), a button or the menu bar. A popup says whether it is muted or on,
  and a red microphone stays in the menu bar while it is muted. It starts switched off.

## 1.12.0 — 2026-12-31

- Speaker EQ is now called Audio Equalizer. Your presets and settings carry over.

## 1.11.0 — 2026-12-31

- On a new MacBook, Speaker EQ starts on MacBook Pro Custom (Recommended). On a new desktop
  Mac it starts with no EQ. What is already chosen on a Mac stays as it is.

## 1.10.0 — 2026-12-31

- Speaker EQ comes with one ready-made preset, MacBook Pro Custom (Recommended), in place
  of the Warm and Aggressive ones. Presets already saved on a Mac are left as they are.
- The built-in presets are called Apple EQ Presets.
- Show Log opens the log with the newest entries at the top.

## 1.9.0 — 2026-12-29

- A welcome on first launch, then you choose which tools to have. The others lose their
  tab and do not run, and only the permissions your choices need are asked for. Settings
  has Choose Features and Show Welcome.
- Toolbelt can tell you when a newer version has been released, checking once a day or
  every 7 days, with a button to get it. Switch it off in Settings.
- Settings can back up your choices and EQ presets to a file or iCloud Drive, and restore
  them.
- The released app carries no testing commands and is harder to take apart.

## 1.8.1 — 2026-12-26

- The author's email address is in About and in Settings, for questions or problems.

## 1.8.0 — 2026-12-24

- A menu bar icon with every tool, quick actions, the background switches and the EQ presets.
  Switch it off in Settings. While it is there, closing the window does not quit Toolbelt.
- Middle Click: middle click the trackpad picture to set off a burst of colour that shows
  it is working.
- Settings credits each add-on: who makes it, its terms, the version and a link.
- Toolbelt has a freeware licence, under Settings and in About: free to use and share
  unchanged, with no warranty.

## 1.7.1 — 2026-12-22

- The Settings gear is a plain icon beside the app's name instead of a block in the corner.
- "Show Log" lines up with the text above it.

## 1.7.0 — 2026-12-19

- Settings opens from a gear at the foot of the sidebar instead of being one of the tabs.
- Fixed: in Settings, the permission and add-on states did not line up.
- The window fits small screens, down to 1024 × 640, can be made shorter, and refits
  itself if you change your display's resolution or scaling.
- Settings and the README say which Macs are supported.

## 1.6.0 — 2026-12-17

- New Settings page (⌘,): launch at login, everything that runs in the background,
  permissions, light or dark, animations, the log and backups.
- Settings lists the outside programs the tools use and whether each is installed.
- The sidebar fits every item at the window's smallest size.
- Version numbers and this changelog, under What's New in Settings.

## 1.5.0 — 2026-12-15

- New look: a colour and header tile for each tool, cards, artwork on empty pages and
  one-off animations that respect Reduce Motion.
- Fixed: saving a hosts file into a missing folder asked for an administrator password.
- The sidebar is grouped under headings, so the list is easier to take in.

## 1.4.0 — 2026-12-12

- Hosts File tab: view, edit and back up the hosts file.
- Eject All works in one click and tries three times.
- Movie Cleanup reads an unlabelled subtitle's language from its words.
- Fixed: Shortcut Inspector now finds the shortcuts of sandboxed apps such as Maccy.

## 1.3.0 — 2026-12-10

- New tools: Updates, Movie Cleanup, Disk Usage, Downloader and Middle Click.
- Gatekeeper Cleanup renews permissions that an app update broke.
- New volume badge and spectrum, coloured sidebar icons, light and dark, a Dock icon
  while the window is open.
- Every page resizes with the window, which keeps its size and position.

## 1.2.0 — 2026-12-08

- Output booster, 0 to +12 dB, with its own switch.
- Speaker EQ retuned to the measured speakers.
- Speaker EQ keeps its own preset and booster for each sound output (speakers, headphone
  jack, Bluetooth, USB, HDMI) and switches by itself. An output new to it starts flat.

## 1.1.0 — 2026-12-05

- Speaker EQ with the Apple EQ presets, custom presets, a 16 Hz band and MacBook Pro
  presets.

## 1.0.0 — 2026-12-03

- The first tools: Gatekeeper Cleanup, Permission Auditor, Eject Volumes, Shortcut
  Inspector, Custom Volume and Karabiner Services.
- Fixed: the volume could stick at 0%.
