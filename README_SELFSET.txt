SELFSET — Updated Design & Features

This package contains the updated SelfSet web app files.

Included changes:
- App branding: SelfSet
- Interface text styling: uppercase (brand wordmark keeps its case)
- Olive accent color: #93977E
- Custom color meanings: add palette colors, write/edit meanings, remove entries, and apply custom colors to calendar days
- Subtle color-mark feedback sound, with a toggle
- Optional mobile vibration feedback, with a toggle
- Smooth calendar day color transitions
- Month metrics: red/yellow/green counts, day streak, marked days, consistency percentage
- Supportive, non-punitive calendar behavior
- Google sign-in and Firestore cloud sync retained

Deploy
1. Replace the existing files in your GitHub Pages repository with the files in this ZIP.
2. In Firebase Console > Firestore Database > Rules, publish firestore.rules if not already published.
3. In Firebase Authentication > Settings > Authorized domains, ensure gi0008.github.io is authorized.
4. Wait for GitHub Pages deployment, then open the site and test Google sign-in and sync.

Notes
- Custom colors and preferences are stored locally and included in the signed-in user's Firestore calendar document.
- Existing day marks should remain compatible with the prior version.
- Haptics are browser/device-dependent and may not work on all desktop browsers.
- Sound effects are generated locally by the browser and do not require audio files.
- The Firebase web configuration is client-side by design; access is controlled by Authentication and Firestore Rules.

LANGUAGE: Use the GE / EN control in the header to switch Georgian and English. The selected language persists locally and syncs to cloud with signed-in data.
