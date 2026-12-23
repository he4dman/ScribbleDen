<div align="center">

# ScribbleDen

**English** · [日本語](README.ja.md)

**One canvas, drawn on together.**

A shared drawing board in a single HTML file. Open a room, share the code, and draw on the same canvas with friends in real time, peer to peer.

A personal side project by he4dman. No account, no installation.
Open the file and play.

[![Version](https://img.shields.io/badge/version-v1.6-blue)](https://github.com/he4dman/ScribbleDen/releases/tag/v1.6)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Live Demo](https://img.shields.io/badge/demo-GitHub%20Pages-orange)](https://he4dman.github.io/ScribbleDen/)

### [TRY IT ONLINE](https://he4dman.github.io/ScribbleDen/) &nbsp;·&nbsp; [DOWNLOAD THE RELEASE](https://github.com/he4dman/ScribbleDen/releases/latest)

![ScribbleDen](docs/screenshots/scribbleden.png)

</div>

## Highlights

- **Shared Canvas**: everyone in the room draws on the same board, live
- **Room Code and Password**: six characters to join, optional password
- **Tools**: colors, custom color, eraser, undo, dark board, save as PNG
- **Host Controls**: the host can moderate the room and its drawings

## What Is New

- **Renamed and moved:** this game retired from its old bundle and now lives
  in its own personal repository as ScribbleDen. The game itself is unchanged
  apart from the name and the update-check target, and saved data from the
  old version carries over in the same browser.

## Getting Started

### Option 1: Play Online

Open the [live demo](https://he4dman.github.io/ScribbleDen/) and play.

### Option 2: Download and Play Locally

Download `ScribbleDen.html` from the
[latest release](https://github.com/he4dman/ScribbleDen/releases/latest) and open
it in a modern browser. The file is self-contained and works offline for
solo and local play.

## How It Works and Privacy

Online rooms are peer to peer, using PeerJS signaling to connect browsers
directly. There is no game server and no account. Share the room code with
the people you want to play with.

- **Internet is required for online rooms**, for the signaling connection.
  Solo and local play work fully offline.
- **Your IP address is visible to the other players** in your room, as with
  any direct peer-to-peer connection. Share codes only with people you trust.
- **The host browser runs the room.** If the host leaves, the room ends.

Nothing is uploaded anywhere. Saved data stays in your browser on your device.

## Known Limitations

- Online rooms need an internet connection for PeerJS signaling
- Two-device online play has not been verified on real hardware yet
- Saved drawings live in the browser. Clearing site data deletes them

## License

MIT. See [LICENSE](LICENSE). Embedded libraries keep their own licenses.
