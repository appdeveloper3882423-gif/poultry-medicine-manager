PoultryMed Business Suite Website

Files:
- index.html
- style.css
- app.js

Deployment:
1. Keep all three files in the same folder/repository root.
2. Ensure index.html links to style.css and app.js (already configured).
3. Deploy the folder to the existing Vercel project or GitHub repository.
4. The Firebase configuration in app.js currently points to the existing project:
   poultry-medicine-manager-93b79
5. Do not change Firestore collection paths; the app uses users/{uid}/{collection}.

This update adds Android-matching business category choices and profile fields,
local light/dark theme preference, desktop-site layout toggle, and category accent
colors while preserving the existing web modules and Firebase data paths.

Validation:
- JavaScript syntax checked with Node.js.
- HTML file references the provided style.css and app.js.
- Firebase/browser runtime and live Firestore behavior still need to be tested
  after deployment in the user's Firebase/Vercel environment.
