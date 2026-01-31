DSA Multi-language Mini Platform

What this solves:
- User can write code in MANY languages (Python/Java/C++/C#/Dart/etc.) because code is executed in Judge0 sandbox.
- Platform is still static (single HTML file).
- Next works even if wrong (teacher requirement).
- Shows final score like 18/20.
- Shows per-question T (Correct) / N (Wrong) and full judge logs.
- Leaderboard is localStorage by default; optional Cloud leaderboard via Firebase Firestore.
- Leaderboard rows are clickable -> show user's best attempt details.

SETUP (required for multi-language):
1) Click "Setup" (top right)
2) Judge0 Base URL:
   - Default: https://ce.judge0.com
   - If it doesn't work due to CORS/limits, use RapidAPI Judge0 or self-host Judge0 and put that URL.
3) Judge0 API Key:
   - Optional. Fill only if your Judge0 instance requires X-Auth-Token.

Firebase (optional for cloud leaderboard):
1) Firebase Console -> Project settings -> Web app -> firebaseConfig
2) Firestore must be enabled.
3) Firestore Rules for demo/test mode:
   allow read, write: if true;

Run:
- Use VS Code Live Server or any static host.
