SELFSET Firebase setup

1) Publish the Firestore security rules:
   Firebase Console > Firestore Database > Rules
   Paste the contents of firestore.rules and click Publish.

2) Add GitHub Pages to Authentication authorized domains:
   Firebase Console > Authentication > Settings > Authorized domains
   Add: gi0008.github.io
   (If the actual GitHub Pages domain differs, add that exact host instead.)

3) Upload the contents of this ZIP to the repository root, replacing the previous files.
   Keep icon-192.png and icon-512.png.

4) Wait for GitHub Pages to deploy, then open the live site, tap Google-ით შესვლა,
   and authorize. Your marked days will sync to Firestore for this signed-in account.


Firestore security rules (also provided in firestore.rules):

rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId}/calendar/{documentId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
  }
}
