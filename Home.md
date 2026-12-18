Stepthrough turns a screen recording of an app or website into a series of screenshots: one for each screen
the person stopped on, in order. You go through these steps, keep the ones that matter, add notes, chart them as
an interface pathway, and export them as images with structured data.

![The review of a recording of the made-up Pebble app: the steps and pathway tabs, the coloured strip of labels along the recording, and step cards with their screenshots, decisions, titles, notes and tags](https://raw.githubusercontent.com/wiki/j-nivekk/Stepthrough/images/home-review.png)

*A run in review: a card for each screen the person stopped on, with a decision, a title, notes and tags.*

It is made for research on apps and interfaces, such as the walkthrough method, usability tests and comparisons
between platforms. When you run Stepthrough on your own computer, your recordings, screenshots and exports stay
on that computer. Nothing is uploaded anywhere.

---

### Getting started

- [Installing and starting Stepthrough](Installing-and-Starting) — Docker quick start, running from source, key terms, and why work from screen recordings
- [Tutorial: your first walkthrough](First-Walkthrough-Tutorial) — a 15–20 minute walkthrough from project creation to export
- [Making good recordings](Making-Good-Recordings) — how to record on iPhone, Android, Mac and Windows, plus practical tips

### Using Stepthrough

- [How detection works and settings](How-Detection-Works-and-Settings) — stable-screen rules, labels, limits, parameters and presets
- [Reviewing steps](Reviewing-Steps) — workspace/review modes, video preview, step decisions, tasks and comparing runs
- [Command bar and shortcuts](Command-Bar-and-Shortcuts) — the `/` command bar, commands, inline settings, short forms and keyboard shortcuts
- [Text recognition (OCR)](Text-Recognition) — reading, inspecting, searching and exporting screen text (including PAGE XML)
- [Pathways](Pathways) — reading, correcting, dragging, phases, optional detours, manual returns and SVG/PNG figures
- [Exports and project files](Exports-and-Project-Files) — ZIP export layout (`steps.csv`, `steps.json`, `pathway.json`, `images/page`) and portable `.stepthrough.zip` project files
- [Sharing a project](Sharing-a-Project) — working together in one project from several accounts, with a pairing code or link
- [Troubleshooting](Troubleshooting) — common symptoms and how to fix them

### Research & teaching

- [Using Stepthrough in research](Using-Stepthrough-in-Research) — reporting methods and settings, typical study designs, privacy, consent and citation
- [Shared and visitor accounts](Shared-and-Visitor-Accounts) — live collaboration under a shared login and temporary visitor accounts for workshops

### Server & administration

- [Server deployment (Docker)](Server-Deployment-Docker) — Docker Compose, nginx/HTTPS, upgrades, backups and server-side OCR
- [Server deployment (without Docker)](Server-Deployment-Without-Docker) — running from source with `systemd`, upgrading and how it compares to Docker
- [Managing accounts](Managing-Accounts) — admin panel, CSV bulk import, password links, server settings, progress, usage and traffic reports
- [Signing in with 4CAT accounts](Signing-In-with-4CAT-Accounts) — letting people log in with the name and password they use for 4CAT

### Reference & evaluation

- [Evaluation and benchmarks](Evaluation-and-Benchmarks) — detection, label, screen-return and OCR evaluation results, limits and reproduction commands
- [Architecture and internals](Architecture-and-Internals) — backend working copies, detection engine, export schema, OCR queue and server configuration

---

- **Repository:** [j-nivekk/Stepthrough](https://github.com/j-nivekk/Stepthrough)
- **Latest release:** [GitHub Releases](https://github.com/j-nivekk/Stepthrough/releases/latest)
- **Citation (all versions):** [doi:10.5281/zenodo.24159849](https://doi.org/10.5281/zenodo.24159849)
