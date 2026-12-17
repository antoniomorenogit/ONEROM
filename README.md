# ONEROM

**Turn a sound you hear in a recording into an instrument you can play.**

ONEROM is a sample-based instrument for producers who know what sound they want but don’t know which synth, preset or drum kit made it. Start with a reference track, a short clip or a one-shot. Find the moment that catches your ear, play it in a new key and shape it into something that fits your own production.

The long-term goal is to make a reference recording a starting point for sound design. The first working prototype focuses on one part of that workflow — turning a selected region of audio into a playable, exportable sample.

## A producer’s workflow

Imagine a record opens with a pitched bell. You want to write a different melody with that texture.

1. **Find the sound.** Load the recording and locate a clean bell hit in the waveform.
2. **Define the instrument.** Move the start point just before the attack and the end point into the decay. A short selection gives you a percussive hit. A longer selection preserves more of the room and tail.
3. **Play a new part.** Audition the slice across an octave and transpose it to fit your track.
4. **Take it into a session.** Export the selected sound as a WAV and load it into a sampler or audio track in your DAW.

If a kick overlaps the bell, the current sampler plays both. Separating those sounds is a distinct engineering problem and a focus of future development.

## Current prototype

This document describes the local development prototype and the planned instrument. The source code is not included here. The prototype uses the Web Audio API and generates a plucked tone for testing without an external sample pack.

| Component | Implementation |
| --- | --- |
| Audio input | Browser-supported mono or stereo files up to 50 MiB and three minutes |
| Waveform | 800 peak-amplitude windows from the first channel, with the selected region highlighted |
| Region selection | Start and end controls in increments of 0.1% of the clip, with time readouts in seconds |
| Instrument | 13 chromatic keys, up to eight simultaneous one-shot voices and ±12 semitones of global transposition |
| Playback | Variable-rate resampling with short gain ramps to reduce clicks at slice boundaries |
| Export | Offline rendering to 16-bit PCM WAV, preserving the decoded channel count and sample rate |
| Privacy | Audio stays in browser memory. No account, server or audio upload is required |

## How the audio engine works

### Decode and select

The browser decodes the source into an in-memory `AudioBuffer`. The waveform is a lightweight visual summary of that buffer. Playback and export read the underlying audio, so display resolution does not determine audio quality.

The selection controls map to a half-open frame range `[start, end)`. The engine clamps the range to the buffer and keeps at least one frame. Editing the boundaries leaves the original samples unchanged.

### Map a slice to notes

Each key press creates an independent `AudioBufferSourceNode` and `GainNode`. The engine adds the key’s semitone offset to the global transpose setting and calculates the playback rate using equal temperament.

```text
semitones     = key offset + transpose
playback rate = 2 ^ (semitones / 12)
duration      = selected frames / (sample rate × playback rate)
```

At zero transpose, the first key plays the slice at its recorded pitch. The key labeled C4 is a mapping reference, not a claim that the source is tuned to C. Playing one octave higher doubles playback speed and halves the duration. This behavior works well for classic sampler effects but can shorten a sustained note or change the character of a vocal.

Each voice fades in and out over at most four milliseconds. When a ninth voice starts, the oldest active voice stops.

### Render and export

Playback and export share the same scheduling function. An `OfflineAudioContext` renders the selected region at the global transpose setting. The encoder interleaves the channels, clamps sample values and writes a RIFF/WAVE header followed by signed 16-bit PCM data.

Export produces a single transposed sample. It does not record a keyboard performance or export a multisample instrument.

## Development roadmap

The next milestones address different kinds of source material. Each has a concrete listening or engineering test.

| Milestone | Planned work | Acceptance check |
| --- | --- | --- |
| Precise slicing | Waveform zoom, transient detection, sample-level trim and zero-crossing suggestions | Cut a single snare from a long loop without losing its attack or including the next hit |
| Tuned instruments | Estimate the fundamental frequency of pitched sounds, expose confidence and allow manual root-note correction | A known A3 sample plays at 440 Hz when triggered at A4. Unpitched drums can bypass detection |
| Expressive playback | MIDI note input, velocity, note-off handling, amplitude envelopes and crossfaded sustain loops | Hold a short bell sample across several beats and release it without an audible discontinuity |
| Sound isolation | Evaluate source separation and time-frequency masking for overlapping instruments | Compare the isolated result with the original mix and a known clean stem for bleed, artifacts and lost transients |
| Sound variations | Explore independent pitch and duration control, filtering and envelope presets | Create contrasting versions of one sound while keeping the original available for comparison |
| Kits and recall | Save source references, region boundaries, tuning and modulation settings in a versioned instrument format | Reopen a saved kit and reproduce its mappings without destructively editing the source |
| DAW integration | Separate the audio engine from the interface and evaluate native plug-in formats | Restore an instrument inside a saved session and render the same notes during an offline bounce |

## Engineering priorities

- **Keep the instrument responsive.** Decode files and analyze sounds outside the note-trigger path. Future model inference should finish before the resulting sample is mapped to keys.
- **Keep the producer in control.** Treat detected boundaries, pitch estimates and separated audio as editable suggestions. Always offer a way to audition the original.
- **Preserve the source.** Store edits as parameters until render time. Keep the original recording available for new slices and variations.
- **Measure the musical tradeoffs.** Test with isolated drum hits, sustained notes, vocals and dense mixes. Listen for softened attacks, pitch drift, unwanted bleed and clicks alongside timing and memory measurements.

## Scope and limitations

ONEROM currently samples existing audio. It does not identify the exact preset used in a recording, reconstruct a synthesizer patch or isolate an arbitrary instrument from a finished mix. MIDI input, machine-learning models and native DAW plug-ins are planned work.

Use recordings you own or have permission to sample. Processing a recording does not grant rights to distribute the resulting audio.

---

**Antonio Moreno** · Denver, Colorado  
Computer Science · University of Colorado Denver
