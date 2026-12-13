# Yash Singh — Portfolio

Personal portfolio site: a fish-pond canvas, a horizontal project gallery, a full
profile view and a Firebase-backed admin panel.

## Pages

| Path | File | Purpose |
| --- | --- | --- |
| `/` | `index.html` | Public portfolio. Reads `projects` and `journey` from Firestore and falls back to the built-in content. |
| `/admin` | `admin.html` | Admin panel (rewritten to `admin.html` by `vercel.json`). Email/password sign-in, add/edit/delete/reorder projects and journey items. |

## Files

- `firebase-config.js` — public Firebase web app config (`export const firebaseConfig`).
- `vercel.json` — static hosting + `/admin` rewrite.

## Local preview

```powershell
npx serve .
# or
python -m http.server 5055
```

Open `http://localhost:5055`. The admin panel needs a real Firebase account
(create one in the Firebase console under Authentication → Users).

## Deploy

Static site, no build step. Import the repo at vercel.com/new, or run:

```powershell
npx vercel --prod
```

## Firebase setup notes

- Enable **Email/Password** sign-in under Authentication.
- Firestore collections: `projects` and `journey` (fields: `title`, `description`,
  `order`, plus `tag`, `imageUrl`, `liveUrl`, `githubUrl` for projects).
- Firestore rules must allow public reads and restrict writes to signed-in users:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{collection}/{doc} {
      allow read: if true;
      allow write: if request.auth != null;
    }
  }
}
```

- Restrict the browser API key to your domains in Google Cloud console
  (APIs & Services → Credentials → HTTP referrers).
