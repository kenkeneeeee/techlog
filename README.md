# TechLog — Field Repair Tracker (PWA Bundle)

TechLog is a lightweight, offline-first Progressive Web App (PWA) for home-repair and field technicians to log service jobs, track schedules on a mobile calendar, save proof photos, and export year-end accounting summaries.

It works **out of the box with zero setup** using your device's local storage (`techlog_jobs_v1`). Multi-device cloud sync via Firebase is included as an optional, plug-and-play upgrade.

---

## What's Included

| File | Purpose |
| --- | --- |
| `index.html` | Main app (UI, calendar, job logs, FY accounting, CSV/JSON tools, optional Firebase sync) |
| `manifest.json` | PWA metadata and relative icon/scope config |
| `sw.js` | Service Worker (`techlog-bundle-v1`) for offline caching |
| `icon.svg` | App icon |
| `firestore.rules` | Optional Firestore security rules for per-user cloud sync |
| `README.md` | Setup, hosting, installation, and backup guide |

---

## 1. Host It for Free

All asset paths are strictly relative (`./`), so the bundle works on any static host without editing code.

### Option A: Netlify Drop (Fastest — No Account Needed to Try)
1. Go to [app.netlify.com/drop](https://app.netlify.com/drop).
2. Drag and drop the **entire `techlog` folder** onto the upload box.
3. Netlify will instantly give you a live `https://` URL you can open on your phone.
4. *(Recommended)* Sign in and claim the site so the URL stays active permanently.

### Option B: GitHub Pages
1. Create a new repository on [github.com](https://github.com) (e.g., `techlog`).
2. Upload all files from this bundle (`index.html`, `manifest.json`, `sw.js`, `icon.svg`, `firestore.rules`, `README.md`) to the root of the repository.
3. Go to **Settings → Pages**.
4. Under **Build and deployment → Source**, choose **Deploy from a branch**.
5. Select your branch (e.g., `main`) and folder **`/ (root)`**, then click **Save**.
6. Wait 1–2 minutes and open the published `https://<your-username>.github.io/<repo-name>/` URL.

*(You can also deploy the same folder to Vercel, Cloudflare Pages, or any local HTTP server.)*

---

## 2. Install on Your Phone

Once you open your hosted `https://` URL on your phone:

### iPhone / iPad (Safari)
1. Open the hosted URL in **Safari**.
2. Tap the **Share** button (square with an arrow pointing up).
3. Scroll down and tap **Add to Home Screen**.
4. Tap **Add**. TechLog now launches like a native app and works offline.

### Android (Chrome)
1. Open the hosted URL in **Chrome**.
2. Tap the **three-dot menu** (⋮) in the top-right corner.
3. Tap **Add to Home screen** (or **Install app**).
4. Confirm by tapping **Add / Install**.

---

## 3. Daily Use, Demo Data, CSV Export & JSON Backup

### Clearing the 5 Sample Jobs
TechLog loads 5 demo records on first launch so you can explore the calendar and charts right away. When you are ready to log your real jobs:
1. Open the **FY Accounts** tab.
2. Scroll to **FY-End Export & Backup**.
3. Tap **Clear Sample Data** and confirm. All demo records are removed permanently.

### FY-End CSV Export (Excel-Ready)
1. Go to the **FY Accounts** tab.
2. Select the financial year (e.g., `FY 2026`).
3. Tap **Export CSV (Excel)**.
   - Exported files include a **UTF-8 BOM**, proper **quote escaping**, and standard **`\n` line breaks** so Microsoft Excel and Google Sheets open columns and `RM` amounts cleanly.

### JSON Backup & Restore
Because local mode stores data inside your browser, **export a JSON backup regularly** (and before clearing browser data or switching phones):
- **Backup JSON**: Downloads all records (including attached photos) as `TechLog_Backup_YYYY-MM-DD.json`.
- **Restore JSON**: Imports a previously saved backup file and restores all jobs immediately.

---

## 4. Optional: Multi-Device Cloud Sync (Firebase)

By default, cloud sync is **disabled** and TechLog makes no Firebase requests. If you want automatic Google Sign-In and live sync between your phone, tablet, and desktop:

1. Create a free project at [console.firebase.google.com](https://console.firebase.google.com).
2. In your Firebase project, go to **Build → Authentication → Sign-in method** and enable **Google**.
   - Add your hosted domain (e.g., `your-site.netlify.app` or `your-username.github.io`) under **Authentication → Settings → Authorized domains**.
3. Go to **Build → Firestore Database** and create a database (production mode).
4. Open the **Rules** tab in Firestore, paste the contents of `firestore.rules` from this bundle, and click **Publish**.
   - These rules restrict every read and write strictly to `users/{uid}/techlog_jobs/{jobId}` for the signed-in owner only.
5. In **Project Settings → General → Your apps**, register a **Web app** and copy its `firebaseConfig` object.
6. Open `index.html` and paste your values into the `FIREBASE_CONFIG` block near the top of the `<script>` tag:
   ```js
   const FIREBASE_CONFIG = {
     apiKey: "YOUR_API_KEY",
     authDomain: "YOUR_PROJECT.firebaseapp.com",
     projectId: "YOUR_PROJECT_ID",
     storageBucket: "YOUR_PROJECT.firebasestorage.app",
     messagingSenderId: "YOUR_SENDER_ID",
     appId: "YOUR_APP_ID"
   };
   ```
7. Re-upload/redeploy the updated `index.html`. A **Cloud Sign-In** button will automatically appear in the header.

> **Note:** Leaving `FIREBASE_CONFIG` values empty keeps TechLog in pure Zero-Setup Local Mode.
