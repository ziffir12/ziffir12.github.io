# Kaç Şakir! v5 — online setup (Google sign-in, world leaderboard, Play Games)

Everything below is OPTIONAL. Without it, the game already has: guest name, local leaderboard (🤖 rows are SAMPLE placeholders), friend-challenge links and live 2-player races.

## 1. Firebase (web: Google sign-in + world leaderboard)
1. https://console.firebase.google.com → Add project (e.g. `kac-sakir`). Analytics optional.
2. Project settings → General → "Add app" → Web (</>) → register → copy the `firebaseConfig` object.
3. In `sakir-3d/kosu.html`, find the block `ONLINE CONFIG` near the bottom and replace
   `window.KACSAKIR_FIREBASE = null;` with
   `window.KACSAKIR_FIREBASE = { apiKey: "...", authDomain: "kac-sakir.firebaseapp.com", projectId: "kac-sakir", appId: "..." };`
4. Authentication → Get started → Sign-in method → enable **Google** (set support email).
5. Authentication → Settings → Authorized domains → add `ziffir12.github.io`.
6. Firestore Database → Create database (production mode, region e.g. eur3) → Rules → paste and Publish:
```
rules_version = '2';
service cloud.firestore {
  match /databases/{db}/documents {
    match /kacsakir_scores/{uid} {
      allow read: if true;
      allow create, update: if request.auth != null && request.auth.uid == uid
        && request.resource.data.keys().hasOnly(['name','score','dist','photo','updated'])
        && request.resource.data.name is string && request.resource.data.name.size() <= 16
        && request.resource.data.score is int && request.resource.data.score >= 0 && request.resource.data.score < 1000000
        && (resource == null || request.resource.data.score >= resource.data.score);
      allow delete: if false;
    }
  }
}
```
(Scores are client-submitted; these rules block edits to others' rows and absurd values but cannot stop a determined cheater — add App Check / a Cloud Function later if needed.)

## 2. Google Play Games Services (future Android APK)
1. Play Console → your app → Play Games Services → Setup → create a game project, link the app, create OAuth credentials (SHA-1 of the signing key).
2. Leaderboards → Create "Kaç Şakir Skor" (integer, higher is better) → copy the leaderboard ID (CgkI...).
3. In kosu.html set `window.KACSAKIR_PGS_LEADERBOARD = 'CgkI...';`
4. In the Android WebView wrapper, add a JS interface named `AndroidPGS` (addJavascriptInterface) implementing:
   `isSignedIn()`, `signIn()`, `signOut()`, `submitScore(leaderboardId, score)`, `showLeaderboard(leaderboardId)`,
   and report results with `webView.evaluateJavascript("onPGS({type:'signin',ok:true,id:'...',name:'...'})", null)`.
   When `AndroidPGS` exists the game automatically uses it instead of Firebase.
5. Ads in the APK: AdMob publisher pub-8384820330756770 (web H5 ads stay disabled with the placeholder ca-pub-XXXXXXXXXXXXXXXX).

## 3. Live race server (optional)
Races use the free public PeerJS server (0.peerjs.com) for matchmaking/relay and upgrade to direct WebRTC when possible.
To use your own: run `npx peer --port 9000` (PeerServer) on a host and set
`window.KACSAKIR_PEER = { host: 'your.host', port: 443, path: '/', key: 'peerjs', secure: true };`
