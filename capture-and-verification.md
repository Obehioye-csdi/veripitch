# VeriPitch Capture and Verification (draft v0.2)

## At the match
| Role | Equipment | What happens |
|---|---|---|
| Wide camera | Android phone on a 6 m pole at the halfway line | Records the whole pitch for the full match, unattended |
| Ball camera | Android phone on a gimbal or monopod | An operator follows the ball, so whoever has it is in close-up |
| Tagger | Android phone on the sideline | Taps the shirt number of a featured player each time they get the ball |

All three phones join one match session by scanning a QR code, which gives them a shared match clock.

## Sealing at capture
- Video is recorded only inside the VeriPitch app, never in the phone's gallery. It is kept in the app's private storage on the phone, which the gallery and other apps cannot open, until it is uploaded. Once the server confirms the upload, the phone copy is deleted.
- The app seals the video in short segments while recording, using the open C2PA content-provenance standard. The seal records who filmed, on which device, when, where, the match ID and the camera role.
- Any later cut, speed change or edit breaks the seal, and anyone can check it with free C2PA tools.

## After the match
1. The coach reviews the tags on a timeline, corrects any mistakes and signs off the match. The match official confirms the team sheet and result.
2. The app uploads the sealed videos from its private storage over Wi-Fi or mobile data, as the user chooses. It shows the file size first, uploads in small pieces that resume if the network drops, and sends tags immediately because they are tiny. Matches can be recorded at 720p to reduce data use. The server checks every seal and rejects anything that fails.
3. For each tag, the platform cuts a short clip (3 seconds before to 7 seconds after the tap) from both cameras.
4. Each player's clips are joined in time order into one Every-Touch Reel per match, with the match clock shown.
5. Every clip and reel gets its own C2PA seal naming the full match it came from and the exact time range.
6. On the scout page, a "Watch in full match" button opens the sealed full match at that exact second.

## What the seal does and does not prove
- It proves the video has not been changed since recording.
- It does not prove who is in the video. That comes from the coach and match-official sign-off.

## Later (after the pilot)
- AI-suggested tags, confirmed by coaches.
- Automatic camera tracking, once the VeriPitch app can control the camera.
