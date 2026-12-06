# Samvad

A robotic hand that signs. Text typed into a mobile app is converted to finger positions and sent to an Arduino-driven hand, so a deaf user can read a message from someone who doesn't know sign language.

*Samvad* (संवाद) means "dialogue".

## Demo

- [Hand signing in real time](working.mp4)
- [Project walkthrough](video%201%20of%20major%20project.mp4)
- [Website and dashboard](website%20and%20dashboard%20vid%20(1).mp4)

## How it works

```
Expo mobile app ──POST /send-letter──▶ Flask API ──serial (9600 baud)──▶ Arduino ──▶ 5 servos (one per finger)
                                                  ◀──── "Gesture received" ────
```

1. The app sends text to the Flask API.
2. Each character becomes a five-value finger pattern (1 = bent, 0 = straight), e.g. `B → [1, 1, 0, 0, 0]`.
3. Patterns go over serial one at a time. The API waits for the Arduino to acknowledge each gesture before sending the next, so letters never overlap.

## Run it

```bash
pip install flask pyserial
python Txttosignapi.py          # API on port 5000
```

Set the serial port in the script (`COM4` on Windows, `/dev/ttyUSB0` on Linux) to match your Arduino. Then:

```bash
curl -X POST http://localhost:5000/send-letter -H "Content-Type: application/json" -d '{"letter": "BAD"}'
```

`texttosign.py` is a command-line version that needs no API.

## What's in the repo

| Path | |
|---|---|
| `Txttosignapi.py` | Flask API and serial bridge |
| `texttosign.py` | Command-line version |
| `samvad expo zip.zip` | Expo (React Native) mobile app |
| `mjrback.zip`, `py_back.zip` | Earlier gesture backend iterations |
| `*.jpg` | Robotic arm build, Figma dashboard and login screens |
| `*.mp4` | Demo videos |

## Status

The mapping currently covers A to E and 1 to 5, enough to demonstrate the full loop from app to hand. Extending it is a matter of adding finger patterns to `sign_language_mapping`. The fuller alphabet needs wrist and thumb rotation, which means more servos.

## Stack

Python, Flask, pySerial, Arduino, servo motors, Expo (React Native), Figma.
