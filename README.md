# Cinematheque

<sub>Developed in [idiomatic/Ferry](https://github.com/idiomatic/Ferry/tree/main/cinematheque), beside Ferry, which it's built on; this repository holds its releases.</sub>

Cinematheque is a video library for your household. It catalogs the movies and TV shows on your own disks and NAS, and plays them on your Mac, Apple TV, iPhone, and iPad, straight from where they're kept. There's no server to run, no account, and nothing to subscribe to: your devices share the catalog directly with each other, and with the family and friends you invite.

> **Status:** early, at version 0.1 (see [Status](#status)).

<p align="center"><picture><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/idiomatic/Ferry/main/cinematheque/docs/screenshots/hero-light.png"><img src="https://raw.githubusercontent.com/idiomatic/Ferry/main/cinematheque/docs/screenshots/hero-dark.png" alt="The Mac app's Series shelf, the inspector on a season partway through, and in front of it, the Apple TV app's Home" width="820"></picture></p>

<table><tr>
<td align="center"><a href="https://raw.githubusercontent.com/idiomatic/Ferry/main/cinematheque/docs/screenshots/mac-dark.png"><picture><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/idiomatic/Ferry/main/cinematheque/docs/screenshots/mac-light.png"><img src="https://raw.githubusercontent.com/idiomatic/Ferry/main/cinematheque/docs/screenshots/mac-dark.png" alt="The Mac app: the Series shelf, a series’ seasons open below it, and the inspector on a season partway through" height="120"></picture></a><br><sub>Mac</sub></td>
<td align="center"><a href="https://raw.githubusercontent.com/idiomatic/Ferry/main/cinematheque/docs/screenshots/tv-dark.png"><picture><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/idiomatic/Ferry/main/cinematheque/docs/screenshots/tv-light.png"><img src="https://raw.githubusercontent.com/idiomatic/Ferry/main/cinematheque/docs/screenshots/tv-dark.png" alt="The Apple TV app: a season’s page, Resume focused, over its blurred cover" height="120"></picture></a><br><sub>Apple TV</sub></td>
<td align="center"><a href="https://raw.githubusercontent.com/idiomatic/Ferry/main/cinematheque/docs/screenshots/iphone-dark.png"><picture><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/idiomatic/Ferry/main/cinematheque/docs/screenshots/iphone-light.png"><img src="https://raw.githubusercontent.com/idiomatic/Ferry/main/cinematheque/docs/screenshots/iphone-dark.png" alt="The iPhone app: Home’s rows, the Series tab, and a season’s page" height="120"></picture></a><br><sub>iPhone</sub></td>
<td align="center"><a href="https://raw.githubusercontent.com/idiomatic/Ferry/main/cinematheque/docs/screenshots/web-dark.png"><picture><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/idiomatic/Ferry/main/cinematheque/docs/screenshots/web-light.png"><img src="https://raw.githubusercontent.com/idiomatic/Ferry/main/cinematheque/docs/screenshots/web-dark.png" alt="The web client: the Movies shelf, with its sidebar" height="120"></picture></a><br><sub>Web</sub></td>
</tr></table>

<sub>Shown on a made-up library.</sub>

## What it does

* **Plays from where your videos are.** A NAS, a web server, or folders on a Mac: Cinematheque reads them over HTTP and never changes or copies their files.
* **Picks up where you left off,** on any of your devices. Stop a movie on the Mac and resume it on the Apple TV; finish an episode and the next one plays, through to the series' last.
* **Recognizes your files** by the naming that Plex, Jellyfin, and Kodi use, and common download names. Covers and descriptions come from your own files (sidecar images, and MP4s' tags), not from the internet.
* **Keeps several qualities side by side,** 1080p beside 4K HDR, say, playing the best each device can. Where one file is on several sources, it plays from whichever answers first, and moves to another if one stops.
* **Lists:** a Watchlist for everyone, more of your own, and lists shared with the people in your library.
* **Downloads,** on a Mac, for away from home: a movie, a season, or a series' next few episodes, deleted as you watch them when another source still has them.
* **Shares with your household.** Each person has their own place in every video, their own marks, and their own lists; the catalog and sources are everyone's.
* **Works offline.** Every device keeps the whole catalog, so browsing never waits on the network, and catches up with the others when it can reach them.

Not built (yet): metadata from outside your files, converting videos Apple's players can't play (though the apps hand MKV and ISO files to VLC, if it's installed), and players for Linux and Windows; see [DEVELOPMENT.md](https://github.com/idiomatic/Ferry/blob/main/cinematheque/DEVELOPMENT.md).

## Status

Early: its first release is 0.1, the Mac app and the command-line app. Expect rough edges and changes between versions.

| | State |
| --- | --- |
| **Mac** (macOS 15+) | Browsing, playing, lists, downloads, and Settings for sources, people, and devices |
| **Apple TV** (tvOS 18+) | Browsing, playing, lists, the Top Shelf, and Settings for sources, people, and devices |
| **iPhone and iPad** (iOS 18+) | Browsing, playing, lists, and Settings for sources, people, and devices; downloads still to come |
| **Web client** | In the command-line app (`serve`): setup, browsing, playing, and Settings, for a browser on the same computer (or any, with `--permissive`) |
| **Command-line app** | For macOS and Linux |
| **Linux and Windows players** | Planned |

## How it works

Every device keeps its own copy of the catalog, and of what each person has watched, but not the videos, which it plays from their sources. Devices sync directly with each other on your network, with no server in the middle. Stop a movie on the Mac, and the Apple TV resumes it where you left off:

<p align="center"><img src="https://raw.githubusercontent.com/idiomatic/Ferry/main/cinematheque/docs/screenshots/loop.webp" alt="A movie played on the Mac, skipped ahead, and stopped; then on the Apple TV, it resumes from there" width="640"></p>

<p align="center"><img src="https://raw.githubusercontent.com/idiomatic/Ferry/main/cinematheque/docs/how-it-works.svg" alt="The catalog syncs directly among an Apple TV, a Mac or Linux computer, and an iPhone, with no server in the middle; each plays videos straight from a NAS, and from folders the Mac or Linux computer shares" width="640"></p>

* **Library:** the catalog, shared by its people and their devices: movies and series, their episodes and versions, and where each file is.
* **Source:** a folder or server holding your videos, read and never changed. A NAS or web server (Caddy, nginx, Apache) needs nothing installed; a Mac shares its folders while Cinematheque runs; the command-line app shares one, on Linux or a Mac.
* **Quality:** one encoding of a title, such as 1080p or 4K HDR, which may have copies on several sources.
* **Device:** anything running Cinematheque. A new one joins by a six-digit code it shows, entered on a device already in the library.

## Getting it

* **The Mac app and the command-line app** (for macOS and Linux) are on the [releases page](https://github.com/idiomatic/Cinematheque/releases); the [guide](https://github.com/idiomatic/Ferry/blob/main/cinematheque/docs/guide.md#installing) says more.
* **The Apple TV, iPhone, and iPad apps** aren't released yet: build them with Xcode (see [For developers](#for-developers)).

### Opening the Mac app

Releases aren't notarized yet, so macOS stops the app the first time it's opened:

1. Unzip it, move Cinematheque.app to Applications, and open it.
2. When macOS says it can't check it for malicious software, choose Done.
3. In System Settings › Privacy & Security, under Security, choose Open Anyway beside Cinematheque, and confirm with your password.

Control-click › Open no longer gets past the check since macOS 15. Or clear the download's quarantine mark in Terminal, then open it as usual:

```sh
xattr -dr com.apple.quarantine /Applications/Cinematheque.app
```

### Running the command-line app

On macOS, clear the mark a browser's download leaves (a file fetched with `curl` has none):

```sh
tar -xzf cinematheque-*.tar.gz
cd cinematheque-*/
xattr -d com.apple.quarantine cinematheque
./cinematheque --version
```

On Linux, it needs SQLite and Avahi's library for DNS-SD, with Avahi's daemon running: `apk add sqlite-libs avahi-compat-libdns_sd` (Alpine), `dnf install sqlite-libs avahi-compat-libdns_sd` (Fedora), or `apt install libsqlite3-0 libavahi-compat-libdnssd1` (Debian, Ubuntu).

Check any download against its `.sha256` file (`shasum -a 256 -c FILE.sha256` on macOS, `sha256sum -c FILE.sha256` on Linux).

## Getting started

1. **Open the app** and create a library, or join one by the code it shows, entered on a device already in it.
2. **Add a source:** on the Mac, Settings › Sources, then Add Folder… or Add Server under the list. The library fills in as Cinematheque looks through it.

Or, on a computer that stays on (a Linux server, a NAS that runs Linux, or a Mac), share a folder and set it all up in a browser there, at `http://localhost:8008/`:

```sh
cinematheque serve --media /srv/videos
```

## Using it

The [guide](https://github.com/idiomatic/Ferry/blob/main/cinematheque/docs/guide.md) covers it all:

* **[Sources](https://github.com/idiomatic/Ferry/blob/main/cinematheque/docs/guide.md#sources):** sharing a folder or adding a server, [naming files](https://github.com/idiomatic/Ferry/blob/main/cinematheque/docs/guide.md#naming) so titles are recognized, [qualities](https://github.com/idiomatic/Ferry/blob/main/cinematheque/docs/guide.md#quality) side by side, and [refreshing](https://github.com/idiomatic/Ferry/blob/main/cinematheque/docs/guide.md#refreshing).
* **[Watching](https://github.com/idiomatic/Ferry/blob/main/cinematheque/docs/guide.md#watching):** resuming anywhere, playing on, covers from your own files, and lists.
* **[Downloading](https://github.com/idiomatic/Ferry/blob/main/cinematheque/docs/guide.md#downloading),** on a Mac.
* **[Sharing a library](https://github.com/idiomatic/Ferry/blob/main/cinematheque/docs/guide.md#sharing-a-library)** with your other devices, and with family and friends.
* **[In a browser](https://github.com/idiomatic/Ferry/blob/main/cinematheque/docs/guide.md#in-a-browser),** from a computer that stays on.

## Privacy

Cinematheque has no accounts and no central server. Nothing leaves your devices except to the devices in your library and the sources you add, and what you've watched, and your lists unless you share them, sync only directly among your own devices. It's all kept from other people, but not hardened against someone with access to a device that holds it.

## For developers

Cinematheque is developed in the [Ferry monorepo](https://github.com/idiomatic/Ferry/blob/main/README.md), on [Ferry](https://github.com/idiomatic/Ferry/blob/main/ferry/README.md) (libraries, people, devices, and sync) and [Freight](https://github.com/idiomatic/Ferry/blob/main/freight/README.md) (sources, copies, and downloads).

* **Building:** the Apple apps with Xcode 27 or later, as [apple/README.md](https://github.com/idiomatic/Ferry/blob/main/cinematheque/apple/README.md) says; the command-line app with Zig, as [cli/README.md](https://github.com/idiomatic/Ferry/blob/main/cinematheque/cli/README.md) says.
* **What's built:** [AGENTS.md](https://github.com/idiomatic/Ferry/blob/main/cinematheque/AGENTS.md) specifies it, [ARCHITECTURE.md](https://github.com/idiomatic/Ferry/blob/main/cinematheque/ARCHITECTURE.md) lists what it stores and serves, and [DEVELOPMENT.md](https://github.com/idiomatic/Ferry/blob/main/cinematheque/DEVELOPMENT.md) holds the plans and known issues.
* **Components:** the [core](https://github.com/idiomatic/Ferry/blob/main/cinematheque/core/README.md) and its [C interface](https://github.com/idiomatic/Ferry/blob/main/cinematheque/core/include/README.md), the [command-line app](https://github.com/idiomatic/Ferry/blob/main/cinematheque/cli/README.md), the [Apple apps](https://github.com/idiomatic/Ferry/blob/main/cinematheque/apple/README.md), and [tools](https://github.com/idiomatic/Ferry/blob/main/cinematheque/tools/README.md).
* **Security:** [SECURITY.md](https://github.com/idiomatic/Ferry/blob/main/cinematheque/SECURITY.md) lists what it parses from others, how each is bounded and fuzzed, and how to report a vulnerability privately.
* **Releases** are tagged in the monorepo (`cinematheque-v0.1`) and published at [idiomatic/Cinematheque](https://github.com/idiomatic/Cinematheque/releases) (`v0.1`), as [storefront/README.md](https://github.com/idiomatic/Ferry/blob/main/cinematheque/storefront/README.md) says, with what changed in [CHANGELOG.md](https://github.com/idiomatic/Ferry/blob/main/cinematheque/CHANGELOG.md).

## How it was made

Cinematheque was written with [Claude](https://claude.com).

## License

Cinematheque is licensed under the BSD 3-Clause License; see [LICENSE](https://github.com/idiomatic/Ferry/blob/main/LICENSE).
