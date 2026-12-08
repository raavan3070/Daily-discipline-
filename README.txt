DisciplineX Firebase update

Files:
- index.html: replaces the current GitHub Pages index.html
- sw.js: updates the service-worker cache version so browsers can receive the new app

Before deploying:
1. Firebase Authentication must have Google provider enabled.
2. Firestore must exist in the same Firebase project.
3. Firestore rules should restrict /users/{userId}/... to request.auth.uid == userId.
4. In Firebase Authentication > Settings > Authorized domains, add raavan3070.github.io if it is not already listed.
5. Keep Firebase on Spark (no-cost). Do not upgrade to Blaze or add a billing account.

Deploy:
1. In GitHub repository, replace index.html with this file.
2. Replace sw.js with the included sw.js.
3. Commit directly to main.
4. Wait for GitHub Pages build and deployment to show green Success.
5. Open the Pages URL and refresh. If an old app remains, close the tab and reopen it or clear that site's cached data.

Notes:
- Firebase web config is designed to be included in client-side code. Never publish service-account private keys, passwords, or OTPs.
- This app stores each signed-in user's tasks and daily records under users/{uid}/ in Firestore.
- Existing localStorage daily records on the device are migrated once per Google account when that account first signs in on that browser.
- Records are not automatically deleted by this app. Export a JSON backup periodically.
- Free quotas apply; there is no automatic upgrade in this code. If free quotas are exceeded, Firestore requests may be rejected until quota resets or the plan is changed.
