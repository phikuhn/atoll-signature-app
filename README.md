# Atoll Signature — UI/UX Redesign Concept

> *A user-driven design proposal for one of France's finest audio amplifier brands.*

---

## Live Demo

**[→ View the interactive prototype](https://phikuhn.github.io/atoll-signature-app/)**

---

## Why This Exists

I own an **Atoll SDA300**,a French-engineered, hand-crafted integrated streamer-amplifier that sits in a category of its own. The hardware and build quality is exceptional. The engineering inside is world-class. And what actually comes out of it is something else entirely. It's music.

The app that controls it is poorly designed.

After months of daily use, I still hesitate when I need to switch an input. There is no power/standby button. Volume requires multiple taps. Sources and inputs are mixed together in a way that creates constant confusion. And there is no bottom navigation bar, the industry standard for mobile apps, which means the whole navigation logic feels unanchored.

This gap between the product and its companion app is not a minor detail. At this price point, the experience *is* the product. An exceptional amplifier deserves an exceptional interface.

So I decided to think and build one with Claude Design.

---

## Who This Is For

**For the team at Atoll:** This is offered in the spirit it was made, as a gift from a user who genuinely loves what you build. Take it, ignore it, or be inspired by it. Either way, thank you for making these devices.

**For anyone interested in UX design or AI-assisted prototyping:** Feel free to browse the code, fork the repo, or use this as a reference for how a standalone HTML prototype can be structured and shared.

---

## What This Is

This is a **UI/UX design proposal**: 5 interactive screens built as a realistic prototype for the Atoll Signature application. It covers the full core user journey: from powering on the device to browsing a music library, adjusting audio settings, and managing inputs.

This is not a finished product. It is a **vision**, a proposal grounded in real daily use, designed with the specific DNA of Atoll in mind: refined, warm, premium, and distinctly French. Something that actually belongs alongside the hardware it controls.

---

## Design Principles

**1. The experience must match the hardware.**
If you spend this much on an amplifier, every interaction with it should feel considered and effortless. The current app creates friction at every step. This proposal eliminates it.

**2. One-tap for everything that matters.**
Volume, source switching, playback control, all accessible from the home screen without a single extra tap. The home screen *is* the cockpit.

**3. Clarity over completeness.**
Sources and inputs are unified from the user's perspective, even if they are distinct at the engineering level. The user should never have to think about this distinction.

**4. Structure in settings.**
The current app's settings screen is a flat, unordered list of everything mixed together like network, audio, app preferences, system info. This proposal introduces clear hierarchy: each section has a purpose, and nothing shares space with something unrelated.

**5. Atoll's identity, applied digitally.**
The visual direction, dark, warm tones, generous spacing, restrained typography, is a direct translation of what Atoll already stands for in hardware. The interface should feel like it was designed by the same people who designed the amplifier.

---

## The 5 Screens

### 1 — Home

The screen that loads when you open the app. Currently, the existing app's home screen gives no clear sense of context: you don't immediately know where you are or what state the amplifier is in.

This redesign introduces:
- A **power / standby button** — inexplicably absent from the current app
- An **input selector** (top left) for direct switching between coaxial, optical, and RCA inputs, no navigation required
- A **now playing tile** — showing current track, directly on the home screen
- A **volume tile** — one-tap volume control, no sub-menus
- **Quick access tiles** — the user's most-used sources, surfaced immediately; a dedicated "Sources" tile gives access to the full list

### 2 — Sources

A full-screen bottom sheet (slides up from the home screen) listing all available sources. The currently active source is visually highlighted. A **Manage** option allows users to show or hide sources they don't use, keeping the list clean and personal.

### 3 — Now Playing

A focused, distraction-free playback screen. Beyond the standard controls, this screen surfaces the audio metadata that matters to high-end listeners: **file format, codec, and sample rate**. If you're playing a 24-bit/192kHz FLAC through a device of this caliber, you should be able to see it.

### 4 — Library

A unified library and search experience that adapts to the active source. Rather than a generic list, the interface reflects the logic of each service, like Tidal's editorial sections (New Releases, Tidal Rising, Playlists, My Music) render in a layout close to Tidal's own. Same principle for other providers.

Search is integrated directly into the library view. No separate screen, no extra navigation layer. Just access.

### 5 — Device Settings

A fully restructured settings screen, organized into five clear sections:

| Section | Content |
|---|---|
| **App** | Theme, display preferences |
| **Sources & Inputs** | Manage and configure sources |
| **Network** | Wi-Fi, streaming, connectivity |
| **Audio** | EQ, output settings, audio preferences |
| **System** | Firmware version, updates, device info |

No more mixing network settings with audio preferences. Every option lives exactly where you'd expect it.

---

## How It Was Built

This prototype was designed entirely using **Claude Design** the Anthropic's AI-powered design tool, as a UX and design assistant. The full workflow, from initial concept to interactive 5-screen prototype, was completed within Claude's artifact environment and exported as a standalone HTML file.

This project is also a personal exploration of how far AI-assisted UX design can go for real-world product proposals.

---

## Disclaimer

This is an **independent, unofficial, non-commercial** design concept. I have no affiliation with Atoll Electronique. I am just a fan. All Atoll branding referenced here belongs to [Atoll Electronique](https://www.atoll-electronique.com). This project is shared purely as creative feedback from a paying customer.

---

*Made with care, and with a very good amplifier playing in the background.*
