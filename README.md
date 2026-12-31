# AIR GUITAR AI — 3D Gesture Guitar (MVP)

## Run it
1. Open the deployed site in Chrome (or serve this folder locally).
2. Click **Enable camera & play** and allow camera permission.
3. Keep both hands visible in good lighting.

For local use, run `py -m http.server 8000` and open `http://localhost:8000`.

Internet is required because Three.js and MediaPipe Hands are loaded from jsDelivr CDN.

## MVP features
- Three.js 3D acoustic-guitar visual.
- Webcam hand landmark tracking through MediaPipe Hands.
- On-screen hand skeleton overlay.
- Gesture-triggered synthesized plucked-string chord audio.
- Chord bank, mute, sensitivity, camera start/stop and recalibration controls.

## Prototype mapping and limitations
- Left-hand finger count selects a chord; this is not true fretboard fingering recognition.
- Right-hand vertical movement triggers up/down strumming.
- Handedness assignment depends on MediaPipe labels and camera orientation and may need calibration.
- Audio is synthesized, not recorded acoustic-guitar samples.
- Camera access requires HTTPS or localhost.

## Next milestones
1. Guided two-hand calibration and robust handedness assignment.
2. Virtual fretboard coordinate mapping and actual chord-shape recognition.
3. Six string lanes and velocity-sensitive strumming.
4. Licensed multi-sample acoustic guitar audio and latency tuning.
5. Practice mode with chord progression and timing feedback.
