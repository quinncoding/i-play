# i-play

Play a piano or acoustic guitar **in the air**. Your webcam tracks your hands: tap a fingertip down through an on-screen key to play it. Pick chords with your left hand, play the melody with your right, sing along, and record it as video or audio.

One HTML file. No install, no account, no server code. Video and audio stay in your browser.

**Live demo:** [i-play.pages.dev](https://i-play.pages.dev/)

## Quick start

1. Download `i-play.html`.
2. Serve it locally (browsers allow camera access only on `localhost` or HTTPS):

   ```bash
   cd path/to/folder
   python3 -m http.server 8000
   ```

3. Open <http://localhost:8000/i-play.html> in Chrome or Edge, click **Start with camera**, and allow access.

No camera? Click **Use mouse and keyboard**. Touch screens work too.

Tip: sit back so both hands are in view, with some light on them.

To share it, host the file on any static HTTPS site (GitHub Pages, Netlify, Cloudflare Pages). Google Apps Script will not work: it blocks camera and mic.

## Features

- **Piano** (2 to 5 octaves) and **acoustic guitar**.
- **Left-hand chords.** The left side becomes six chord pads (I ii iii IV V vi in any major key). The right hand plays over them. Keys `1` to `6` also pick a chord.
- **Finger chords.** Press one finger of your left hand to pick a chord: pinky = 1, ring = 2, middle = 3, index = 4, thumb = 5 or 6 (by its position). The most pressed finger wins.
- **Guitar styles** (with chords on): one finger per string (default), pick a string, strum, arpeggio, fingerpicking, waltz, ballad.
- **Learn a song.** Notes fall onto the keys, and you get a score.
- **Recording.** Video + audio or audio only, with your voice from the mic. Saves as `.mp4` or `.webm`.
- **Sound panel.** Warmth, reverb, echo and room size.

Computer keys: `A S D F G H J K L ;` play piano (`W E T Y U O P` are sharps). `A S D F G H` play guitar strings. If notes are missing or doubling, change **Sensitivity**.

## Recording and singing

1. Tick **Mic (sing)**, choose **Video + audio** or **Audio only**, press **Record**.
2. Play and sing, press **Stop**, preview, then **Download**.

If the instrument covers your voice:

- **Default mix.** The instrument is recorded lower than you hear it and drops a further 6 dB while you sing. Use headphones. Adjust **Mic volume** and **Instrument** (Sound panel).
- **Instrument via mic.** Records everything through the mic only, so it sounds like the room. Use speakers, not headphones. To make the instrument quieter, lower your speaker volume or move the speakers away.

## Tech stack

| Layer | Technology |
| --- | --- |
| App | Plain HTML, CSS and JavaScript. No framework, no build step, no npm. |
| Hand tracking | [MediaPipe Tasks Vision](https://developers.google.com/mediapipe/solutions/vision/hand_landmarker) HandLandmarker, loaded from a CDN, running in the browser. |
| Graphics | HTML Canvas 2D |
| Sound | Web Audio API. Piano from oscillators, guitar from Karplus-Strong string synthesis, reverb and echo generated in code. No audio files. |
| Camera, mic, recording | `getUserMedia`, `MediaRecorder` |
| Storage | `localStorage` (sound settings only) |

## Architecture

All input ends in the same `pressKey` / `releaseKey`, so sound, visuals and scoring behave the same for fingers, mouse, touch and keyboard.

```
Webcam ─► HandLandmarker ─► processHands() ──┬─ fingertip taps
                                             └─ finger chords (left hand)
                                                       │
Mouse / touch / keyboard ──────────────────────────────┤
                                                       ▼
                                          pressKey / releaseKey
                                  ┌────────────────────┼──────────────────┐
                                  ▼                    ▼                  ▼
                           Web Audio synth      Visuals (canvas)     Learn scoring
                                  │
              master ─► warmth ─► dry + reverb + echo ─► speakers
                  └────► recording mix (+ mic) ─► MediaRecorder ─► file
```

| Part | Job |
| --- | --- |
| Hand input | Detects a fast downward fingertip movement, ignoring whole-hand movement. |
| Finger chords | Scores how far each finger is pressed below the others and picks the most pressed one. A threshold, margin and short hold ignore twitches. |
| Audio engine | Piano and guitar voices, effects chain, and a separate recording mix. |
| Guitar logic | Open and barre chord shapes, right-hand styles, per-string muting. |
| Draw loop | One `requestAnimationFrame` loop runs detection on new video frames, then draws. |

`window.iPlay` exposes a few internals for console testing.

## Known limits

- Tracking depends on lighting and camera angle. Hidden fingers can be missed.
- Camera mode needs internet for the hand model and fonts. Mouse and keyboard mode needs no camera.
- Instruments are synthesized, not sampled, so they sound approximate.
- Chords are major-key triads only (no sevenths or minor keys).
- Finger chords need the palm facing the camera with fingers up. Slide your hand slightly left or right to switch between chords 5 and 6.
- Your voice is recorded without reverb or echo, to avoid feedback.
- Keep the tab visible while recording video, or the picture freezes.
- Phones: touch play should work, but it is untested. The camera needs an HTTPS link, and landscape works best.

## Built with AI

This project was designed and directed by me and built together with an AI coding companion: **Claude** (by Anthropic), working inside **[Cursor](https://cursor.com)**. Claude wrote and tested most of the code from my ideas and feedback, and I decided what to build and how it should feel to play.
