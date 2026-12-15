# KolorGram 3.0 — Render deployment

KolorGram 3.0 is an expanded messenger starter project for mobile and desktop. It includes account registration/login, personal chats, groups, public channels, realtime text messages, reactions, profile editing, file and voice-note upload, 24-hour stories, user cloud file list, bot token creation/API, optional Kolor AI provider integration, theme preferences, admin statistics, and Socket.IO call signaling.

## Deploy to Render
1. Push the contents of this folder to the root of a GitHub repository.
2. In Render choose **New → Blueprint** and select that repository.
3. Review `render.yaml`. This configuration uses a persistent disk and paid Render service/database plans because uploaded media must survive restarts. If you choose a free plan, remove the disk and expect local uploads to be ephemeral; free services may sleep.
4. Set `ADMIN_USERNAMES` in the Render environment to a private username you control BEFORE inviting users. Register that username. Do not let other people register it.
5. Deploy and open `/health`; it should return `{"ok":true,...}`.
6. Register a fresh account. Existing users are backfilled into the official channel and receive a support DM on server startup.

## Kolor AI
To enable Kolor AI, set `OPENAI_COMPAT_URL`, `OPENAI_API_KEY`, and `OPENAI_MODEL` in Render. The URL should be the base URL of an OpenAI-compatible API (the app appends `/chat/completions`). Never put provider keys in frontend code or commit them to GitHub.

## Important feature boundaries
This is a functional MVP foundation, not a complete Telegram replacement:
- Voice notes are recorded in the browser and uploaded as audio files.
- Photo/document upload supports a restricted MIME allowlist and a 20 MB limit. Uploaded files are served from the persistent Render disk.
- Stories expire from the database after 24 hours; old media cleanup is not automated.
- Kolor Cloud stores a private file listing for the logged-in account, but this MVP does not yet implement folders, quotas, sharing, or a full cloud file browser.
- Kolor Bots supports token creation and a basic send-message HTTP endpoint; it is not yet a full bot platform with commands, webhooks, or permissions UI. Treat bot tokens as passwords.
- Audio/video call buttons are signaling placeholders. The project includes authenticated Socket.IO signaling, but a complete WebRTC media client and TURN/STUN deployment are still required before calls work end-to-end.
- Group admin role assignment endpoint exists; the member management interface is minimal.
- Security settings currently expose basic session/security information. There is no end-to-end encryption or two-factor authentication. The server can read message contents.
- The admin area currently provides statistics only, not full moderation controls.
- Stickers are not a sticker marketplace/editor; reactions and emoji insertion are available.
- No push notifications or multi-device message sync guarantees.

## Security and operations
Use HTTPS, keep `SESSION_SECRET` secret, set a private admin username, use a paid persistent disk for uploads, configure database backups, monitor logs, and test recovery. Review moderation, privacy, abuse reporting, retention, and applicable legal requirements before public launch. Never upload private keys or passwords to GitHub.

## Local development
Node.js 20+ and PostgreSQL required:
```bash
npm install
cp .env.example .env
# configure DATABASE_URL and SESSION_SECRET
npm start
```
