# Privacy Policy for Orange Music

**Effective date:** April 27, 2026
**Last updated:** April 27, 2026

Orange Music ("we", "the app") is a music player that lets you play local audio files, recognize songs, control playback by voice, and listen together with friends. This policy explains what data the app handles and why.

## 1. Data we collect

Orange Music is a **local-first** application. Most of your data never leaves your device.

| Data | Where it lives | Why |
|---|---|---|
| Email and password (account) | Encrypted on your device | Lets you sign in and use co-listening / shared playlists |
| Music library metadata (titles, artists, durations) | On your device | Lets the player browse and search your music |
| Playlists, favorites, listening history | On your device | App functionality |
| Microphone audio (RECORD_AUDIO) | Processed in real time, **not stored, not uploaded** | Voice control commands and music recognition only |
| Co-listening session data (current track, playback position) | Sent only to the friend you invited, over an encrypted connection | Real-time synchronization |
| Crash diagnostics | On your device | Lets you report bugs |

We do **not** collect: location, contacts, SMS, call logs, browsing history, advertising identifiers, or biometric data.

## 2. Microphone permission (RECORD_AUDIO)

The app requests `RECORD_AUDIO` for two optional features:

1. **Voice control** — recognizing spoken commands (e.g. "play", "pause", "next track").
2. **Music recognition** — identifying a song playing nearby.

Audio captured for these features is processed in real time and **discarded immediately** after the command is recognized or the song is identified. Audio is **not stored on your device, not uploaded to any server, and not shared with any third party.**

You may deny this permission at install time or revoke it at any time in your device settings; the rest of the app continues to work normally.

## 3. Other Android permissions we request

- **READ_MEDIA_AUDIO / READ_EXTERNAL_STORAGE** — to read music files on your device.
- **INTERNET / ACCESS_NETWORK_STATE** — to enable co-listening with friends and to share tracks.
- **POST_NOTIFICATIONS** — to show playback controls in the notification shade.
- **FOREGROUND_SERVICE** — so playback continues when the app is in the background.

## 4. Data sharing with third parties

We do **not sell, rent, or share** your personal data with third parties for advertising or analytics. The app contains **no advertising SDKs and no third-party trackers**.

When you choose to share a track via WhatsApp (using the system share sheet), the chosen content is handed to WhatsApp; from that point WhatsApp's own privacy policy applies.

## 5. Data security

Account credentials are stored using cryptographic hashing (SHA-256 with per-account salt) on your device. Co-listening connections use TLS. We have no servers that hold a copy of your library or account data.

## 6. Children's privacy

Orange Music is not directed at children under 13. We do not knowingly collect personal data from children under 13.

## 7. Your rights

Because all personal data is stored locally on your device:
- You can **delete all data** by uninstalling the app or by using the in-app "Sign out and erase data" option.
- You can **export** your library and playlists from in-app Settings.
- We have no servers to issue a subject-access request against — the data is already in your possession.

## 8. Changes to this policy

If we change this policy, we will update the "Last updated" date at the top and, for material changes, show an in-app notice the next time you open the app.

## 9. Contact

For privacy questions, email: **orangemusic.privacy@example.com**

(Replace this address before publishing — Google Play requires a working contact.)
