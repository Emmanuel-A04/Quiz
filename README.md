Generating & Editing Music/Audio 🎧

A browser-based audio editor and mini digital audio workstation (DAW), built entirely with vanilla JavaScript and the Web Audio API. Created as a solo Final Year Project at Maynooth University.

## Features

- **Drag-and-drop import** — supports WAV, MP3, OGG, and FLAC
- **Waveform & spectrogram visualization** — powered by WaveSurfer.js
- **Region selection & markers** — select and mark sections of a track for editing
- **Per-track mixer** — independent volume, pan, reverb, and delay controls for every clip in the workspace
- **Real reverb & delay effects** — built from raw Web Audio nodes (ConvolverNode with a generated impulse response for reverb; DelayNode with a feedback loop for delay), not a pre-built effects library
- **Track merging** — select two or more clips and merge them into a single combined track, exported as a downloadable WAV file

## Tech Stack

- Vanilla JavaScript, HTML, CSS
- Web Audio API (AudioContext, GainNode, ConvolverNode, DelayNode)
- [WaveSurfer.js](https://wavesurfer.xyz/) for waveform/spectrogram rendering and region markers
- Tailwind CSS (via CDN) for styling

## Getting Started

No build step required — this runs as static files.

1. Clone or download this repository
2. Open the folder in VS Code
3. Install the **Live Server** extension if you don't have it
4. Right-click `index.html` → **Open with Live Server**

Or simply open `index.html` directly in a modern browser (Chrome/Edge recommended for full Web Audio API support).

## Usage

1. Drag and drop an audio file into the import zone (or click to browse)
2. Click **View** on an imported file to see its waveform and spectrogram
3. Click **Add** to place it in the workspace
4. Use the mixer sliders to adjust volume, pan, reverb, and delay per track
5. Select two or more tracks and click **Merge** to combine them into a single downloadable WAV file

   ## Prerequisites

No installations required to run it — just a modern browser with Web Audio API support (Chrome or Edge recommended for the most reliable spectrogram rendering).

To run locally with live-reload during development:
1. Install [VS Code](https://code.visualstudio.com/)
2. Install the **Live Server** extension (Extensions icon → search "Live Server" → Install)
3. Open this project's folder in VS Code
4. Right-click `index.html` → **Open with Live Server**

## Notes

- WaveSurfer.js and Tailwind CSS are loaded via CDN in `index.html` (through an `importmap` and a `<script>` tag), so an internet connection is required the first time the page loads — there's nothing to `npm install` locally.
- Audio files are imported at runtime via drag-and-drop or the file picker; none are bundled with the repo, so bring your own WAV/MP3/OGG/FLAC files to test with.

