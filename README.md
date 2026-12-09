# AssessTrack — GitHub Pages Package

A bilingual (English/Arabic) progressive web app for nursing students and instructors to practice and document a systematic head-to-toe assessment.

## Included
- `index.html` — complete application
- `manifest.json` — installable PWA metadata
- `sw.js` — offline cache
- `icons/icon.svg` — app icon

## Publish on GitHub Pages
1. Create a GitHub repository named `AssessTrack`.
2. Upload **all files and folders inside this ZIP** to the repository root (not the ZIP file itself).
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select `main` and `/ (root)`, then Save.
6. Wait for deployment and open the published URL.

Suggested repository description:
`AssessTrack is a bilingual digital nursing education tool featuring a step-by-step head-to-toe assessment checklist, vital-sign screening alerts, clinical scoring, practice cases, instructor review, and printable nursing reports.`

## Data storage
- Assessments are saved locally in the browser on the current device.
- Use **Settings & data → Export backup** regularly. Import the JSON backup on another device to transfer records.
- Optional cloud sync uses Firebase Authentication (Email/Password) and Cloud Firestore. To enable it:
  1. Create a Firebase project and register a Web App.
  2. Enable Email/Password under Authentication.
  3. Create a Cloud Firestore database.
  4. Paste the Firebase web app config JSON into **Settings & data → Firebase configuration**.
  5. Sign in / create an account and press **Sync now**.
  6. Apply secure Firestore rules. Suggested user-isolated rule:
     ```
     rules_version = '2';
     service cloud.firestore {
       match /databases/{database}/documents {
         match /users/{userId}/assessTrack/{document=**} {
           allow read, write: if request.auth != null && request.auth.uid == userId;
         }
       }
     }
     ```
- Cloud sync currently uploads the local record collection to the signed-in user's document. It does not automatically merge records across devices; export a backup before switching devices.

## Educational and clinical safety
This application is an educational checklist and documentation aid. Vital-sign flags are simple adult screening prompts and are not diagnostic thresholds. Clinical interpretation depends on age, baseline, pregnancy status, comorbidities, symptoms, measurement quality, and local policy. A critical or concerning finding requires direct patient assessment and escalation according to facility protocol. The tool does not replace clinical judgment, instructor supervision, a validated early-warning score, or institutional documentation requirements.

Do not enter patient-identifiable information into a student demonstration or public/shared device. Local browser storage is not an approved clinical record system.
