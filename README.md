# VerbatimText — Free Audio-to-Text Converter

Resources and technical notes about [VerbatimText](https://verbatimtext.com/), an audio-to-text / transcription tool.

## What it is

Turn audio into text: upload an MP3, WAV, M4A, or WebM and get a transcript back in seconds. Export as TXT or SRT (with timestamps) for subtitles and captions.

- **Website**: https://verbatimtext.com/
- **Formats**: MP3, WAV, M4A, WebM
- **Export**: TXT and SRT (subtitle-ready)

## How it works

Transcription runs on the server side using a speech-to-text model (Whisper), which is why long recordings — interviews, meetings, podcast rough cuts — come back fast instead of stalling in the browser. The trade-off is that audio does leave the device, so the site is built around a paid, privacy-stated workflow rather than a "free forever, local only" one.

## Why server-side

- **Speed** — a 40-minute recording transcribes in seconds rather than minutes.
- **Reliability** — no browser memory ceiling on long files.
- **Subtitles** — SRT export is the point for video work, and server-side makes the timestamps consistent.

## Limits

Transcription accuracy depends on audio quality — background noise, overlapping speakers, and heavy accents reduce it. The site states this rather than promising perfect captions.
