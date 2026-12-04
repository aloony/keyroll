# Key Roll

Turn any MIDI file into a top-to-bottom "chart" of piano keyboards, so you can learn a piece by looking at which keys to press instead of reading sheet music. Optionally, it listens to your real piano through the microphone and moves on as you play the right keys.

Everything runs in one HTML file in your browser. There is nothing to install and no account.

## What it does

Each keyboard on the page is one moment in the song. The keys you press at that moment are lit and labelled with their note names: **blue for the left hand, orange for the right**. Read down the page, press the lit keys together, then go to the next keyboard.

## Getting started

1. Open `keyroll.html` in a modern browser (Chrome, Edge, Firefox or Safari).
2. Click **Load MIDI…** and choose a `.mid` / `.midi` file. Nothing is bundled, so you have to load one first.
3. Practice with **Play** (hear it) or **Listen** (let it follow you).


## Features

- **Keyboard chart:** 7 octaves (C1–B7), one keyboard per moment, with bar labels. Chords and both hands show on the same keyboard.
- **Hand colours:** with two or more tracks, the first is the right hand and the second is the left. A single-track file is split at middle C.
- **Play:** hear the song with real grand-piano samples and a little room reverb. The page scrolls along and highlights the current keyboard in green.
- **Speed control:** 25%–200%, adjustable while playing.
- **Click to start anywhere:** click any keyboard to play from there.
- **Listen mode:** use the microphone to hear you play. The page moves to the next keyboard when you hit the lit keys, and flashes red on a clearly wrong note. Use the sensitivity slider to adjust for your room, **Skip ›** or the → key to move ahead, ← to go back, and Esc to stop.
- **Hand-written songs:** you can type a short song straight into the `#song` block in the HTML (format documented in the file) instead of using a MIDI file.

## Good to know

- **Internet:** piano sounds are downloaded the first time you press Play. Offline, it falls back to a basic synth tone.
- **Microphone:** Listen mode asks for permission and works best with an acoustic or digital piano in a fairly quiet room. Your audio is analysed locally and never uploaded.
- **Timing:** notes that start within a very short time of each other are grouped onto one keyboard, so very dense or expressive MIDI files can produce many keyboards.
- **Range:** notes outside C1–B7 are shown on the nearest edge key.

## Who it's for

Self-taught pianists, beginners who don't read sheet music yet, and anyone learning a piece from a MIDI arrangement.
