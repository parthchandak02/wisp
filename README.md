<div align="center">

<h1>wisp</h1>

<p><b>A glowing spring network you grow by tapping.</b></p>

<p><i>Every tap asks Open Trivia DB for one question. Its category picks the colour of the new wisps and its difficulty sets how heavy they hang.</i></p>

<h6>

![Data](https://img.shields.io/badge/data-Open%20Trivia%20DB-4ade80?style=flat-square)
![Canvas 2D](https://img.shields.io/badge/Canvas%202D-single%20file-111111?style=flat-square&logo=html5&logoColor=white)
![Dependencies](https://img.shields.io/badge/dependencies-none-111111?style=flat-square)
![Live](https://img.shields.io/badge/live-GitHub%20Pages-4ade80?style=flat-square)
![Status](https://img.shields.io/badge/creative%20daily-experiment-555555?style=flat-square)

</h6>

<a href="https://parthchandak02.github.io/wisp/"><b>Live demo</b></a> ·
<a href="#how-it-works"><b>How it works</b></a> ·
<a href="#run-it"><b>Run it</b></a>

<br><br>

<a href="https://parthchandak02.github.io/wisp/"><img src="docs/assets/readme/hero.jpg" width="100%" alt="Glowing pink, yellow, green, cyan and violet orbs on a near-black background, joined by thin green lines, with small labels Geography and Entertainment over two freshly spawned clusters"></a>

<sub>Live capture, 22 October 2026, after two taps. Real Open Trivia DB categories.</sub>

</div>

<br>

The page starts with 8 to 12 random wisps tied to their three nearest neighbours by springs.
Weak gravity pulls everything down, the springs pull it back together, and damping lets the web
settle. Each click or tap fetches one question from [Open Trivia DB](https://opentdb.com/) and
drops a cluster of three to five new wisps there, each tied to the nearest existing one. The
question appears at the top of the screen with its category and difficulty, which also set the
wisps' colour and weight. No API key or library is needed.

## How it works

| Trivia field | Drives |
|---|---|
| `category` | Hue of the new cluster (a hash of the category name), plus a label that fades after about 12 s |
| `difficulty` | Mass: easy 0.7, medium 1.4, hard 2.6. Heavier wisps are larger and sag further |

The physics is plain Hooke's-law springs with Euler integration, a soft force at the screen
edges and a cap of 200 wisps (the oldest is dropped first). Springs brighten as they stretch.
If the API fails or rate-limits, a random category and difficulty are used instead, and the
data bar reads `fallback` rather than `live`.

## Run it

It is a single `index.html` with no build step.

```bash
git clone https://github.com/parthchandak02/wisp.git
cd wisp
python3 -m http.server 8000   # then open http://localhost:8000
```

Gravity, spring stiffness, damping, cluster size, masses and the node cap are all in the `C`
object at the top of the script. `brief.md` holds the original creative brief.

<br>

<div align="center">
<sub>Built with the Canvas 2D API. Data from Open Trivia DB.</sub>
</div>
