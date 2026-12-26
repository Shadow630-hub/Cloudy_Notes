# Cloudy Notes (v1.0 MVP — Testing Build)

Cloudy Notes is a lightweight, offline-first Flutter notepad app backed by Firebase Authentication and Cloud Firestore[cite: 15, 16]. It keeps each user's notes isolated under `users/{userId}/notes/{noteId}` with real-time updates and local caching so you can keep working even without an active connection[cite: 15, 16].

> **⚠️ Under Development — Temporary Testing Notice**
> This build is **under active development** and is shared strictly for **temporary testing and feedback**. Do **not** treat it as a production release or store sensitive/irreplaceable data in it. Features, UI, and cloud schemas may change or reset during upcoming iterations.

---

## Current Status

- **Included (MVP):** Email/password authentication, user-isolated notes, create/edit/delete with confirmation, real-time `StreamBuilder` sync, offline persistence (unlimited cache), and release APK distribution[cite: 15, 16].
- **Deferred (v2+):** Search bar filtering, polished/advanced UI themes, pinning/archiving, biometric/PIN lock, exports, and iOS/TestFlight builds[cite: 15, 16].

---

## How to Install (Android APK)

1. Download **`app-release.apk`** from the repository's **Releases** section (or the link shared with you) onto your Android phone.
2. Open the APK file. If prompted, allow **Install unknown apps** for your browser or file manager.
3. Complete the installation and open **Cloudy Notes**.
4. **Sign up** with an email and password to create your own isolated workspace (or sign in with an existing test account)[cite: 15, 16].

> **Note:** Android APKs do not run on iPhones; iOS requires a separate Xcode/TestFlight build.

---

## Testing Guide & What to Check

Please test the following flows and share any bugs, rough edges, or UX notes via GitHub Issues or email:

1. **Auth & Session Persistence:** Sign up, close the app completely, and reopen it—confirm you stay signed in[cite: 15, 16].
2. **CRUD & Real-Time Sync:** Create a note, edit its title/body, and delete it with confirmation; verify updates appear across sessions/devices without manual refresh[cite: 15, 16].
3. **Offline Mode & Auto-Sync:**
   - Turn on **Airplane Mode**.
   - Create or edit a note and confirm the editor returns promptly without hanging.
   - Turn **Airplane Mode off** and confirm the changes sync to the cloud.
4. **Account Isolation:** Sign in with a second test account and confirm you cannot see another user's notes[cite: 15, 16].

### Helpful Details to Include in Feedback

- Phone model and Android version (e.g., Realme, Android 14/15)
- Whether you were **Online** or in **Airplane Mode**
- Steps to reproduce + screenshot or screen recording (if available)

---
## Contact & Feedback
If you run into any issues or have suggestions during testing, please open a GitHub Issue or reach out directly:

**Email**: *hassanmuzammal566@gmail.com*

## For Developers (Local Build)

```bash
flutter pub get
flutter analyze
flutter test
flutter build apk --release 
