# portfolio

Personal portfolio site for Irma Ward, Technical Project Manager and AI Enthusiast.

A responsive one page site built with plain HTML, CSS, and JavaScript. There is no build
step and there are no dependencies: open `index.html` in a browser to view it.

## Structure

| Path | Purpose |
| --- | --- |
| `index.html` | Page markup and content (nav, hero, about, how I work, projects, skills, resume, off the clock, contact) |
| `styles.css` | Styling, color palette (indigo, violet, fuchsia accent, cool grays), photo frames, and animations |
| `script.js` | Smooth scroll, reveal on scroll, active nav highlighting, ripple effect, counters |
| `assets/headshot.jpg` | Hero headshot |
| `assets/about-tahoe.jpg` | Photo in the About section |
| `assets/contact-portrait.jpg` | Photo in the Contact section |
| `assets/hiking.jpg` `assets/travel.jpg` `assets/charlie.jpg` `assets/food.jpg` `assets/games.jpg` `assets/afterwords.jpg` | Off the Clock photos |
| `assets/IrmaWard_PM_AI.pdf` | Downloadable resume linked from the Resume section |

## Running locally

```bash
# from the project folder
open index.html          # macOS
# or serve it
python3 -m http.server   # then visit http://localhost:8000
```

## Still to customize

- Point the "Project Portfolio on GitHub" link at the specific repo
- Swap in a real link for "AI Reporting in the Atlassian Suite" if one exists publicly
