Two things I'm excited about right now: [Ferric](https://ferric.works) and the [San Diego Institute of Technology](https://sandiegotech.org).

## Ferric

I love making music, and I wanted a way to bring my instruments with me when I travelled. That's where the idea came from. It started as a simple tuner and turned into an entire suite of music instruments and a recording studio on your phone.

The big challenge was making one app that runs on both iPhone and Mac, adapts its UI to each, and performs seamlessly across both.

| | | |
|---|---|---|
| **Studio** | a four-track tape recorder | [App Store](https://apps.apple.com/app/id6834982844) |
| **Synth** | a polysynth on one page of faders | [App Store](https://apps.apple.com/app/id6834982962) |
| **Drums** | a sixteen-pad sampler and drum machine | [App Store](https://apps.apple.com/app/id6834983167) |
| **FX** | a guitar amp and pedalboard | [App Store](https://apps.apple.com/app/id6834983300) |
| **Key** | a tuner that teaches you the neck | [App Store](https://apps.apple.com/app/id6799750464) |
| **Library** | one shelf for every sample and loop you own | [App Store](https://apps.apple.com/app/id6834983352) |

They're all free on the App Store. Right now I'm working on building tools to integrate with them, starting with the [Ferric SDK](https://github.com/ferric-works/sdk).

## San Diego Institute of Technology

A nonprofit college for art and technology in San Diego, built in the open.

- **[The degree](https://learn.sandiegotech.org)**: a four-year BA in Technology, open to anyone. Forty-four courses.
- **[Lectio](https://sandiegotech.org/lectio/)**: the great books in plain modern English. [Source](https://github.com/sandiegotech/Lectio).
- **[The Daily](https://daily.sandiegotech.org)**: a weekly letter.
- **[Website](https://github.com/sandiegotech/website)**: source for sandiegotech.org.

Contact: [brandon@sandiegotech.org](mailto:brandon@sandiegotech.org)

## Other stuff I'm working on

- **[The Gallery](https://github.com/localastronaut/Gallery)**: Apple TV. One painting at a time, with music from when it was made.
- **[Focus](https://github.com/localastronaut/Focus)**: iPhone and Mac. A timer for deep work.
- **[Scope](https://github.com/localastronaut/Scope)**: Mac. System stats in the menu bar.
- **[Dear Tomorrow](https://localastronaut.github.io/dear-tomorrow/)**: browser game. Run an art house in Oceanside.
- **[World of Crystal Nights](http://crystalnights.io)**: browser game with a soundtrack.
- **[Harvard CS Classics](https://localastronaut.github.io/harvard-cs-classics/)**: web. Read and annotate classic computer science papers together.

## Portfolio

- **[Studio](https://localastronaut.github.io/studio/)**: my site. What I'm working on and how I make it.
- **[How I Code](https://localastronaut.github.io/studio/how-i-code.html)**: a plain-English guide to the tools I use and how I organize a project.

## How I code

Software has changed drastically. The last few years have changed how I create things and given me more opportunity to really bring my ideas to life. I was never that great of a software engineer, so these tools have given me some cool opportunities, and hopefully I can show others how to make the most of them as well.

The open projects here are MIT licensed, so you can run them or use one as the base for your own app.

**Run one**

```sh
git clone https://github.com/localastronaut/Focus.git
cd Focus
open Focus.xcodeproj
```

Then press Run in Xcode. The Swift apps need a Mac with Xcode. The browser games have no build step: open `index.html`. Each repo's README has its own steps under "Run it".

**Use one as a base**

1. Fork the repo, or download it as a ZIP from the green Code button.
2. Rename the app and change the bundle ID in the project settings.
3. Open it with an AI coding tool and tell it what you want to change.

I mostly use Claude Code, plus ChatGPT's Codex, and lately a lot of Grok. This card is drawn from my own logs and updates itself.

![AI model usage](./ai-token-stats.svg)

<sub>Coding usage only. <a href="./scripts/generate-token-stats.py">The script</a> reads my local logs and publishes counts only, never prompts or code.</sub>
