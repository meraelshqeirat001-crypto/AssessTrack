# AssessTrack – Fracture & Cast Care

A bilingual (English/Arabic) educational nursing assessment application for fracture and cast care.

## Included
- Dashboard with completion and abnormal-finding summaries.
- Structured fracture/cast checklist covering general assessment, neurovascular checks (6 P's), cast care, respiratory/fat embolism screening, mobility/safety, and documentation.
- Educational vital-sign screening prompts.
- Fictional practice scenarios.
- Local assessment records with search, detail review, deletion, and print support.
- Instructor feedback and review status.
- JSON backup/restore and CSV export.
- Arabic RTL / English LTR interface.
- Installable PWA shell with service-worker caching.

## Run locally
1. Extract the ZIP.
2. Open `index.html` in a modern browser for basic use.
3. For PWA installation and service-worker offline caching, serve the folder from HTTPS or localhost (for example, GitHub Pages).

## GitHub Pages deployment
Upload the contents of this folder to the root of your repository (or the intended project folder), keeping `index.html`, `manifest.webmanifest`, `sw.js`, and `assets/` together. Enable GitHub Pages for the repository.

## Important offline note
The application shell and external libraries are cached by the service worker after the first successful online visit. The first load requires internet access because the original interface uses Tailwind CDN and Google Fonts. After successful caching, the app can reopen offline on the same browser/device.

## Data and privacy
- Records are stored in the browser's local storage on the current device.
- Data does not automatically sync between devices or users.
- Export a JSON backup regularly; CSV export is intended for spreadsheet review.
- Use fictional or de-identified educational cases only. Do not enter patient names, national IDs, contact details, or identifiable clinical records.

## Clinical safety
AssessTrack is an educational documentation and learning aid. It is not a diagnostic device, does not replace clinical judgment, instructor supervision, emergency escalation, or local facility policy. Abnormal neurovascular findings or suspected compartment syndrome require urgent assessment and escalation according to local protocols. Vital-sign prompts are screening aids, not diagnoses.
