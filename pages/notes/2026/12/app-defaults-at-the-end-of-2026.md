---
title: "App Defaults at the End of 2026"
fedi_url:
  - https://hachyderm.io/@reillypascal/117887953004398556
  - https://bsky.app/profile/reillypascal.bsky.social/post/3n62sn5z5vc2n
date: 2027-01-01T13:08:45-0500
location: Rochester, New York
tags:
  - note
  - tech
  - uses
---

Last year I [wrote about the default programs I use](/notes/2026/01/app-defaults-2025/), in response to [Robb Knight's post about the same topic](https://rknight.me/blog/app-defaults-2026/), and this year I thought I'd do an update. I didn't change too much, but there are a few things of note.

For Android/GrapheneOS calendars, I had tried the newer Calendula client instead of the Fossify calendar, since I enjoyed the Calendula user interface. However, I eventually thought to check the repositories using [slopscore.ava.pet](https://slopscore.ava.pet/), and where the [Fossify Calendar repo showed no LLM contribution markers](https://slopscore.ava.pet/repo/https%3A%2F%2Fgithub%2Ecom%2FFossifyOrg%2FCalendar/main), the [repo for Calendula was absolutely *full* of them](https://slopscore.ava.pet/repo/https%3A%2F%2Fcodeberg%2Eorg%2Fjlmakiola%2Fcalendula/main), so I switched back. Score 1 for tradition, it seems.

For Matrix, I found the [Sable client](https://sable.moe), which is under active development, but has a very nice interface, is available for mobile, desktop, and web, and has a [contribution policy that bans LLM-generated code](https://git.sable.moe/SableClient/sable-next/src/branch/main/CONTRIBUTING.md#ai-generated-content).

For email and CalDAV calendar syncing, I've been liking Mailbox.org, although I still want to get an email set up with my website domain.

For passwords, I disliked some of what I saw from Bitwarden (although full transparency, I've forgotten what exactly it was!), and regardless, I've come to prefer the KeePass approach of an open standard for the database and a BYO approach to sync/clients. I used KeePassXC on desktop for a while, and it's nice, but recently I've been trying out the [ChiPass fork](https://codeberg.org/ChiPass/ChiPass), which [disallows LLM contributions](https://codeberg.org/ChiPass/ChiPass/src/branch/main/CONTRIBUTING.md). The project is still in its early stages, but it integrates just fine with the existing KeePassXC browser extension, and it's worked well for me.

For the rest of the list, I am aware that many of these allow LLM contributions, which is less than ideal (although I appreciate the Alacritty team, as well as foot for Linux/Wayland!), and I do intend to continue finding alternatives. With all this out of the way, here's the current list:

- Adblocker: uBlockOrigin
- Browser: Firefox, FFUpdater to keep vanilla Firefox for Android updated without the Play Store
- Calendar: Fossify Calendar, DAVx<sup>5</sup>/ICSx<sup>5</sup> (mobile), Thunderbird (desktop)
- Chat: Signal, Sable (Matrix client)
- Cloud file storage, calendar/contacts sync, email: Mailbox.org
- Contacts: GrapheneOS Contacts app
- File sharing: LocalSend, OpenMTP, Syncthing
- Keyboard: Heliboard (Android)
- Local backups: FreeFileSync
- Mail client: Thunderbird
- Maps: CoMaps, GeoShare (convert proprietary map links)
- Music: Musicolet, Lollypop, Music.app
- Notes: Neovim with the Obsidian plugin
- Password management: ChiPass (desktop), KeePassDX (mobile); database file synchronized with Syncthing
- Podcasts: AntennaPod
- Reference manager: Zotero
- RSS: NetNewsWire, Capy Reader
- Terminal: Alacritty
    - Terminal file browser: lf
- To-do: same as notes, along with a physical bullet journal ([goodINKPRESSIONS Tomoe River, various fountain pens](/uses/#notebooks%2C-misc))
- Two-factor authentication: Aegis
- Weather: Breezy Weather
- Word processing, presentations, and spreadsheets: LibreOffice
