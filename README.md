# धुन (Dhun)

*Dhun* means tune. Stretch colourful strings in the air with your hands, then play them. It runs in the browser with a webcam, or with a mouse or touch.

**[Try it live](https://anandsuraj.github.io/air-strings/)**

## Play

| Do this | What happens |
|---|---|
| Pinch with both hands, pull apart, let go | A string stays in the air. Longer is lower |
| Flick a fingertip across a string | It plays. Faster is louder and brighter |
| Pinch the end of a string and move | Stretch it to a new note. Close it up to delete it |

Hold one hand up and still for about a second:

| Show | What happens |
|---|---|
| 1 finger | Strums every string |
| 2 fingers | Changes the colours |
| 3 fingers | Beat on or off |
| 4 fingers | Follow-the-light game |
| 5 fingers | Makes five tuned strings |
| Fist | Clears the screen |

**Keys:** `0`–`5` gestures · `Space` loop · `R` record video · `S` sound · `M` scale · `V` hide camera · `K` copy link · `Z` undo · `C` clear · `H` guide · `L` log

## Features

- Four sounds computed in code, with no samples: Harp (Karplus-Strong), Crystal, Marimba and Tanpura
- Five scales: Dreamy, Bhoopali, Malkauns, Shivranjani and Blues
- A looper that lines up with the beat when the beat is on
- Video recording with the instrument's own sound, without using the microphone
- Links that open your exact strings for someone else

## Run it locally

```bash
python3 -m http.server 5177 --bind 127.0.0.1
```

Open http://localhost:5177. Everything is in `index.html`; there is no build step.

## Privacy

Hand tracking runs in your browser and the camera video is not uploaded. The page downloads the MediaPipe library from jsDelivr and the hand model from Google when you start the camera. The landing page loads its fonts from Google Fonts.

## Credits

Inspired by a reel by yurii17k and by [Strandlight](https://github.com/mipuxen/strandlight). Hand tracking by [MediaPipe](https://ai.google.dev/edge/mediapipe/solutions/vision/hand_landmarker).
