<div align="center">

<a href="https://ohmybahgosh.dev"><img src="https://raw.githubusercontent.com/ohmybahgosh/ohmybahgosh.dev/main/docs/banner.svg" width="100%" alt="ohmybahgosh.dev: open-source things I build and share, now focused on LG webOS homebrew: TiviBro, USB Audio, LG-USB-2-ETH0, Entware, SSH Doctor, FW Block, Luna Atlas and pipseek"></a>

[![ohmybahgosh.dev](https://img.shields.io/badge/ohmybahgosh.dev-visit-33e1ff?style=flat-square&labelColor=0a0e1a)](https://ohmybahgosh.dev)
[![About](https://img.shields.io/badge/whoami-about-8b5cff?style=flat-square&labelColor=0a0e1a)](https://ohmybahgosh.dev/about/)
[![Homebrew Channel](https://img.shields.io/badge/Homebrew%20Channel-ohmybahgosh.dev%2Frepo-4cc3ff?style=flat-square&labelColor=0a0e1a)](https://ohmybahgosh.dev/#homebrew)
[![Contact](https://img.shields.io/badge/hello-%40ohmybahgosh.dev-3ddc97?style=flat-square&labelColor=0a0e1a)](https://ohmybahgosh.dev/contact/)

**Data engineer by day.  Pentester, automator and builder of open-source LG webOS tools by night.  AI-assisted, human-audited.**

</div>

## whoami

I'm **OhMyBahGosh**.  I like hoarding data, finding things and solving problems.

By day I'm a data engineer, and the Swiss Army knife of the team.  On any given day that means data pipelines, Google Ads, full-stack Shopify development, automation or AI tooling, usually more than one before lunch.  I've been building for the web for more than 17 years, with a background in security and software development.

Off the clock I'm into penetration testing and network security: finding the weak spot before someone else does.  I also automate anything that holds still long enough.

That's how my TV ended up running a homebrew IPTV player I wrote because the one I wanted didn't exist on webOS.  Its Ethernet port is a USB adapter pretending to be the built-in one.  It has a full Linux toolbox installed, and a remote dedicated server keeps the media flowing.  All three of those are now apps anyone can install from the Homebrew Channel, along with a fourth for when SSH on the TV breaks, a fifth that keeps LG's firmware updates from taking root away, and a sixth that turns on the USB headphone and speaker output LG hid on almost every TV.  And when I wanted to know what else the TV could do, I mapped every `luna-send` command it answers to.

## Current focus: LG webOS homebrew

```console
$ ls projects/
tivibro/  usb-audio/  usb-2-eth0/  entware/  ssh-doctor/  fw-block/  luna-atlas/  pipseek/
```

Six apps for LG TVs, each built to solve a problem I had, plus Luna Atlas, a map of everything the TV's system services answer to.  The apps install from the Homebrew Channel and run with the remote, work over SSH too, are tried on a real TV before every release, and remove cleanly.

### <img src="assets/tivibro-icon.png" width="28" align="top" alt=""> [TiviBro](https://ohmybahgosh.dev/tivibro/)

<a href="https://ohmybahgosh.dev/tivibro/"><img src="assets/tivibro.webp" width="100%" alt="The TiviBro guide on a TV: browsing channels, previewing one in the window, then going fullscreen"></a>

**New lately: Radio and Tvheadend.**  Radio stations in your playlist get their own screen with the song that's playing, and your own Tvheadend server plays and records like any playlist.  Every sport is drawn live as it happens (football, hockey, basketball, baseball and soccer), and it runs on Android TV, Google TV and Fire TV too (`tivibro.app/tv` in Downloader).  The IPTV player LG TVs never got.  Free and TiviMate-style for webOS 4 to 26 and Android TV boxes: guide-first, catch-up, movies and shows, Plex and Jellyfin, sports and PPV, a web editor for your phone and an Android remote.  Bring your own Xtream Codes, M3U or Stalker portal, or Tvheadend server.

Free here, paid elsewhere: a **DVR** to a USB drive or your PC or NAS, **pause and rewind** any live channel, **Multiview**, **Skip intro and credits** (Plex Pass elsewhere), multiple playlists, reminders and locked backups (TiviMate Premium elsewhere), and movie and show details with **no token needed**.

🇺🇸 🇩🇪 🇪🇸 🇫🇷 🇮🇹 🇳🇱 🇵🇱 🇧🇷 🇷🇺 🇹🇷 🇺🇦 🇭🇷 🇫🇮 🇮🇳 🇸🇦 In fifteen languages, on the TV, the phone app and the web editor.

[![Release](https://ohmybahgosh.dev/badges/tivibro-release.svg)](https://github.com/ohmybahgosh/TiviBro/releases)
[![Stars](https://ohmybahgosh.dev/badges/tivibro-stars.svg)](https://github.com/ohmybahgosh/TiviBro)

[Page](https://ohmybahgosh.dev/tivibro/) · [Repo](https://github.com/ohmybahgosh/TiviBro) · [tivibro.app](https://tivibro.app/?utm_source=github&utm_medium=referral&utm_campaign=readme&utm_content=profile)

<br>

### <img src="https://raw.githubusercontent.com/ohmybahgosh/ohmybahgosh.dev/main/assets/img/usb-audio-icon.webp" width="28" align="top" alt=""> [USB Audio](https://ohmybahgosh.dev/usb-audio/)

<a href="https://ohmybahgosh.dev/usb-audio/"><img src="assets/usb-audio.webp" width="100%" alt="USB Audio on a TV: Sound goes to USB, Sound Out is USB Device, a USB headset at 48 kHz stereo, with the USB sound switch on"></a>

LG built a full USB headphone, speaker and DAC output into webOS, then turned it on for one TV: the 42" OLED Flex.  USB Audio turns it on for the rest.  Plug in a USB headset, speaker or DAC and it's **USB Device** in LG's own Sound Out menu, with automatic switching, the remote's volume and lip sync, from every app and input.

**Not a copy of the sound.**  Other good webOS projects copy the TV's audio as it plays and send it to a USB DAC or over Wi-Fi, and they're the pick if you want the TV speakers and a DAC together.  USB Audio doesn't copy anything: the TV sends its own sound to USB, the way LG built it.

[![Release](https://img.shields.io/github/v/release/ohmybahgosh/WEBOS-USB-AUDIO?style=flat-square&labelColor=0a0e1a&color=a78bfa&label=release)](https://github.com/ohmybahgosh/WEBOS-USB-AUDIO/releases)
[![Stars](https://img.shields.io/github/stars/ohmybahgosh/WEBOS-USB-AUDIO?style=flat-square&labelColor=0a0e1a&color=a78bfa)](https://github.com/ohmybahgosh/WEBOS-USB-AUDIO)

[Page](https://ohmybahgosh.dev/usb-audio/) · [Repo](https://github.com/ohmybahgosh/WEBOS-USB-AUDIO)

<br>

### <img src="https://raw.githubusercontent.com/ohmybahgosh/ohmybahgosh.dev/main/assets/img/eth0-icon.webp" width="28" align="top" alt=""> [LG-USB-2-ETH0](https://ohmybahgosh.dev/lg-usb-2-eth0/)

<a href="https://ohmybahgosh.dev/lg-usb-2-eth0/"><img src="assets/eth0.webp" width="100%" alt="The LG-USB-2-ETH0 app as a 2019 C9 with a Realtek adapter in Realtek mode: scrolling the menu, opening the Wi-Fi as a backup confirmation and the Report for GitHub QR code, then back to the top"></a>

Makes a USB Ethernet adapter the TV's `eth0`, so settings and streaming apps use the faster wired link: two to three times the built-in port.  Finds, checks and installs a Realtek or ASIX driver for your exact TV, moves Realtek adapters onto the TV's own driver where it has one, and can keep Wi-Fi as a backup.

[![Release](https://ohmybahgosh.dev/badges/lg-usb-2-eth0-release.svg)](https://github.com/ohmybahgosh/LG-USB-2-ETH0/releases)
[![Stars](https://ohmybahgosh.dev/badges/lg-usb-2-eth0-stars.svg)](https://github.com/ohmybahgosh/LG-USB-2-ETH0)

[Page](https://ohmybahgosh.dev/lg-usb-2-eth0/) · [Repo](https://github.com/ohmybahgosh/LG-USB-2-ETH0)

<br>

### <img src="https://raw.githubusercontent.com/ohmybahgosh/ohmybahgosh.dev/main/assets/img/entware-icon.webp" width="28" align="top" alt=""> [Entware](https://ohmybahgosh.dev/webos-entware-installer/)

<a href="https://ohmybahgosh.dev/webos-entware-installer/"><img src="assets/entware.webp" width="100%" alt="The Entware TV app with the remote: opening Add-ons, adding the Login banner and watching it install, then opening Package updates"></a>

A real Linux toolbox for rooted webOS: hundreds of packages, a bash shell, package updates and one-press add-ons like git, Python, htop and a login banner.  Lives on the TV's roomy app storage and uninstalls cleanly.

[![Release](https://ohmybahgosh.dev/badges/entware-release.svg)](https://github.com/ohmybahgosh/WEBOS-ENTWARE-INSTALLER/releases)
[![Stars](https://ohmybahgosh.dev/badges/entware-stars.svg)](https://github.com/ohmybahgosh/WEBOS-ENTWARE-INSTALLER)

[Page](https://ohmybahgosh.dev/webos-entware-installer/) · [Repo](https://github.com/ohmybahgosh/WEBOS-ENTWARE-INSTALLER)


<br>

### <img src="https://raw.githubusercontent.com/ohmybahgosh/ohmybahgosh.dev/main/assets/img/ssh-doctor-icon.webp" width="28" align="top" alt=""> [SSH Doctor](https://ohmybahgosh.dev/ssh-doctor/)

<a href="https://ohmybahgosh.dev/ssh-doctor/"><img src="assets/ssh-doctor.webp" width="100%" alt="SSH Doctor on a TV: SSH works, running on port 2222 and 22 for now, logging in with your password and 2 keys, with the menu on the right"></a>

SSH on a rooted TV stopped working?  This finds out why and fixes it with the remote: a broken `authorized_keys`, a lost `alpine` password, SSH that's off.  Pairs a key from your phone with a short code, and sets your own password, keys only or another port.  It runs through the Homebrew Channel, so it works even when SSH doesn't.

[![Release](https://ohmybahgosh.dev/badges/ssh-doctor-release.svg)](https://github.com/ohmybahgosh/LG-WEBOS-SSH-DOCTOR/releases)
[![Stars](https://ohmybahgosh.dev/badges/ssh-doctor-stars.svg)](https://github.com/ohmybahgosh/LG-WEBOS-SSH-DOCTOR)

[Page](https://ohmybahgosh.dev/ssh-doctor/) · [Repo](https://github.com/ohmybahgosh/LG-WEBOS-SSH-DOCTOR)

<br>

### <img src="https://raw.githubusercontent.com/ohmybahgosh/ohmybahgosh.dev/main/assets/img/fw-block-icon.webp" width="28" align="top" alt=""> [FW Block](https://ohmybahgosh.dev/fw-block/)

<a href="https://ohmybahgosh.dev/fw-block/"><img src="assets/fw-block.webp" width="100%" alt="FW Block on a TV: firmware updates blocked, the update check off, 7 of 7 update servers, the fallback address, LG Remote Support and phone apps blocked, with the Blocks tab's switches on the right"></a>

One firmware update can take root away for good.  FW Block closes every way LG can update the TV that I found by running LG's own updater in a sandbox: the update check, all six update servers, the fallback IP, LG Remote Support, phone app updates and a download that starts anyway, checked every 10 minutes.  Works alongside LG-USB-2-ETH0 and the Homebrew Channel, with backups and signed updates.

[![Release](https://ohmybahgosh.dev/badges/fw-block-release.svg)](https://github.com/ohmybahgosh/WEBOS-FW-BLOCK/releases)
[![Stars](https://ohmybahgosh.dev/badges/fw-block-stars.svg)](https://github.com/ohmybahgosh/WEBOS-FW-BLOCK)

[Page](https://ohmybahgosh.dev/fw-block/) · [Repo](https://github.com/ohmybahgosh/WEBOS-FW-BLOCK)

<br>

### <img src="https://raw.githubusercontent.com/ohmybahgosh/WEBOS-LUNA-SEND-ATLAS/main/assets/brand/icon.svg" width="28" align="top" alt=""> [Luna Atlas](https://ohmybahgosh.dev/luna-atlas/)

<a href="https://ohmybahgosh.dev/luna-atlas/"><img src="assets/luna-atlas.webp" width="100%" alt="The Luna Atlas catalog on ohmybahgosh.dev: the com.webos.notification service open, with createToast selected, its URI, access level, confidence and parameter table"></a>

Every LG webOS `luna-send` command in one searchable place: 8,125 methods across 501 services, each with its access level, a confidence flag, its parameters where they're known and a ready-to-run command.  Search and filter it right on the page, and link to any method.  A TV app and command-line tool that read the same catalog are early previews.

[![Methods](https://img.shields.io/badge/methods-8%2C125-3ddc97?style=flat-square&labelColor=0a0e1a)](https://ohmybahgosh.dev/luna-atlas/)
[![Stars](https://ohmybahgosh.dev/badges/luna-atlas-stars.svg)](https://github.com/ohmybahgosh/WEBOS-LUNA-SEND-ATLAS)

[Page](https://ohmybahgosh.dev/luna-atlas/) · [Repo](https://github.com/ohmybahgosh/WEBOS-LUNA-SEND-ATLAS)


**Get all six apps at once:** on a rooted LG TV, open the Homebrew Channel, go to Settings, choose **Add repository** and enter `https://ohmybahgosh.dev/repo`.  New releases show up there as updates.

## Beyond the TV

Not everything I build runs on a TV.  These are tools for the rest of my setup, and it's where new projects that aren't webOS will land.

### <img src="assets/pipseek-icon.png" width="28" align="top" alt=""> [pipseek](https://ohmybahgosh.dev/pipseek/)

<a href="https://ohmybahgosh.dev/pipseek/"><img src="assets/pipseek.webp" width="100%" alt="The pipseek TUI: typing web framework, moving through Django and Flask with each package's details on the right"></a>

`pip search`, brought back.  PyPI switched it off years ago, so pipseek keeps its own full-text index of every project on PyPI and searches it locally in about 100 ms, even offline.  Use the interactive TUI or plain and JSON output, see downloads, GitHub stars and security scores at a glance, and check your own environment for outdated and vulnerable packages.  No API keys.

```bash
pipx install pipseek
pipseek "web framework"
```

[![Release](https://ohmybahgosh.dev/badges/pipseek-release.svg)](https://pypi.org/project/pipseek/)
[![Stars](https://ohmybahgosh.dev/badges/pipseek-stars.svg)](https://github.com/ohmybahgosh/pipseek)

[Page](https://ohmybahgosh.dev/pipseek/) · [Repo](https://github.com/ohmybahgosh/pipseek) · [PyPI](https://pypi.org/project/pipseek/)

## Yes, I vibe code.  Not blindly.

Not the blind kind, where you paste whatever a model hands you and hope.  AI lets one person build in a weekend what used to take a team a month, and that's a real shift worth using.  But speed without scrutiny is how you ship bugs and security holes at scale.  So everything here gets the same treatment as hand-written code: I design it first, read every line, test it on real hardware, and audit it the way someone who breaks things for fun would.  The AI writes faster.  The judgment is still mine.

Commits list me as the author and Claude as the committer, so the AI's part is right there in the history.  [How these projects are built](https://ohmybahgosh.dev/#built).

## Also on GitHub

| | |
|---|---|
| 🔐 **[RockYou2021.txt](https://github.com/ohmybahgosh/RockYou2021.txt)** | A large password-auditing wordlist used for security testing.  Words only, no logins. |
| 🖥️ **[Seedbox Tweaks and Optimizations](https://github.com/ohmybahgosh/Seedbox-Tweaks-and-Optimizations)** | Scripts and configs from years of running a seedbox: rclone mounts, nginx, Plex settings and more. |
| 🎮 **[Plex skip-intro D-pad fix](https://github.com/ohmybahgosh/NVIDIA-SHIELD-PLEX-DPAD-KEYLAYOUT)** | Makes a D-pad's OK button actually press Skip Intro in Plex on Android TV.  Also as a [Magisk module](https://github.com/ohmybahgosh/PLEX_SKIP_INTRO_DPAD_CONTROLLER_FIX). |
| 📼 **[YT-DLP-SCRIPTS](https://github.com/ohmybahgosh/YT-DLP-SCRIPTS)** | A pile of yt-dlp scripts that were cutting-edge back when they worked.  Now historical artifacts, preserved for science.  Run them at your own nostalgia. |

## How I share things

Everything I publish is free and open source, written in plain language, and built to check before it touches anything and to clean up after itself.  No donations, no paywalls: I build these for fun and share them in case they help someone else too.  If something breaks, [tell me](https://ohmybahgosh.dev/contact/).  That's how it gets better.  Unless it's the yt-dlp scripts.  Those are already broken.

<div align="center">
<br>
<sub><a href="https://ohmybahgosh.dev">ohmybahgosh.dev</a> · <a href="https://ohmybahgosh.dev/contact/">hello@ohmybahgosh.dev</a> · Not affiliated with LG Electronics.</sub>
</div>
