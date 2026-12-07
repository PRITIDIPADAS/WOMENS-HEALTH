# WomenWellBD

**A browser-based women's health companion designed with Bangladesh-relevant resources.**

WomenWellBD brings cycle logging, health education, symptom information, screening guidance, accessibility settings and emergency-resource links into one responsive page.

## Open the app

After GitHub Pages finishes deploying, visit:

**https://pritidipadas.github.io/WOMENS-HEALTH/**

The app is also available as a standalone file: open `index.html` in a modern browser. The main interface and application logic are contained in that file; no package installation or build step is required.

## What it includes

- **Period tracker and cycle calendar** — log period dates, view the calendar and review locally stored cycle information.
- **Symptom and disease information** — browse the app's built-in health topics and explanatory information.
- **Cancer information and screening guidance** — explore general information about women's cancer screening and early detection.
- **Sexual health information** — browse educational information about common sexually transmitted infections.
- **Emergency and support resources** — find the Bangladesh-focused emergency, healthcare and psychosocial support contacts listed in the app.
- **Accessibility and appearance** — light/dark themes, high-contrast mode and larger text.
- **Local settings and data controls** — preferences and cycle entries are stored in the browser on the device.

## How to use

1. Open the live link or open `index.html` locally.
2. Choose a section from the navigation.
3. In **Period Tracker**, use the calendar and period logging controls to record dates.
4. Browse the health-information sections for general educational context.
5. Open **Settings** to adjust appearance and accessibility or clear locally stored app data.

## Privacy and data handling

- The app uses the browser's `localStorage` for settings and cycle entries.
- The current implementation has no account system or application database.
- Local browser storage is not encrypted by this app and may be accessible to someone who can use the same browser profile or device.
- Avoid entering sensitive information on a shared device. Use the app's data controls or clear the browser's site data when needed.
- The app does not send cycle entries to a server as part of its current client-side implementation.

## Health and safety notice

WomenWellBD is an educational and personal-record-keeping tool. It is **not a medical device, diagnostic system, clinician or emergency service**. Its symptom and disease information cannot determine whether someone has a condition, and its screening information cannot replace a clinical examination or recommended test.

Do not delay professional care because of an app result. For severe, sudden or worrying symptoms, contact a qualified healthcare professional or local emergency service. Emergency and support details can change, so verify contact information with the relevant official provider before relying on it.

The app's content should not be treated as a substitute for individualized medical advice, diagnosis or treatment.

## Technology

- HTML
- CSS
- Vanilla JavaScript
- Browser `localStorage`

There is no framework build, dependency installation or backend server required to open the standalone page.

## Run locally

No build tools are required:

1. Download or clone this repository.
2. Open `index.html` in a modern browser.

For a local web-server preview, run:

```bash
python -m http.server 8000
```

Then open http://localhost:8000.

## Deployment

The repository deploys to GitHub Pages using the workflow in `.github/workflows/deploy-pages.yml`. A push to `main` or a manual workflow run deploys the repository's static site.

Live site: https://pritidipadas.github.io/WOMENS-HEALTH/

## Repository

[PRITIDIPADAS/WOMENS-HEALTH](https://github.com/PRITIDIPADAS/WOMENS-HEALTH)
