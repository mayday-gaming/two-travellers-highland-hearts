<div align="center">

<a href="https://mayday-gaming.github.io/two-travellers-highland-hearts/"><img src="docs/cover.jpg" alt="The lobby: a QR code to scan and two cards for Luca and Nicole, under the Two Travellers logo" width="860"></a>

# Two Travellers: Highland Hearts

**A co-op adventure for two across Scotland. The PC is the screen, your phones are the controllers.**

[![Play in your browser](https://img.shields.io/badge/▶_play-in_your_browser-c0506a?style=for-the-badge)](https://mayday-gaming.github.io/two-travellers-highland-hearts/)

![version: 0.1.0](https://img.shields.io/badge/version-0.1.0-3f8f88) ![players: 2, co-op](https://img.shields.io/badge/players-2,_co--op-555) ![platform: PC + 2 phones](https://img.shields.io/badge/platform-PC_+_2_phones-555) [![licence: MIT](https://img.shields.io/badge/licence-MIT-34476e)](LICENSE)

</div>

In the spirit of *It Takes Two*: Luca, the software engineer, and Nicole, the travel agent, follow their real road trip from Edinburgh to the Isle of Skye and back, to break the spell of the Cailleach, the winter witch who froze every heart in the Highlands.

Open the game on a PC, scan the QR code with two phones, pick Luca or Nicole, and go.

## Features

- Vertical split screen, one half per traveller, in 3D with physics
- Phone controllers with a floating joystick, drag to look and buttons for jump, action and the chapter's ability
- A third-person camera that drifts back behind you on its own
- Co-op is required: if a phone drops, the game pauses until it is back
- **Chapter 1: Edinburgh**, up the Royal Mile from Holyrood Park to the Castle: a frozen gate, midges, frozen sheep, the livestock scale and the drawbridge
- A boss fight with MacGelo, the Cailleach's frozen piper, the bond meter and the couple move *Abbraccio caloroso*
- A caber toss, nine hidden postcards with local curiosities, and a finale with your times and records

## Run it locally

```sh
npm install
npm run dev     # http://localhost:5173
npm test
npm run build
```

- `?net=local` uses a `BroadcastChannel` instead of WebRTC: open the controller in other tabs of the same browser.
- `?keys=1` lets the keyboard play both travellers on one PC.

Phones and PC should be on the same Wi-Fi: the network uses WebRTC data channels through PeerJS, whose broker
is only used for the handshake.

## Built with

- TypeScript and [Vite](https://vitejs.dev)
- [three.js](https://threejs.org) and [Rapier](https://rapier.rs) physics
- [PeerJS](https://peerjs.com) (WebRTC) and QR codes for joining

## Changelog and authors

- What changed in each version: [CHANGELOG.md](CHANGELOG.md)
- Who made what, and the work by others it uses: [AUTHORS.md](AUTHORS.md)

## Licence

Released under the MIT licence: see [LICENSE](LICENSE).

---

<div align="center">

<sub>Part of <a href="https://mayday-gaming.github.io/"><b>Mayday Gaming</b></a>, hand-made games that run in the browser · made by <a href="https://github.com/its-me-mayday">Luca Maggio</a></sub>

</div>
