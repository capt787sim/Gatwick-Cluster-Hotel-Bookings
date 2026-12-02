# Gatwick Cluster Hotel Bookings

**Version 1.6** (2 December 2026). The version number is also shown at the bottom of the app.

An anonymous team tally of hotel bookings. Colleagues log hotel, rooms and dates without signing in; administrators sign in with Google to see the report and manage hotels. Hosted on GitHub Pages, with data in Google Firebase (Firestore).

## Setup in short

1. **Firebase** (console.firebase.google.com): create a project (Analytics off, free Spark plan).
2. Add a **web app** (`</>`), no Hosting. Copy its settings into `firebase-config.js`.
3. **Authentication → Sign-in method**: enable **Anonymous** and **Google**.
4. **Firestore Database → Create database**: Production mode, location **europe-west2 (London)**.
5. **Firestore → Rules**: paste all of `firestore.rules`, then Publish.
6. **GitHub**: upload all files to a public repo, then Settings → Pages → Deploy from branch `main`, `/ (root)`.
7. **Firebase → Authentication → Settings → Authorized domains**: add `your-username.github.io`.
8. Open the site, tap **Administrator sign-in**, and copy the ID shown. In Firestore, create the collection `admins` with a document whose ID is that ID (any field). Reload the page.
9. **Report → Manage hotels**: add the hotels.

The values in `firebase-config.js` are not secret. The security rules stop anyone who isn't an administrator from listing bookings or changing hotels.

## Version history

- **1.0** (2 Dec 2026): first release. One-screen booking form (hotel, dates, ratings, comments), administrator report, hotel management, hotel sheet link and upload.
- **1.1** (2 Dec 2026): numbered steps 1 to 4 (select your hotel, select your dates, rate your booking, save); calendar prompt line removed; the Hotel information link now opens the newest HOTAC PDF directly.
- **1.2** (2 Dec 2026): opens with everything cleared and clears again after each save; Undo after saving; Cancel removed; new introduction; dates are their own section; "4. Log your booking" button; orange header (#FF6600); today underlined; new comments hint.
- **1.3** (2 Dec 2026): orange sections and button; button no longer greys out; "rate all that apply"; one GitHub upload key shared by all administrators (needs the updated security rules).
- **1.4** (2 Dec 2026): light orange sections 1 to 3 and confirmation; full-width "4. Log your booking" button.
- **1.5** (2 Dec 2026): "4. Log your booking" button uses the same light orange as the sections.
- **1.6** (2 Dec 2026): button now reads "4. Tap to Log your Booking".
