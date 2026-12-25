# Timbre

A sound catalogue and shaper for the phone, built on Strudel. Fork 1 of 3 that feed back into Mouthbox, a groove box.

## How to work
- The owner's working style and the full background live in their private notes repo, not here. Before round 0, attach `lukesherrell-arch/brain-context` (read access) and read `how-i-work.md` and the Timbre section of `areas/music/music-apps.md`. Keep personal details out of this public repo.
- Testing happens on an Android phone in Chrome. Mock-ups before builds; one round at a time, tested on the phone in between.
- Feedback comes by feel: work out the technical fix. Give firm recommendations, short replies, bottom line first. Keep the app calm: no walls of options.

## What it is
- Open the app → a library of every sound, sorted by instrument family. Tap one → it plays a short phrase straight away.
- Then shape it with presets and sliders, save the ones you like to a palette, and export them for Mouthbox later.
- Not a sequencer and not a second Mouthbox: phrases are fixed, there's no arranging.

## Decisions already made
- **Hosting:** a public GitHub Pages site from this repo's main branch, not a claude.ai artifact. Artifacts block fetching from other sites, and Strudel loads its samples from the web.
- **No API key and no live Claude in the app** for now. Shaping is presets and sliders.
- **No hand-built sound packs.** Use only libraries that load straight from the web.
- **Libraries:** Strudel's defaults are the base:
  - General MIDI soundfonts: 128 instruments, about 12 recordings each
  - VCSL: real orchestral and percussion recordings
  - a sampled grand piano
  - 71 drum machines
  - Dirt-Samples: lo-fi, mostly hide it
  - built-in synths

  Add smplr (npm) for what Strudel lacks: electric pianos (Wurlitzer, Pianet, CP80, TX81Z), Mellotron, a Steinway grand with 4 velocity layers, Smolken double bass. Try first whether Strudel can play smplr's hosted samples; if not, smplr plays them. Tone.js's free orchestral set is a reserve if strings or brass sound cheap.
- **Licence:** Strudel is AGPL-3.0, so give this repo an AGPL-3.0 licence. Some sample libraries have unclear rights: never copy audio files into this public repo.

## The app
- **Library:** families (keys, plucked, bass, strings, brass, woodwind, mallets, organs, pads and synths, kits, percussion, world). Re-sort Strudel's flat list by family; put the cryptic Dirt-Samples names in a "lo-fi extras" family.
- **Audition:** a phrase per family, in the instrument's natural range (chords and a run for keys, a groove for bass, a beat for kits, a held chord for pads). It keeps looping while you swipe to the next sound. Global key and tempo. A small keyboard (or pads for kits) to play it yourself. Load a sound only when it's tapped and show progress.
- **Presets**, built once by Claude, offline, in three layers:
  1. Universal moves on every sound: warm, dark, bright, airy, tight, swell, close, roomy, hall, driven, punchy, lo-fi, tape-worn, chorus, wide, reversed. Each with an intensity.
  2. Moves led by measurements: measure each sound's brightness, attack, ring time and range in a script, and only offer moves that make sense from where it starts (no "darker" on an already dark sound).
  3. Instrument-led flavours, from its name and family (piano: felt, honky-tonk, music box, prepared, lo-fi keys; guitar: palm-muted, ambient swell, surf spring; kits: tight, roomy, crushed, boomy).

  Presets live inside each sound and also work as filters across the library ("everything dusty").
- **Sliders:** six macros on every preset (tone dark↔bright, attack, body, space, grit, width), each moving several settings at once, plus a drawer of raw settings.
- **Branch out:** sibling recordings (piano → electric pianos, harpsichord, clavinet; guitar → nylon, 12-string, banjo, sitar). Mandolin isn't in General MIDI.
- **Palette:** saved sounds with a name and their history (base sound, then the moves applied). Hold a button to hear the original.
- **Feedback loop:** keep and bin buttons plus notes, with one Copy button that exports them as text. The owner pastes it into a chat and Claude refines the preset bank in batches.
- **Recipes:** each saved sound is engine-neutral JSON: sample source(s) plus settings in plain units (filter Hz, attack ms, reverb amount and so on), not Strudel code. That way Mouthbox (a claude.ai artifact with its own Web Audio engine) can play it later. Kits need a pad map (kick, snare, hats). Export with a download, and a Copy button as a fallback.

## Build rounds (test on the phone after each)
0. Test page: Strudel's library plays from the site on the phone; try smplr alongside. Set up Pages and the licence. Report load speed and how it sounds.
1. Clickable mock-up of the library and sound screens.
2. Library and audition (start with about 40 sounds), favourites.
3. Presets, sliders, branch out, history, hold to hear the original.
4. Palette, keep/bin export, recipe export.
Later, not here: folding the stock sounds into Mouthbox (stored as that artifact's own files).

## What code can and can't do to a recording
- Convincing: tone, length (staccato to swell, reversed), space, lo-fi, saturation, width, detune, layering with a synth.
- Decent fakes: felt piano, music box, prepared piano, a Wurli vibe.
- Can't: change what the instrument is, or how it was played. Identity jumps mean picking another recording.

## Lessons from earlier music builds
- The phone speaker is mono and lies about bass: offer a Speaker (mono) / Headphones (stereo) switch, mono by default.
- Tune against real audio, not descriptions: measure in scripts here before changing presets.
- Mobile audio starts only from a tap. Keep the first sound fast.

## Git and hand-over
- Commit and push straight to main (Pages deploys from it). Cloud sessions start on a side branch: before the first commit, run `git fetch origin main && git checkout -B main origin/main`.
- After each round, update `HANDOVER.md` here (where it stands, what was said, next round) so the notes repo can pick it up.
