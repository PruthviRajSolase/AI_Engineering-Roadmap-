# AI Engineering Study Roadmap

![Study Roadmap banner](banner.svg)

A personal, offline-first study tracker for a self-paced AI engineering curriculum. Built with HTML, CSS and vanilla JavaScript, it runs directly in a browser without a server, installation or build step.

## Roadmap

| Phase | Suggested duration | Focus |
| --- | --- | --- |
| 1 | 5 weeks | Python, Git and terminal |
| 2 | 4 weeks | Backend foundations |
| 3 | 4 weeks | LLMs and RAG |
| 4 | 9 weeks | Agents |
| 5 | 4 weeks | Production quality |
| 6 | 5 weeks | Flagship research assistant |

Choose your own start date in **Today** or **Data** to personalize the schedule. You can change it later without losing progress. Phase durations are suggested pacing.

The study goal is **15 hours per week**. Each phase includes a project completion gate.

## Features

- **Today** — next tasks, schedule status, current phase and weekly study hours.
- **Roadmap** — collapsible phases, task checkboxes, topic resources and project gates.
- **Progress** — inline SVG charts for completion, phase progress and planned versus actual tasks.
- **Study log** — a topic-linked timer, manual entries and a calendar heatmap.
- **Notes and revision** — topic notes and reminders at 3, 10 and 30 days after completion.
- **Weekly review** — record what you built, what broke and what comes next.
- **Data** — export or import JSON backups and reset saved progress with confirmation.
- **Appearance** — dark and light themes, responsive layout and custom phase artwork.

## Run locally

1. Download or clone this repository.
2. Open `index.html` in a modern browser.

No dependencies, commands or account are required. Keep the SVG files alongside the HTML for the project artwork.

## Use on GitHub Pages

If your repository supports GitHub Pages, open **Settings → Pages**, choose **Deploy from a branch**, and select **main** and **/(root)**. Save the settings and use the URL GitHub provides after deployment.

## Your data

Progress is stored in the browser's local storage. It does not sync between devices or browsers. Local file storage behavior can vary by browser. Export a JSON backup regularly, especially before clearing browser data or switching devices. Import the backup from the Data tab to restore it.

## Project files

- `index.html` — application, curriculum, styles and JavaScript.
- `banner.svg` — header artwork.
- `phase-1-python.svg` through `phase-6-flagship.svg` — phase artwork.
- `badge-complete.svg` — completion badge artwork.
- `study-roadmap.ico` — Windows desktop shortcut icon.

## License

Distributed under the MIT License. See [LICENSE](LICENSE).
