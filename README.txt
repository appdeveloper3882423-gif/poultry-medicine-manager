PoultryMed Android-matched website

Files:
- index.html
- style.css
- app.js

This build uses MainActivity-Fixed.kt as the UI reference. It preserves the existing Firebase Web configuration and existing users/{uid}/... Firestore collection structure by carrying forward the supplied app.js unchanged.

Important validation notes:
- HTML and JavaScript syntax are checked locally.
- This package has not been connected to a live Firebase account in a browser session and has not been deployed to Vercel.
- Keep a backup of the currently deployed website before replacing files.
- Do not change Firebase project IDs, Firestore paths, or existing records.
