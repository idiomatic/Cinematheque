# Cinematheque

<sub>Developed in [idiomatic/Ferry](https://github.com/idiomatic/Ferry/tree/main/cinematheque), beside Ferry, which it's built on; this repository holds its releases.</sub>

Cinematheque is a video library for your household. It catalogs the movies and TV shows on your own disks and NAS, and plays them on your devices straight from where they're kept. There's nothing to subscribe to or buy, and no account: the catalog is shared directly among your devices, and with the family and friends you invite.

> **Status:** early, at version 0.1 (see [Status](#status)).

<p align="center"><picture><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/idiomatic/Ferry/main/cinematheque/docs/screenshots/hero-light.png"><img src="https://raw.githubusercontent.com/idiomatic/Ferry/main/cinematheque/docs/screenshots/hero-dark.png" alt="The Mac app's Series shelf, the inspector on a season partway through, and in front of it, the Apple TV app's Home" width="820"></picture></p>

<table><tr>
<td align="center"><a href="https://raw.githubusercontent.com/idiomatic/Ferry/main/cinematheque/docs/screenshots/mac-dark.png"><picture><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/idiomatic/Ferry/main/cinematheque/docs/screenshots/mac-light.png"><img src="https://raw.githubusercontent.com/idiomatic/Ferry/main/cinematheque/docs/screenshots/mac-dark.png" alt="The Mac app: the Series shelf, a series’ seasons open below it, and the inspector on a season partway through" height="120"></picture></a><br><sub>Mac</sub></td>
<td align="center"><a href="https://raw.githubusercontent.com/idiomatic/Ferry/main/cinematheque/docs/screenshots/tv-dark.png"><picture><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/idiomatic/Ferry/main/cinematheque/docs/screenshots/tv-light.png"><img src="https://raw.githubusercontent.com/idiomatic/Ferry/main/cinematheque/docs/screenshots/tv-dark.png" alt="The Apple TV app: a season’s page, Resume focused, over its blurred cover" height="120"></picture></a><br><sub>Apple TV</sub></td>
<td align="center"><a href="https://raw.githubusercontent.com/idiomatic/Ferry/main/cinematheque/docs/screenshots/iphone-dark.png"><picture><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/idiomatic/Ferry/main/cinematheque/docs/screenshots/iphone-light.png"><img src="https://raw.githubusercontent.com/idiomatic/Ferry/main/cinematheque/docs/screenshots/iphone-dark.png" alt="The iPhone app: Home’s rows, the Series tab, and a season’s page" height="120"></picture></a><br><sub>iPhone</sub></td>
<td align="center"><a href="https://raw.githubusercontent.com/idiomatic/Ferry/main/cinematheque/docs/screenshots/web-dark.png"><picture><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/idiomatic/Ferry/main/cinematheque/docs/screenshots/web-light.png"><img src="https://raw.githubusercontent.com/idiomatic/Ferry/main/cinematheque/docs/screenshots/web-dark.png" alt="The web client: the Movies shelf, with its sidebar" height="120"></picture></a><br><sub>Web</sub></td>
</tr></table>

<sub>Shown on a made-up library.</sub>

## Status

Early, and not yet released: its first release will be 0.1. Until then, build it yourself; expect rough edges, and changes between versions.

| | State |
| --- | --- |
| **Mac** (macOS 15+) | Browsing, playing, lists, downloads, and Settings for sources, people, and devices; not released yet, so build it with Xcode |
| **Apple TV** (tvOS 18+) | Browsing, playing, lists, and Settings for people, devices, and servers; not released yet, so build it with Xcode |
| **iPhone and iPad** (iOS 18+) | Browsing, playing, lists, and Settings for people, devices, and servers; not released yet, so build it with Xcode; its own setup and downloads still to come |
| **Web client** | In the command-line app (`serve`): setup, browsing, playing, and settings, for a browser on the server's own computer (or every browser, with `--permissive`) |
| **Command-line app** | For macOS and Linux; not released yet, so build it with Zig |
| **Linux and Windows players** | Planned |

Planned beyond them: metadata from outside your files, a transcoder, and a list's own order; see [DEVELOPMENT.md](https://github.com/idiomatic/Ferry/blob/main/cinematheque/DEVELOPMENT.md).

## How it works

Every device keeps its own copy of the catalog, and of what you've watched, but not the videos. So each one browses offline, and catches up with the others when it can reach them. Stop a movie on the Mac, and the Apple TV resumes it where you left off:

<p align="center"><img src="https://raw.githubusercontent.com/idiomatic/Ferry/main/cinematheque/docs/screenshots/loop.webp" alt="A movie played on the Mac, skipped ahead, and stopped; then on the Apple TV, it resumes from there" width="640"></p>

<p align="center"><img src="https://raw.githubusercontent.com/idiomatic/Ferry/main/cinematheque/docs/how-it-works.svg" alt="The catalog syncs directly among an Apple TV, a Mac or Linux computer, and an iPhone, with no server in the middle; each plays videos straight from a NAS, and from folders the Mac or Linux computer shares" width="640"></p>

* **Library:** the catalog: movies and series, their episodes and versions, and where each file is.
* **Source:** a folder or server holding your videos. Cinematheque only reads it, and never changes its files.
* **Quality:** one encoding of a title, such as 1080p or 4K HDR. A quality may have copies on several sources; when one doesn't load, players try the next.
* **Device:** anything running Cinematheque. Devices sync directly with each other, with no server in the middle.

## Getting it

* **Nothing is released yet.** Build the Mac, Apple TV, iPhone, and iPad apps with Xcode, and the command-line app with Zig (see [For developers](#for-developers)).
* **Once released,** the Mac app and the command-line app (for macOS and Linux) will be on the [releases page](https://github.com/idiomatic/Cinematheque/releases); the [guide](https://github.com/idiomatic/Ferry/blob/main/cinematheque/docs/guide.md#installing) says how to install them.

## Getting started

1. **Open the app** and create a library, or join one by the code it shows, from a device already in it.
2. **Add a source,** a folder or server of your videos: in the Mac's Settings › Sources, Add Folder or Add Server, under the table; the library fills in as it looks through it.

Or, on a computer that stays on (a Linux server, a NAS that runs Linux, or a Mac), share a folder with a web client to set it all up, then open `http://localhost:8008/` in a browser there:

```sh
cinematheque serve --media /srv/videos
```

## Using it

The [guide](https://github.com/idiomatic/Ferry/blob/main/cinematheque/docs/guide.md) covers it all:

* **[Sources](https://github.com/idiomatic/Ferry/blob/main/cinematheque/docs/guide.md#sources):** sharing a folder or adding a server, how to name files so titles are recognized ([Plex, Jellyfin, and Kodi's conventions](https://github.com/idiomatic/Ferry/blob/main/cinematheque/docs/guide.md#naming)), and [qualities](https://github.com/idiomatic/Ferry/blob/main/cinematheque/docs/guide.md#quality) side by side.
* **[Watching](https://github.com/idiomatic/Ferry/blob/main/cinematheque/docs/guide.md#watching):** resuming anywhere, covers from your own files, and lists.
* **[Downloading](https://github.com/idiomatic/Ferry/blob/main/cinematheque/docs/guide.md#downloading),** on a Mac, for away from home.
* **[Sharing a library](https://github.com/idiomatic/Ferry/blob/main/cinematheque/docs/guide.md#sharing-a-library)** with your other devices, and with family and friends.
* **[In a browser](https://github.com/idiomatic/Ferry/blob/main/cinematheque/docs/guide.md#in-a-browser),** from a computer that stays on.

## Privacy

Cinematheque has no accounts and no central server. Nothing leaves your devices but to the devices you sync with and the sources you add, and what you've watched syncs only directly among your own devices. It's kept from other people, not hardened against someone with access to a device that holds it.

## For developers

Cinematheque is developed in the [Ferry monorepo](https://github.com/idiomatic/Ferry/blob/main/README.md), on [Ferry](https://github.com/idiomatic/Ferry/blob/main/ferry/README.md) and [Freight](https://github.com/idiomatic/Ferry/blob/main/freight/README.md).

* **Building:** the Apple apps with Xcode 27 or later, as [apple/README.md](https://github.com/idiomatic/Ferry/blob/main/cinematheque/apple/README.md) says; the command-line app with Zig, as [cli/README.md](https://github.com/idiomatic/Ferry/blob/main/cinematheque/cli/README.md) says.
* **What's built:** [AGENTS.md](https://github.com/idiomatic/Ferry/blob/main/cinematheque/AGENTS.md) specifies it, [ARCHITECTURE.md](https://github.com/idiomatic/Ferry/blob/main/cinematheque/ARCHITECTURE.md) lists what it stores and serves, and [DEVELOPMENT.md](https://github.com/idiomatic/Ferry/blob/main/cinematheque/DEVELOPMENT.md) holds the plans and known issues.
* **Components:** the [core](https://github.com/idiomatic/Ferry/blob/main/cinematheque/core/README.md) and its [C interface](https://github.com/idiomatic/Ferry/blob/main/cinematheque/core/include/README.md), the [command-line app](https://github.com/idiomatic/Ferry/blob/main/cinematheque/cli/README.md), the [Apple players](https://github.com/idiomatic/Ferry/blob/main/cinematheque/apple/README.md), and [tools](https://github.com/idiomatic/Ferry/blob/main/cinematheque/tools/README.md).
* **Security:** [SECURITY.md](https://github.com/idiomatic/Ferry/blob/main/cinematheque/SECURITY.md) lists what it parses from others, how each is bounded and fuzzed, and how to report a vulnerability privately.
* **Releases** are tagged in the monorepo (`cinematheque-v0.1`) and published at [idiomatic/Cinematheque](https://github.com/idiomatic/Cinematheque/releases) (`v0.1`), as [storefront/README.md](https://github.com/idiomatic/Ferry/blob/main/cinematheque/storefront/README.md) says, with what changed in [CHANGELOG.md](https://github.com/idiomatic/Ferry/blob/main/cinematheque/CHANGELOG.md).

## How it was made

Cinematheque was written with [Claude](https://claude.com).

## License

Cinematheque is licensed under the BSD 3-Clause License; see [LICENSE](https://github.com/idiomatic/Ferry/blob/main/LICENSE).
