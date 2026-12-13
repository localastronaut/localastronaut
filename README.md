# `@localastronaut`

I build software in San Diego, mostly by myself, mostly with AI tools at my elbow. Two things get nearly all of it right now: **[Ferric](https://ferric.works)**, a family of music instruments for the Mac, iPhone and iPad, and the **[San Diego Institute of Technology](https://sandiegotech.org)**, a nonprofit school I'm building in the open.

---

## Ferric — instrument works

**[ferric.works](https://ferric.works)** · [all six on the App Store](https://ferric.works/downloads/) · [the engines, explained](https://ferric.works/engines/) · [SDK (MIT)](https://github.com/ferric-works/sdk)

Ferric is my main project. Six music apps that each do one job, built the way hardware is built: one labelled panel, no menus, no account, no subscription. Put together they make a small recording studio that fits in a pocket and opens the same way on a Mac.

The idea underneath it: **these are instruments, not apps.** A good instrument remembers what your hands did at 2 a.m., gives the same result for the same gesture so you can learn it, and lets you push every control past where the designer meant it to stop. Nothing on the panel exists for decoration. If a light is green, something is actually in tune or actually sounding.

| | Instrument | What it is |
|---|---|---|
| **R-4** | [Ferric Studio](https://apps.apple.com/app/id6834982844) | A four-track tape recorder with drums, bass, guitar, synth and effects built in. The deck the rest of the family records into. |
| **J-17** | [Ferric Synth](https://apps.apple.com/app/id6834982962) | A four-voice polysynth on one page of faders. Four sources, one of which is any recording you own, so the sound is one nobody else has. |
| **P-16** | [Ferric Drums](https://apps.apple.com/app/id6834983167) | A sixteen-pad sampler and drum machine: banks, chop, pitch and speed, real-time pattern recording. |
| **D-65** | [Ferric FX](https://apps.apple.com/app/id6834983300) | A guitar amp and pedalboard. One amp modelled deeply instead of a menu of fifty. |
| **T-2** | [Ferric Key](https://apps.apple.com/app/id6799750464) | A tuner that also teaches the neck: every place a key lives on guitar and piano, plus oud tunings and maqamat. |
| **L-1** | [Ferric Library](https://apps.apple.com/app/id6834983352) | One shelf for every sample, loop, memo and patch you own. It reads key and tempo on the device and works on plain folders. |

All six are free. Later on there will be things to buy (patches, sample packs, pedals), bought once and kept. Everything you need to play and record stays free.

### What's under the panel

- **Real DSP, written from the circuit.** D-65's head is the AB763 tone stack as a closed-form transfer function, bilinear-transformed, so treble and bass interact the way the real circuit does. It also has a bright cap that fades as volume rises, a spring tank that overdrives, bias tremolo and 6V6 sag. J-17 runs polyBLEP oscillators into a cascaded state-variable filter and a stereo chorus. P-16 keeps a prewarmed pool of 16 voices so a pad fires on touch-down. No web views anywhere: SwiftUI on top, AVAudioEngine and hand-written render code underneath.
- **Every instrument is also a plugin.** Five of the six carry an AUv3 Audio Unit, listed by model number (D-65, J-17, P-16, R-4, T-2) in Logic, GarageBand and Ableton. One codebase covers iPhone, iPad, Mac and the plugin. Each AU change goes through a validation routine before it ships.
- **One family, one set of shared parts.** The tape transport, the library, the MIDI clock and the welcome screen exist once, in a shared parts drawer, and a script stamps them into each app. A `doctor` script checks the whole bench before anything gets built. Apps pass sound to each other two ways: a crate on the device for "take this loop now", and an iCloud library for "find this again next month".
- **Plain files, no lock.** Recordings are WAV, exported uncompressed at Float32/48k. Patterns are standard MIDI. Presets are readable files in ordinary folders. No telemetry, no licence check, no network needed. Audio never leaves the device.
- **Open where it helps.** The [Ferric SDK](https://github.com/ferric-works/sdk) is one JSON file that puts a hardware machine on Ferric Library's shelf. The [engines paper](https://ferric.works/engines/) documents the pitch tracker, key and tempo detection, and the amp and tape models, with measured accuracy. [How to make music with Ferric](https://ferric.works/learn/) is eleven lessons with exercises that run in the browser.

### Where it is

Six apps went from first commit to the App Store over the second half of 2026, with Mac downloads alongside them. Since then the work has been about getting a song finished: patterns that move between instruments as MIDI, and Ferric Studio becoming the place to start. Ferric is a one-person shop. If you make music on a phone or a Mac and something gets in your way, [support@ferric.works](mailto:support@ferric.works) reaches me.

---

## San Diego Institute of Technology

**[sandiegotech.org](https://sandiegotech.org)** · [the open degree](https://learn.sandiegotech.org) · [Lectio](https://sandiegotech.org/lectio/) · [the Daily](https://daily.sandiegotech.org)

**SDIT** is a nonprofit in San Diego building a four-year college for art and technology. It's being built in public, one piece at a time:

- **[The open degree](https://learn.sandiegotech.org)**: a BA in Technology anyone can take today. Two foundation years are the same for everyone (the artist learns engineering, the engineer learns art), then a concentration in Media, Design or Engineering. It's forty-four courses, and every one ends in something you made. To take it, [fork the repo](https://github.com/sandiegotech/sdit), work in the browser, and your answers save back to your own GitHub.
- **[Lectio](https://sandiegotech.org/lectio/)**: the great books of the Western canon in clear modern English, with the original and the historical translations a tap away. *The Iliad*, *Meditations*, *Hamlet*, *The Republic*, the *Tao Te Ching*, *The Divine Comedy*.
- **[The Daily](https://daily.sandiegotech.org)**: a weekly letter from the Institute.
- **SDIT Tools**: small, free, open-source apps for attention, privacy and taste. [Focus](https://github.com/localastronaut/Focus) is a deep-work timer for iOS and macOS. [Scope](https://github.com/localastronaut/Scope) is a system-health menu-bar utility for macOS. [The Gallery](https://github.com/localastronaut/Gallery) puts one artwork at a time on Apple TV, with music from its moment. Shade, a privacy suite, and Gloss, a reading companion, are in progress.

There's room for people who want to be part of it. If you'd like to build, teach, study, or just hear where it's headed, I'd love to hear from you.

**Reach out → [brandon@sandiegotech.org](mailto:brandon@sandiegotech.org)**

---

## Other projects

Smaller things, side projects and experiments, some finished and some not.

- **[World of Crystal Nights](http://crystalnights.io)**: an immersive web experience.
- **[Harvard CS Classics](https://localastronaut.github.io/harvard-cs-classics/)**: a resource for collaborative paper research.
- **[Portfolio](https://localastronaut.github.io/portfolio/)**: a few design projects I've worked on.
- **[Mappa Mentis](https://github.com/localastronaut/mappa-mentis)**: an experiment, an exploration game set on a map of the mind.

---

<details>
<summary><b>How I build</b></summary>

<br>

Almost all of this is built with AI coding tools, mostly Claude Code, plus Codex and a little Grok. The card below is drawn from my own logs and updates itself. It shows which tools I use and when.

![AI model usage](./ai-token-stats.svg)

<sub>Coding usage only. <a href="./scripts/generate-token-stats.py">The script</a> reads my local logs and publishes aggregate counts only, never prompts or code.</sub>

</details>
