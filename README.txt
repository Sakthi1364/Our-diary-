OUR DIARY - PRIVATE TWO-PERSON PWA

WHAT IT DOES
- Temporary PeerJS IDs; no app account or chat archive.
- Both phones enter the same six-digit room code (default: 191430); no temporary IDs or separate password exchange. The first phone waits and the second joins automatically.
- Text chat and encrypted photo/video file transfer over a live peer connection.
- WebRTC video/audio calls with camera and microphone toggles.
- Chat content is kept only in the open page's memory; closing/reloading clears it.

IMPORTANT LIMITATIONS
- This starter uses the public PeerJS cloud signalling service. It handles connection setup and may see temporary IDs and connection metadata. It is not a zero-metadata or audited secure-messenger service.
- Chat/file payloads use an ephemeral ECDH key exchange and AES-GCM; video/audio use WebRTC encrypted transport. The room code is only a room locator, not strong authentication.
- Peer-to-peer media may fail on restrictive mobile networks because this free starter does not configure a TURN relay. No app can promise zero data exposure or prevent screenshots/screen recording by the recipient.
- No push notifications. Both people need to open the app. Browser notifications are not configured.
- Public PeerJS signalling availability/limits can change. This is a prototype, not a security-audited production messenger.

FREE DEPLOYMENT WITH GITHUB PAGES
1. Create a new GitHub repository (public repositories are free for GitHub Pages).
2. Upload index.html, manifest.json, sw.js and icon.svg to the repository root.
3. In Settings -> Pages, choose Deploy from a branch, select main and / (root), then Save.
4. Open the published HTTPS URL in Chrome on each Android phone.
5. Chrome menu -> Add to Home screen / Install app.

JOIN THE ROOM
1. Both people open the same published app page.
2. Both enter 191430 and tap Connect.
3. The first phone waits; the second phone automatically joins. Chat and file sharing unlock after the encrypted handshake.
4. Start call to begin a video call. Tap Disconnect & clear this session when finished.

SECURITY NOTE
The six-digit code is fixed and easy to guess. Anyone who knows it may try to enter when the room is available. Do not post it publicly or use this prototype for highly sensitive conversations. For stronger access control, use a randomly generated private invite code.

TEST FIRST
Test with non-sensitive messages and a small image. Verify connection, file transfer, and calls on both Wi-Fi and mobile data before relying on it.
