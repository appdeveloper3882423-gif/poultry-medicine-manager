PoultryMed Android-matched website

This build follows the Android Compose app visual system: midnight/navy surfaces, category accent colors, matching compact login card, metric cards, and the same mobile bottom navigation / optional desktop sidebar behavior.

Files: index.html, style.css, app.js
Firebase: existing project poultry-medicine-manager-93b79 is retained in app.js.

Important: Keep your existing Firebase project and Firestore rules. The website uses users/{uid}/inventory (through the products alias) and the same sales, purchases, customers, suppliers, patients, appointments, prescriptions, expenses, deliveries, returns, batches, branches, members and journal collections.

To test locally, serve this folder over HTTP (not file://), then open index.html. Deploy the folder to the existing Vercel project only after signing in and verifying reads/writes with a test account.

Desktop Site is controlled by the square icon in the top bar. Mobile mode uses the same four-item bottom navigation as Android. Light/dark theme uses the sun/moon icon.

This package has not been live-tested against your Firebase account or deployed.
