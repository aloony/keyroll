# Key Roll

Single-file web app (`keyroll.html`): HTML + CSS + vanilla JS in one IIFE. No build, no dependencies, no tests. Open the file in a browser to run it.

## Rules
- The app ships with **no built-in song**. The user must load a MIDI first. Don't re-embed one.
- Keep it one file with no framework or build step.

## Layout of keyroll.html
- Top: CSS (`:root` color tokens, `.row` chart styles, `.row.now` / `.row.wrong` states).
- `#defs` holds the shared keyboard SVG; each row only draws lit keys via `keyboardSVG(step)`.
- `#song` is an optional hand-written song block, parsed by `parseSong`. Empty by default.
- Script sections, in order: keyboard drawing, song sources (`parseSong`, `parseMidi`), chart (`render`), piano sound (Salamander samples from tonejs.github.io, with an oscillator fallback), playback, Listen mode, loading.

## Data model
A step is `{ t, left: [midi], right: [midi], notes: [{ m, dur, vel }] }`. `parseMidi` groups notes starting within `ppq/16` ticks into one step. Hands: the first track is right and the second is left; a single track splits at MIDI 60. Chart range is MIDI 24–107.

## Listen mode
Uses the mic with an FFT analyser. For each expected note it looks for a sudden level rise (`RISE_DB`) that keeps ringing (`CONFIRM_MS`). Notes below MIDI 45 are measured at their 2nd harmonic. Overtones of expected or previous notes are ignored when deciding "wrong". This is heuristic, so tune the constants with real piano input.
