# usability-testing-lumen-web
# Usability Testing & Iteration: Lumen Study App

A usability testing case study for a mobile study-habit app prototype. It covers the full cycle: planning tasks, running remote tests, measuring results, finding problems, redesigning, and retesting. Everything is presented in one responsive HTML report.

**Live report:** https://claude.ai/artifact/WZ6JSL4xbC4xG9v3itDazc

> **Note:** Replace the sample participant data with your real session results before final submission. The data lives in the `DATA` object at the top of the script in `usability-testing.html`.

## What's inside

- **Test plan:** goal, method, metrics, moderator script and 6 test tasks with success criteria
- **Sessions:** 5 remote participants with observation notes
- **Metrics:** task success rate, time on task, errors and Single Ease Question (1–7), calculated automatically
- **Findings:** 3 usability problems rated by severity (Nielsen scale)
- **Iterations:** 3 design changes, each with problem, evidence, change and justification
- **Before/after:** side-by-side screens (onboarding, settings, home) with a highlight-changes toggle
- **Retest:** round 2 results with 3 new users compared to round 1
- **Extras:** persona, low-fi wireframes, design rationale and a requirement checklist

## Method

| Item | Detail |
|---|---|
| Type | Moderated remote usability test (video call, screen share) |
| Participants | 5 in round 1, 3 in round 2 |
| Duration | About 20 minutes each, think-aloud protocol |
| Metrics | Success rate, time on task, errors, Single Ease Question |

## Key iterations

1. **Settings:** reminder time shown on the row and editable with one tap
2. **Home:** one clear primary action and a labeled weekly chart
3. **Onboarding:** step counter and a clearer Skip button

## Project structure

```
usability-testing-lumen-app/
├── usability-testing.html      # Full report (HTML, CSS, JS in one file)
├── Usability-Report.pdf        # PDF version of the report
├── usability-screenshots/      # Section screenshots
└── README.md
```

## How to run

1. Download or clone this repository.
2. Open `usability-testing.html` in any modern browser. No build step is needed.
3. Use **Toggle theme** for dark mode and **Save PDF** to export.

## How to use your own data

Edit the `DATA` object at the top of the `<script>` in `usability-testing.html`:
- `people`: participant profiles
- `r1`: round 1 results per task, as `[success 1/0, seconds, errors, ease 1-7]` per participant
- `notes`: observation notes per participant
- `r2`: round 2 retest results

All tables, charts and totals update automatically.

## Tech

HTML5, CSS3 (custom properties, grid, flexbox), vanilla JavaScript. Supports light and dark themes and print-ready PDF export.

## Author

Vikitha A S, UX/UI Design Internship
