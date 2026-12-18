# 🔥 Ignition Rush

A rhythm game built around the **Ignition Rage Anthem**, made for the [Ignition Rage Stream Team](https://ignitionrage.github.io/index.html) site. Notes fall to the beat of the song, and you hit them in time to build combos and trigger Ignition Rage mode.

Everything lives in a single file: `ignition-rush.html` (HTML, CSS, JavaScript and the song itself, embedded).

---

## Play

1. Open `ignition-rush.html` in any modern browser (Chrome, Edge, Firefox, Safari).
2. Wait for the button to change from *Loading song…* to **Start**.
3. Press **Start** and hit the notes as they reach the glowing line.

### Controls

| Lane | 1 | 2 | 3 | 4 | 5 |
|------|---|---|---|---|---|
| Key  | `G` | `H` | `J` | `K` | `L` |

On phones and tablets, tap the lanes directly.

---

## Scoring

| Timing | Points |
|--------|--------|
| Perfect | 300 |
| Great | 200 |
| OK | 100 |
| Miss | 0, and your combo resets |

- **Multiplier:** every 10 hits in a row adds +1, up to **x8**.
- **Rage meter:** hits fill it. When it's full, **Ignition Rage** starts for 6 seconds and doubles your points.
- **Results screen:** shows final score, best combo and accuracy when the song ends.

---

## How it works

- **Auto-generated notes:** when the page loads, the game decodes the embedded song and detects the beats from its audio energy. Those beats become the notes, so the chart always follows the music.
- **Visuals:** a canvas draws the lanes, notes, sparks and shockwave rings. A live audio analyser drives the spectrum bars and the bass pulse, and a second canvas draws the floating embers behind the page.
- **Lyrics:** shown across the top, grouped by section (Verse, Chorus, Bridge, Outro). They are spread evenly over the song's length and are not synced to exact timestamps.

---

## Customizing

All settings are near the top of the `<script>` in `ignition-rush.html`.

| What | Where |
|------|-------|
| Keys | `KEYS` array (lane count follows its length) |
| Lane colors | `COLORS` array (one color per key) |
| Note fall speed | `SPEED` |
| Note density | In `buildChart`, the `1.6` threshold and `.26` minimum gap (seconds) |
| Lyrics | `SONG` object |
| Theme colors | CSS variables in `:root` (`--o`, `--o2`, `--y`) |

### Using a different song

The audio is embedded as a base64 string in the `<audio id="au" src="data:audio/mpeg;base64,...">` tag. To swap it, replace that `src` value with your own MP3 encoded as base64, or point `src` at a file path such as `src="song.mp3"` (this needs the page served over http/https, e.g. GitHub Pages, so the browser can read the file).

---

## Adding it to the site

1. Upload `ignition-rush.html` to your site repo, for example as `arcade.html`.
2. Add an **Arcade** link to the nav on your other pages, pointing to it.

---

## Notes

- The page uses Google Fonts (Orbitron and Rajdhani). If they can't load, it falls back to system fonts.
- Audio starts only after you press Start, because browsers block autoplay.
- The file is around 4.5 MB because the song is embedded.

---

*Gaming Excellence. Streaming Passion.* 🎮
