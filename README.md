# YE MPC

A browser-based AKAI MPC 2000XL emulator built around Kanye West's most iconic productions. Tap pads on your phone or keyboard to play real piano samples and synthesized instruments across 10 albums.

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![HTML5](https://img.shields.io/badge/-HTML5-E34F26?logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/-JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Tone.js](https://img.shields.io/badge/-Tone.js-000000?logo=data:image/svg+xml;base64,&logoColor=white)

---

## Overview

YE MPC is a single-file web application that recreates the AKAI MPC 2000XL hardware aesthetic with functional audio pads. Each of the 10 song banks contains 16 pads mapped to melodic phrases, chords, drum hits, and bass lines from the corresponding Kanye West track.

Audio is powered by [Tone.js](https://tonejs.github.io/) with real Salamander Grand Piano samples for melodic pads and synthesized drums via MembraneSynth, NoiseSynth, and MetalSynth. The app handles iOS and Android audio context restrictions automatically.

---

## Song Banks

| Bank | Song | Album | Year | Key | BPM |
|------|------|-------|------|-----|-----|
| 1 | Runaway | My Beautiful Dark Twisted Fantasy | 2010 | Fm | 87 |
| 2 | Gold Digger | Late Registration | 2005 | Gm | 112 |
| 3 | Stronger | Graduation | 2007 | Am | 104 |
| 4 | Heartless | 808s & Heartbreak | 2008 | Dm | 73 |
| 5 | Power | MBDTF | 2010 | Cm | 88 |
| 6 | Ultralight Beam | The Life of Pablo | 2016 | Ab | 63 |
| 7 | Black Skinhead | Yeezus | 2013 | Cm | 137 |
| 8 | Heard Em Say | Late Registration | 2005 | Cm | 78 |
| 9 | All of the Lights | MBDTF | 2010 | Ebm | 126 |
| 10 | Jail | Donda | 2021 | Em | 93 |

---

## Instruments

Each pad triggers one of the following instruments, selected per song to match the original production:

| Instrument | Engine | Use Case |
|-----------|--------|----------|
| Piano | Tone.Sampler (Salamander Grand Piano) | Runaway intro, Heard Em Say, Ultralight Beam |
| Horn | Tone.PolySynth (sawtooth) | Gold Digger soul chops, Power horns, All of the Lights |
| Cold Synth | Tone.PolySynth (FM) | Heartless icy arps, frozen chords |
| Choir | Tone.PolySynth (sine, slow attack) | Ultralight Beam gospel, Power choir |
| Guitar | Tone.PolySynth (fat sawtooth) | Jail riffs and chords |
| Bell | Tone.FMSynth | Heartless bells |
| Kick | Tone.MembraneSynth | All banks |
| 808 | Tone.MembraneSynth (long decay) | Sub bass across banks |
| Snare | Tone.NoiseSynth (white) | All banks |
| Hi-Hat | Tone.MetalSynth | Closed and open variants |
| Clap | Tone.NoiseSynth (pink) | All banks |
| Crash | Tone.MetalSynth (long decay) | All banks |

Piano samples load from the [Salamander Grand Piano](https://archive.org/details/SalamanderGrandPianoV3) sample set via the Tone.js CDN. If samples fail to load, a triangle-wave PolySynth fallback activates automatically.

---

## Controls

**Pads**: Tap or click any of the 16 pads to trigger the mapped sound.

**Keyboard**: Bottom-to-top mapping using `zxcv`, `asdf`, `qwer`, `1234`.

**Knobs** (drag up/down):
- VOL: Master output volume
- REV: Reserved for reverb (visual only in current build)
- PTCH: Reserved for pitch shift (visual only in current build)

**Song Tabs**: Switch between banks using the tab bar above the pad grid.

---

## Getting Started

No build step. No dependencies to install.

```bash
git clone git@github.com:cgchiraggupta/mpc.git
cd mpc
open index.html
```

Or serve locally for mobile testing:

```bash
python3 -m http.server 8000
```

Then open `http://<your-ip>:8000` on your phone.

---

## Architecture

The entire application is a single `index.html` file. This is intentional — zero build tooling, zero bundling, zero deployment friction. Open the file in any browser and it works.

**External dependencies loaded via CDN:**

| Dependency | Version | Purpose |
|-----------|---------|---------|
| Tone.js | 14.7.77 | Audio engine, instrument synthesis, iOS audio unlock |
| Google Fonts | - | Share Tech Mono (LCD), Bebas Neue (branding) |
| Salamander Grand Piano | v3 | Real piano samples (9 notes, ~700KB) |

**Audio signal chain:**

```
Instrument -> Compressor (-8dB, 4:1) -> Destination
```

---

## Browser Support

Tested on:
- Safari (iOS 15+)
- Chrome (Android, Desktop)
- Firefox (Desktop)
- Edge (Desktop)

Audio context unlocking is handled via `Tone.start()` on user gesture, with a dedicated loading screen to ensure the first tap activates audio properly.

---

## Contributing

Contributions are welcome. See [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) for community guidelines.

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/add-new-song-bank`)
3. Commit with conventional messages (`feat: add Flashing Lights bank`)
4. Push to your fork and open a pull request

---

## Roadmap

- Record and export pad sessions as audio clips
- Add real audio sample support (drag-and-drop user samples)
- Reverb and pitch knob wiring
- Sequencer mode with beat recording
- Additional song banks

---

## License

[MIT](LICENSE)

---

Built by [@cgchiraggupta](https://github.com/cgchiraggupta)
