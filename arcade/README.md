# 🔥 Ignition Rush

A rhythm game built around the **Ignition Rage Anthem**, made for the [Ignition Rage Stream Team](https://ignitionrage.github.io/arcade/index.html) site. Notes fall to the beat of the song, and you hit them in time to build combos and trigger Ignition Rage mode.

Everything lives in a single file: `index.html` (HTML, CSS, JavaScript and the song itself, embedded).

---

## Play

1. Open `index.html` in any modern browser (Chrome, Edge, Firefox, Safari).
2. Wait for the button to change from *Loading song…* to **Start**.
3. Press **Start** and hit the notes as they reach the glowing line.

### Controls

Choose your keys on the start screen (your choice is remembered on that device):

| Setting | Lane 1 | Lane 2 | Lane 3 | Lane 4 |
|---------|--------|--------|--------|--------|
| 1 2 3 4 (default) | `1` | `2` | `3` | `4` |
| WASD | `W` | `A` | `S` | `D` |
| HJKL | `H` | `J` | `K` | `L` |
| Arrows | `←` | `↓` | `↑` | `→` |
| 8 4 2 6 | `8` | `4` | `2` | `6` |

On phones and tablets, tap the lanes directly.

### Difficulty

Pick **Easy**, **Medium** or **Hard** on the start screen before pressing Start.

| Level | Notes | Fall speed | Timing window |
|-------|-------|------------|---------------|
| Easy | Fewest | Slow | Forgiving |
| Medium | More | Normal | Standard |
| Hard | Most | Fast | Tight |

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
- **Lyrics:** every word is timed to the song, so the line lights up word by word as it is sung (karaoke style), and the lyrics disappear during instrumental breaks. Timings came from aligning your lyrics to the audio, so a few spots (the first bridge and the last outro) may be off by a fraction of a second.

---

## Customizing

All settings are near the top of the `<script>` in `index.html`.

| What | Where |
|------|-------|
| Key settings | `SCHEMES` object (add a new set of 4 keys and a button in the `#keys` row) |
| Lane colors | `COLORS` array (one color per key) |
| Difficulty levels | `DIFFS` object: `th` (beat threshold), `gap` (minimum seconds between notes), `speed`, `win` (hit window in seconds) |
| Lyrics | `LYRICS` array: each line has its section and every word as `[text, startSeconds, endSeconds]` |
| Theme colors | CSS variables in `:root` (`--o`, `--o2`, `--y`) |

### Using a different song

The audio is embedded as a base64 string in the `<audio id="au" src="data:audio/mpeg;base64,...">` tag. To swap it, replace that `src` value with your own MP3 encoded as base64, or point `src` at a file path such as `src="song.mp3"` (this needs the page served over http/https, e.g. GitHub Pages, so the browser can read the file).

---

## Adding it to the site

1. Put `index.html` in an `arcade/` folder in your site repo, so it's served at `/arcade/`.
2. Add an **Arcade** link to the nav on your other pages pointing to `https://ignitionrage.github.io/arcade/`.

---

## Notes

- The page uses Google Fonts (Orbitron and Rajdhani). If they can't load, it falls back to system fonts.
- Audio starts only after you press Start, because browsers block autoplay.
- The file is around 4.5 MB because the song is embedded.

---

*Gaming Excellence. Streaming Passion.* 🎮
