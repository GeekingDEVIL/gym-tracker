# TOJI Protocol V2

> **A gym tracker in three files: a six-day split, set logging with RIR, daily habits, recovery readiness and an XP rank ladder, all in the browser with nothing to install and no account.**

![HTML](https://img.shields.io/badge/HTML-single%20page-E34F26?logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-F7DF1E?logo=javascript&logoColor=black)
![PWA](https://img.shields.io/badge/PWA-installable-5A0FC8)
![Storage](https://img.shields.io/badge/data-localStorage%20only-444)
![Hosting](https://img.shields.io/badge/hosting-GitHub%20Pages-222?logo=githubpages)

<p align="center">
  <img src="docs/images/home.png" alt="TOJI Protocol home screen: rank and level, weight, waist, steps and recovery tiles, today's push day with a start button, and the daily score checklist" width="920">
</p>
<p align="center"><em>Home: today's day of the split, the body tiles, the daily score and the rank</em></p>

A static fitness tracker built to be opened on a phone and used in the gym. One HTML page, one script, one stylesheet. Everything you log stays in your browser's local storage; there is no backend, no sign-in and nothing to deploy beyond copying the files somewhere a browser can reach them.

## At a glance

| | |
| --- | --- |
| **What** | Five screens: Home, Workout, Progress, Daily and Protocol |
| **Training** | A 6-day split (Push, Pull, Legs, Upper, Lower, Condition) with sets, rep ranges and target muscle per exercise, and kg / reps / RIR logged per exercise |
| **Tracking** | Weight and waist check-ins with a trend chart, daily calories, protein, water, steps and sleep, a recovery readiness score from sleep, energy, soreness and stress |
| **Game layer** | XP for workouts, habits and check-ins, levels that cost 500 XP more each time, eight ranks from Unawakened to Toji, character attributes and achievements |
| **Stack** | Plain HTML, CSS and JavaScript, a PWA manifest, Google Fonts; no build step, no dependencies |
| **Run it** | Open `index.html`, or serve the folder and install it from the browser |

## Contents

- [Screens](#screens)
- [How it works](#how-it-works)
- [Running it](#running-it)
- [Layout](#layout)
- [Video references](#video-references)
- [Author](#author)

## Screens

| Screen | What it does |
| --- | --- |
| **Home** | Current rank and level, weight, waist, steps and recovery tiles, today's day of the split with a start button, and a daily score made of five checkboxes: workout, protein, 10k steps, water, sleep |
| **Workout** | The six days as tabs; for each exercise the planned sets, rep range and muscle, inputs for kg, reps and RIR, and a button that opens a form video search. Finish awards 100 XP and ticks the day's workout |
| **Progress** | Start, current and goal numbers, a weight trend drawn on a canvas once there are two check-ins, a strength board and the list of recent check-ins |
| **Daily** | Calories, protein, water, steps and sleep against targets, plus energy, soreness and stress on a 0 to 10 scale, which feed the recovery score |
| **Protocol** | Character attributes derived from your data, the full split, the seven training rules and the achievement badges |

## How it works

- **State** is one JSON object under the `tojiV2` key in `localStorage`: the current day of the split, XP, check-ins, per-date daily entries and per-exercise sets. Clearing site data resets the tracker.
- **Levels** cost 500 XP times the level number, so level 2 needs 1,000 XP after level 1's 500. A workout is worth 100 XP, each habit tick 25, a check-in 25.
- **Ranks** change every seven levels: Unawakened, Initiate, Hunter, Elite, Predator, Assassin, Special Grade, Toji.
- **Recovery readiness** is a 0 to 100 score centred on 50: plus 8 per hour of sleep over 7, plus 4 per point of energy over 5, minus 3 per point of soreness over 5 and minus 2 per point of stress over 5. It reads as Ready at 80 and above, Moderate at 60, Low below that.
- **Attributes** on the Protocol screen are computed, not typed in: strength grows with level, endurance with check-ins, conditioning with steps, discipline with workouts completed.

## Running it

Locally, open `index.html` in a browser, or serve the folder so the manifest works and the app can be installed:

```bash
python3 -m http.server 8080
```

On GitHub Pages: push the files to a repository, then **Settings → Pages → Deploy from branch → main → root**. The manifest sets a standalone display mode, so once installed from the browser it opens like a native app.

## Layout

```text
index.html     the five screens and the bottom navigation
app.js         the split, the rules, state, rendering and the XP, rank and recovery maths
style.css      dark theme, gold accent, Barlow Condensed and Inter
manifest.json  PWA manifest (name, colours, standalone display)
favicon.svg    icon
```

## Video references

The exercise button opens an instructional video search rather than bundling video files. For a production library, use an appropriately licensed dataset: Exercemus publishes an open exercise list with video URLs and licensing notes, and WRKOUT publishes a public-domain exercise dataset. Review each source's licence and attribution requirements before bundling assets.

## Author

**Akash Jadon** · SDET / QA Automation Engineer · Greater Noida (Delhi NCR), India

[![LinkedIn](https://img.shields.io/badge/LinkedIn-akash--jadon-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/akash-jadon-708aa3144)
[![GitHub](https://img.shields.io/badge/GitHub-GeekingDEVIL-181717?logo=github&logoColor=white)](https://github.com/GeekingDEVIL)

A personal project: the tracker I wanted for my own training, kept deliberately small. My professional work is test automation for payment platforms; the rest of my GitHub shows that side.
