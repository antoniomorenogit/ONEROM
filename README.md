# ONEROM
**ONE RATE OF MEDIA**

> Any sound you've ever heard. Now playable.

ONEROM is a virtual instrument in development for producers who can hear the sound they want but don't know how to make it. Bring a finished song, a recording or a folder of old samples. Describe what caught your ear. The goal is to give you an instrument you can play, inspect and change.

**Project status** · This repository contains the design and technical roadmap. The local prototype supports manual sampling, WAV export and experimental sample-pack search. Automatic isolation, preset recognition, instrument reconstruction, generated variations and DAW integration are development goals. No plug-in download is available yet.

## Two ways to start

### “Give me the bass from DAISIES.”

Imagine loading Justin Bieber's *DAISIES* and pointing to the section where the bass sounds right. ONEROM should isolate the bass, study how the notes start, sustain and decay, and build a playable version. You write a new bass line on a MIDI keyboard instead of replaying the original phrase.

Then ask, **“Make it warmer, shorten the release and give it more distortion.”** The instrument should expose the filter, envelope and drive changes so you can hear each edit, adjust it or undo it.

### “Here’s my old drum pack. Give me more like this.”

Start with a folder of kicks, snares and hats. Pick a favorite snare and ask for the same crack with a tighter tail. ONEROM should give you three distinct choices.

- **Find similar** searches your existing library and shows the original file behind each result.
- **Refine** edits the selected sound while preserving the original. Keep the attack, reduce the ringing or reshape the low end.
- **Generate** creates new variations that share the qualities you chose. Lock the transient and explore different bodies and tails.

Level-matched previews let you judge whether a change actually improves the sound. Save the best results together as a kit.

## From a recording to an instrument

| Stage | Proposed approach | What the producer gets |
| --- | --- | --- |
| Select | Use a prompt, a time range or an example sound to identify the target. | A specific sound to work on, even if its source is unknown. |
| Isolate | Separate stems, then refine the target with time-frequency masks. Skip separation for clean one-shots. | Solo, original mix and residual previews so bleed is audible. |
| Analyze | Track pitch, harmonics, noise, transients, amplitude and filter envelopes, modulation and stereo width across notes. | A description of what stays consistent and what changes with pitch or intensity. |
| Identify | Compare the sound with indexed presets and reference renders at multiple pitches and velocities. | Ranked candidates with confidence and a way to audition each match. |
| Reconstruct | Fit an editable synth patch, build a multisampled instrument or combine synthesis with recorded attacks and modeled textures. | A playable instrument with controls suited to the source. |
| Perform | Map notes, velocity, loops and expression to MIDI. Save the instrument state with the session. | A new performance that follows the producer's playing. |

### How to choose a reconstruction method

A sustained synth bass may be well described by oscillators, a resonant filter, envelopes and saturation. Inverse synthesis means adjusting those parameters, rendering the candidate patch and comparing it with the target. A useful patch should also sound convincing on notes that were held out of the fitting process.

A piano or vocal texture may need several recorded regions across its range. A hybrid instrument could preserve the original attack and synthesize the sustain. Where the recording contains only one pitch, the interface should distinguish observed notes from estimated ones.

**Preset identification and sound reconstruction answer different questions.** A catalog match can suggest which preset made a sound. Processing and overlapping instruments can make the exact source ambiguous. ONEROM should report uncertainty and still let the producer audition a reconstruction.

## Local prototype

The first build uses JavaScript and the Web Audio API. A producer can load mono or stereo audio, select a waveform region, play it across 13 chromatic keys and export a 16-bit PCM WAV. The sampler supports eight simultaneous voices and ±12 semitones of transposition.

The playback engine reads the selection from an audio buffer and applies short fades at the boundaries. Each semitone changes playback rate by a factor of `2^(1/12)`. Playing an octave higher halves the duration. Independent pitch and timing control will matter for sustained instruments.

### Experimental “more like this” search

The local build compares a reference one-shot against up to 100 selected files and returns the five nearest matches. It measures attack timing and energy duration in 10 ms frames, then compares normalized autocorrelation at nine lags to capture aspects of spectral shape. A weighted distance ranks the candidates without using filenames. Load any match into the sampler or restore the reference.

This baseline compares the full first channel of each file, including the reference. It accepts short clips up to ten seconds, with an 8 MiB limit per candidate. Synthetic tests check gain invariance, nearby tone ranking, decay sensitivity and silence handling. Listening tests on real packs are still needed. Search retrieves existing files. It does not generate audio.

The sampler tests cover pitch ratios, slice boundaries, stereo interleaving, clipping and WAV headers. A manual slice still contains every sound in that time range.

## Development milestones

1. **Sample-pack search.** Rank one-shots by measurable acoustic features. Compare recommendations with producers' blind listening choices and a same-category baseline.
2. **Editable sound design.** Preserve a chosen attack while changing the body or tail. Compare the original and each variation at matched loudness.
3. **Bass reconstruction.** Start with known synth patches and clean notes. Compare held-out pitches, envelope shape and harmonic balance before introducing full mixes.
4. **Reference-track isolation.** Mix known stems, recover the target and listen for missing transients, bleed and artifacts. Compare reconstructions from clean and separated inputs.
5. **Playable plug-in.** Test MIDI response, patch recall and offline rendering in a DAW. Keep expensive analysis outside the real-time audio callback.

## Source material

Use recordings and packs you have permission to process. Keep source files, library matches and generated variations distinguishable. Exporting a sound does not change the source material's license.

---

**Antonio Moreno** · Denver, Colorado  
Computer Science · University of Colorado Denver
