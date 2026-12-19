# Lid Harmonium (Windows)

A harmonium you play with your keyboard and your laptop lid. Nudge the lid down and let it back up to pump the bellows, the same way you pump air on a real harmonium.

Inspired by [gajraj-m/iharmonium](https://github.com/gajraj-m/iharmonium), which reads a MacBook's lid angle sensor. Most Windows laptops don't have a lid angle sensor, so this version uses the **webcam in the lid**: when the lid closes, the camera tilts down and the picture slides up. The page measures that slide between frames to work out how far the lid moved.

There's nothing to install: no Python and no installer. It's one HTML file.

## Play

1. Double-click `harmonium.html`. It opens in Chrome or Edge.
2. Click **Start playing**, then **Allow** when the browser asks for the camera.
3. In the **Lid sensing (webcam)** panel, check that **Camera** says **Integrated Webcam** (your laptop's built-in camera). If it doesn't, pick it from the list. You should see yourself in the little preview.
4. Hold a key to choose a note. The bellows start 70% full, so it sounds right away.
5. To keep the air coming, rock the lid **down a few degrees and back up**, again and again. The open/close bar under the lid picture moves, and the **Bellows** % goes up.
6. Don't close the lid all the way, or Windows will put the laptop to sleep.

When you're done, click **Stop & turn off camera** at the top right. It silences everything, releases the webcam (its light goes off) and brings back the start screen. Click **Start playing again** to pick up where you left off. Closing the browser tab turns the camera off too.

No air means no sound, just like a real harmonium. When the bellows run low the meter turns orange: keep pumping.

No webcam, or the camera is blocked? Hold **Space** to pump instead.

## Keys

| Keys | Notes |
|---|---|
| `A S D F G H J K L ; '` | White keys: C D E F G A B C D E F |
| `W E T Y U O P` | Black keys: C♯ D♯ F♯ G♯ A♯ C♯ D♯ |
| `Space` | Pump the bellows |
| `Z` / `X` | Octave down / up |

You can also click or tap the keys. Hold several keys at once for chords. Chords use up air faster.

## Controls

**Stops** (the round buttons; a lit dot means on):

- **Bass:** adds a reed an octave lower.
- **Main:** the normal reeds.
- **Octave:** adds a reed an octave higher.
- **Musette:** two slightly detuned reed sets, for the classic beating harmonium sound.
- **Drone (Sa + Pa):** holds Sa and Pa in the low octave while you play.

**Pitch and labels:**

- **Octave − / +:** shifts everything by an octave (same as `Z` / `X`).
- **Key − / +:** transposes to another key.
- **Sargam names:** labels the keys Sa Re Ga Ma Pa Dha Ni instead of C D E. Lowercase means komal (flat), a dot above means the upper octave.

**Lid sensing:**

- **Sensitivity:** how much air each nudge of the lid adds. Raise it if you're pumping hard just to keep notes going.
- **Pump when lid:** *closes* pumps only on the down stroke. *Moves either way* pumps on both strokes, which makes long chords easier.
- **Camera:** which camera to watch. Use your built-in webcam.
- **Flip direction:** turn this on if the open/close bar moves the wrong way (opening the lid pumps air instead of closing it).

Your settings, including the camera you chose, are saved in the browser. Next time, just open the file and click **Start playing**.

## Troubleshooting

**No sound**
- Hold a key **and** hold `Space`. If you hear it, sound works and the problem is the lid sensing (see below).
- Check that your volume is up and the right speakers or headphones are selected in Windows.

**The lid does nothing (Bellows % doesn't rise)**
- **Wrong camera.** Virtual cameras from screen-sharing apps (EShare, OBS and others) don't move with the lid. Set **Camera** to **Integrated Webcam**. The page tries to skip virtual cameras on its own, but check the list.
- **"Camera blocked".** Click the camera icon in the address bar and choose **Allow**, then reload (F5). Also check Windows **Settings → Privacy & security → Camera**: camera access and *Let desktop apps access your camera* should both be on.
- **"Camera is busy".** Close other apps using the webcam (Teams, Zoom, EShare, the Camera app), then reload.
- **"Too dark or plain to track".** Turn on a light, or face a room with some detail behind you rather than a blank wall.
- **The preview is black or still says "Camera off".** Reload the page and allow the camera again.

**The open/close bar moves backwards:** tick **Flip direction**.

**It needs too much pumping:** raise **Sensitivity**, or set **Pump when lid** to *moves either way*.

## Privacy

The webcam picture stays on the page. It's only used to measure how the picture moves. Nothing is recorded, saved or sent anywhere. The camera is on only between **Start playing** and **Stop & turn off camera**.

## How it works

- Each video frame is shrunk and turned into a brightness profile, one value per row. Comparing it with the previous frame's profile gives how far the picture moved up or down. Sideways movement is ignored, and so are changes in brightness.
- That movement is turned into degrees of lid travel and added to the bellows as air.
- The bellows lose air slowly, and faster for each note that's sounding. The tone stays steady while the bellows have air, then fades as they empty.
- The sound is built with the Web Audio API: reed-like waveforms, the stops above, a filter that brightens with air pressure, and a soft whoosh while you pump.
- The angle shown is an estimate built up from the lid's movement. Only the movement matters for pumping.
