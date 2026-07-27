# Neon Voice Visualizer

A single-file, dependency-free music visualizer that reacts to your voice and
audio peaks from a `.wav` file. Dark background, thin neon lines that expand and
contract with the sound.

## Use it

Open `index.html` in any modern browser (Chrome, Firefox, Edge, Safari), then:

- Click **Load .wav** — or drag & drop a `.wav` file anywhere on the page.
- Playback starts automatically. Use **Play / Stop** or the **Space** bar.
- Adjust **Sensitivity** to make the reaction stronger or calmer.
- Click **Export MP4** to record the visualization as a video. The track
  replays from the start while the canvas + audio are captured in real time;
  when it ends (or you click **Stop & Save**), the video downloads
  automatically as `<name>-neon.mp4`.

> **Note on formats:** MP4 (H.264/AAC) export requires a browser whose
> `MediaRecorder` can encode MP4 — current Chrome, Edge, and Safari can.
> On browsers that can't (e.g. Firefox), the button reads **Export WebM**
> and saves a `.webm` instead.

No install, no server, no build step. Everything runs locally in the browser —
your audio never leaves your machine.

## How it reacts

- **Web Audio API** decodes the WAV and runs a 2048-point FFT in real time.
- The spectrum is split into **bass / mid / treble** bands; voice energy
  (low-mid) drives most of the motion.
- A fast **RMS + onset detector** on the waveform catches sudden **peaks** and
  fires radiating neon bursts.

## What you see

- A **rotating 3D wireframe cube** of thin neon lines — three nested cubes,
  actually: the outer rides the bass, the middle the mids, the inner the
  treble, each expanding and contracting with its band.
- The cubes **counter-rotate**, and their edges **wobble with the live
  waveform** for organic motion.
- **Peak bursts** — rays that shoot out from the cube's corners on strong
  transients.
- A **core glow** that pulses with overall loudness.

Built with plain HTML5 Canvas + the Web Audio API. No external dependencies.
