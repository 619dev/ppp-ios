# PaperPhone+ iOS Client

**ppp-ios** — The iOS native client fork of PaperPhone+, wrapping the React web app into a native iOS application using Capacitor.

[![React](https://img.shields.io/badge/React-19-blue)](#) [![TypeScript](https://img.shields.io/badge/TypeScript-5.7-blue)](#) [![Capacitor](https://img.shields.io/badge/Capacitor-8-green)](#) [![Vite](https://img.shields.io/badge/Vite-6-purple)](#) [![License: AGPL v3](https://img.shields.io/badge/License-AGPL%20v3-blue.svg)](LICENSE)

🌐 **中文版：** [README.md](README.md)

---

## Changelog

The complete release history has moved to [changelog.md](changelog.md).

Version **2.8.5** (iOS build 64) supports identity enrollment after an account reset.

### iPhone Duo and iPhone 17 family support

- Backgrounds fill the display while one content shell avoids native safe areas, camera/system rails and the keyboard, preventing duplicated inset padding and white bands.
- Duo uses a single column when folded and adapts to available bounds when partially or fully open. Wide login screens use two columns; the authenticated workspace uses a Mac-inspired conversation sidebar and detail pane.
- Adaptive layouts cover iPhone 17, 17 Pro, 17 Pro Max, 17e and Air, including rotation, dialogs, context menus and video framing.
- Login layouts were visually checked in all three Duo / iOS 27.1 states. A clean, locally signed 2.6.1 build launched and restored an existing account on iPhone 17 Pro Max / iOS 27.0. This is not full functional acceptance across all five models; Apple offers no 27.0.1 simulator, so that patch still needs a physical-device check. See the [device compatibility and acceptance record](tests/ios-device-compatibility.md).

---

## About

This repository is the **iOS native client** fork of [PaperPhone+](https://github.com/619dev/Paperphone-plus). PaperPhone+ is a WeChat-style end-to-end encrypted instant messaging application featuring stateless ECDH + XSalsa20-Poly1305 per-message encryption with forward secrecy.

This project uses [Capacitor](https://capacitorjs.com/) to package the React + TypeScript frontend as a native iOS application, with APNS push notification support. It is available on the [App Store](https://apps.apple.com/us/app/paperphoneplus/id6769265178).

---

## Features

| Feature | Description |
|---------|-------------|
| 🔐 End-to-End Encryption | Stateless ECDH + XSalsa20-Poly1305, per-message ephemeral keys, forward secrecy |
| ✅ Identity Verification and Signatures | Ed25519-signed private/group messages; private mutual verification using the shared text appearance password, with trust revoked on key changes |
| 🗝️ Secure Local Keys | Identity and group Sender Keys are held in the iOS Keychain; chat caches use a device-bound AES-256-GCM key |
| 📹 Video/Voice Calls | LiveKit SFU-based private and group voice/video calls |
| 🧑‍🏫 Meeting Controls | Host mute-all, discussion/lecture modes, participant list, and speaking status |
| 🎙️ Real-time Voice Changer | 3 modes (0.8x / 1.0x / 1.2x), powered by Web Audio API |
| 👥 Group Chat | Up to 2000 members; new messages require signatures and Sender Key encryption, with epoch rotation on membership changes |
| 💬 Messaging | Text, images, videos, documents, voice messages, emoji, and Telegram stickers; batch-download up to 20 file messages at once |
| 🗂️ File Storage | Supports server-local storage and legacy R2 URL migration; profile and social media are permanent while chat attachments use temporary storage |
| 🔏 Message Privacy | Optional extra password and eight text appearances, with manual unlock in Message privacy |
| 🎨 Native-oriented UI | Platform system typography, content-first message surfaces, iPhone safe areas, and system accessibility preferences |
| 📴 Offline Browsing | Caches contacts, groups, chat history, Moments, Timeline posts, and media, with one-tap cleanup |
| 📷 QR Scanner | Uses native `BarcodeDetector` with a `jsQR` fallback for iOS WKWebView |
| 🌐 Moments | Post updates, likes, comments, tag-based visibility control |
| 📰 Timeline | Xiaohongshu-style waterfall feed, anonymous posting supported |
| 🔔 Native Notifications | Uses Apple Push Notification Service (APNS) for remote push and local notifications for foreground messages; Web Push and OneSignal are not included |
| 🔴 App Badge | Keeps the iOS home-screen badge synchronized with the in-app unread count |
| 🌍 Multi-language | Chinese, English, Japanese, Korean, French, German, Russian, Spanish |
| 🔑 Two-Factor Auth | TOTP (Google Authenticator compatible) + recovery codes |
| 📱 Persistent Sessions | Keeps users signed in across network, proxy, or IP changes; signs out only on explicit server revocation |

---

## 🔐 Extra-encrypted text appearance: design and security boundary

This feature is **extra insurance on top of the existing end-to-end encryption (E2EE)**. It does not replace E2EE with a visual encoding, and it never bypasses or weakens the original encryption. Signed private messages use X25519 key agreement and XSalsa20-Poly1305 encryption; groups use authenticated Sender Keys. Both paths bind Ed25519 message signatures. Identity private keys and group Sender Keys remain protected by iOS Keychain.

When enabled, every private message is processed in this order:

1. The sender first protects the message body with the extra password shared by both participants. PBKDF2-SHA-256 (210,000 iterations and a random salt) derives an AES-256-GCM key; every message has an independent random IV and an authentication tag for integrity.
2. The complete extra-encryption frame (version, salt, IV, and ciphertext) is then encoded with one of eight selectable text appearances. This is not merely decorative character substitution: the visible characters carry the extra encrypted ciphertext.
3. That appearance ciphertext then enters the project's original encryption path: private-chat E2EE. The server still receives the original E2EE ciphertext plus metadata required for delivery.
4. The recipient reverses the order: first decrypt the original E2EE layer, then decode the text-appearance frame and decrypt the body with the extra password.

The extra password is never uploaded, synchronized automatically, or distributed by the server. Both people in a private chat must set the same password. Text appearances do not need to match: every message carries its own appearance identifier, so the recipient automatically detects and decodes the sender's choice. For example, one person may send Buddhist text while another sends Hangul; if the extra password matches, both decrypt normally. A user's appearance setting controls only the ciphertext appearance of messages they send. If the password is missing, locked, or different, messages are still sent and received normally and the original E2EE layer still decrypts successfully, but the app can display only the appearance ciphertext—not the original text.

The app does not persist the extra password. While unlocked it exists only in the current process memory; locally, the app stores only a random salt and AES-GCM verification data used to check whether an entered password is correct. Users can lock immediately or automatically 5, 15, 30, or 60 minutes after the app leaves the foreground. This layer adds an independent shared secret beyond E2EE; it does not replace a strong password, device lock, or system secure storage, and it cannot provide absolute protection on a fully compromised device while the password remains in memory.

Unlock text appearance manually under Profile → Message privacy. A correct password restores plaintext display. While locked, messages remain visible in their encrypted text appearance.

## Friendships, group encryption and upgrades

- The Profile footer displays `PaperPhonePlus v2.8.5`. The app and Share Extension both use 2.8.5 (build 64).
- Deploy an upstream server revision containing `d3e95fe` and `0d65d79`, and upgrade participating group clients together. The server 2.7.0 admin dashboard can repair one-sided accepted friendships. User profiles support sending friend requests and removing a friendship from both lists. The client refreshes friends on `friendship_changed` and reconnect.
- New group messages use Sender Key encryption and Ed25519 signatures. Group member keys come from the server; live messages also check current membership and key epoch. Group messaging works without private verification or an unlocked text appearance password. Older group messages with text appearance encryption still need their original password, and history with missing Sender Keys remains pending recovery.
- Private contacts complete mutual identity verification with a shared text appearance password. Green private identity badges reflect local trust records. Changed identity or signing keys require offline confirmation and re-verification.
- Keychain holds trust records, identity private keys and group keys. Device-key-encrypted offline caches are persisted before sync cursors advance, and signatures are rechecked after restart.
- The registration API's `kem_pub` contains an Ed25519 signing key. The signed path does not provide ML-KEM post-quantum key agreement. Version 2.7.3 encrypts new group attachments before upload. Existing attachments retain their original format.
- See [test instructions](tests/README.md) for regression commands and manual acceptance, and [the changelog](changelog.md) for preserved release history.

## Tech Stack

```
Frontend
  React 19 + TypeScript 5.7 + Vite 6
  Zustand — State management
  libsodium-wrappers-sumo — Curve25519 / XSalsa20-Poly1305 (WebAssembly)
  crystals-kyber-js — Retained library (the 2.6.0 signed protocol does not use ML-KEM)
  LiveKit Client 2.26.3 — SFU-based private and group voice/video calls
  Web Audio API — Real-time voice modulation
  jsQR — QR decoding fallback for iOS WKWebView

Native Layer (Capacitor 8)
  @capacitor/ios — iOS native bridge
  @capacitor/push-notifications — APNS push
  @capacitor/local-notifications — Local notifications
  @capacitor/splash-screen — Splash screen
  @capacitor/status-bar — Status bar control
  @capacitor/app — App lifecycle
  @capawesome/capacitor-badge — iOS app badge synchronization
```

---

## Project Structure

```
ppp-ios/
├── index.html                  # HTML entry point
├── capacitor.config.ts         # Capacitor config (appId, HTTPS scheme, etc.)
├── vite.config.ts              # Vite build configuration
├── package.json                # Dependencies
├── tsconfig.json               # TypeScript configuration
├── ios/                        # Xcode native project directory
├── src/
│   ├── main.tsx                # React entry point
│   ├── App.tsx                 # Routing + auth guard
│   ├── index.css               # Design system (themes, safe areas, accessibility)
│   ├── api/                    # HTTP + WebSocket clients
│   ├── crypto/
│   │   ├── ratchet.ts          # ECDH + XSalsa20-Poly1305 encryption
│   │   ├── keystore.ts         # 4-layer private key persistence
│   │   └── groupCrypto.ts      # Group encryption (Sender Key protocol)
│   ├── hooks/                  # React Hooks
│   ├── i18n/                   # Internationalization (8 languages)
│   ├── store/                  # Zustand state management
│   ├── components/             # Shared components
│   ├── contexts/               # React Contexts
│   ├── utils/                  # Utility functions
│   └── pages/
│       ├── Login.tsx           # Login / Registration
│       ├── Chats.tsx           # Conversation list
│       ├── Chat.tsx            # Chat window
│       ├── Contacts.tsx        # Contact list
│       ├── Discover.tsx        # Discovery page
│       ├── Profile.tsx         # Settings
│       ├── UserProfile.tsx     # Contact profile
│       ├── GroupInfo.tsx        # Group info
│       ├── Moments.tsx         # Moments (social feed)
│       └── Timeline.tsx        # Timeline (waterfall feed)
├── public/                     # Static assets and offline media-cache service worker (no Web Push)
├── assets/                     # App assets
├── dist/                       # Build output
└── build/                      # Build artifacts
```

---

## Requirements

- **Node.js** ≥ 22.22
- **npm** ≥ 9
- **Xcode** ≥ 27.1 (with the iOS 27.1 SDK for iPhone Duo; the deployment target remains iOS 16)
- **Swift Package Manager** (Capacitor-managed iOS native dependencies)
- macOS (required for iOS development)

---

## Getting Started

### 1. Clone the Repository

```bash
git clone <repo-url> && cd ppp-ios
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Local UI Development

```bash
npm run dev
# Open http://localhost:5173
```

This command is only for development-time UI inspection. The project no longer ships or deploys a standalone Web/PWA client.

### 4. Build and Sync to iOS

```bash
# Build the frontend
npm run build

# Sync to Capacitor iOS project
npx cap sync ios

# Open in Xcode
npx cap open ios
```

### 5. Run in Xcode

1. Select your target device or simulator in Xcode
2. Configure signing (Signing & Capabilities)
3. Click Run (⌘R)

### 6. Build for the Simulator from the Command Line

Simulator builds must retain Xcode's `Sign to Run Locally` signature because identity keys and encrypted caches depend on the native Keychain. Do not pass `CODE_SIGNING_ALLOWED=NO`; it produces an app without the correct signing context and can make an existing signed-in session show a near-blank secure-key recovery error at startup.

```bash
xcodebuild \
  -project ios/App/App.xcodeproj \
  -scheme App \
  -configuration Debug \
  -sdk iphonesimulator \
  -destination 'platform=iOS Simulator,id=<SIMULATOR_UDID>' \
  -derivedDataPath /tmp/ppp-ios-simulator-signed \
  CODE_SIGNING_ALLOWED=YES \
  ONLY_ACTIVE_ARCH=YES \
  ARCHS=arm64 \
  build
```

Installing over the existing simulator app preserves its login state and Keychain. Uninstall first only when account and local data should intentionally be erased.

---

## 2.8.5

Syncs shared frontend `e77042e`. After an administrator resets an account identity on a compatible server, the client enrolls fresh keys at authenticated login. iOS stages candidate keys in Keychain and activates them after authentication.

Clean frontend build, automated regression checks, and signed simulator build with `CODE_SIGNING_ALLOWED=YES` passed. The login screen rendered on iPhone 18 Pro Max. The user confirmed manual testing passed.

The signed 2.8.5 (64) Release archive and IPA passed verification. App Store Connect accepted the upload and began processing.

## 2.8.4

Syncs shared frontend `fae4b11`. Direct calls and group meetings require LiveKit end-to-end media encryption. Deploy compatible servers and clients together. Devices need WebRTC encoded transforms. Calls stop if encryption cannot be established.

Clean frontend build, regression checks, and signed simulator build with `CODE_SIGNING_ALLOWED=YES` passed. The chat list rendered on iPhone 18 Pro Max. The user confirmed manual testing passed.

On 2026-12-17, the signed 2.8.4 (63) Release archive and IPA passed verification. App Store Connect accepted the upload and began processing.

## 2.8.3

Syncs shared frontend `77fe11f`. Cross-server profiles open from Contacts or the chat title and show presence and safety numbers, with local private remarks and signed identity verification. Both sites require compatible servers.

Clean frontend build, regression checks, and signed simulator build with `CODE_SIGNING_ALLOWED=YES` passed. The chat list rendered on iPhone 18 Pro Max. The user confirmed manual testing passed.

On 2026-12-15, the signed 2.8.3 (62) Release archive and IPA passed verification. App Store Connect accepted the upload and began processing.

## 2.8.2

Syncs shared frontend `f88cb24`. Cross-server private chats share the standard chat screen and support replies, batch downloads, media previews, voice effects, read receipts, typing indicators, and synchronized expiry. Cross-server chats hide the tab bar and call controls. Both sites require compatible servers and clients.

The clean frontend build, regression checks, and signed simulator build with `CODE_SIGNING_ALLOWED=YES` passed. The chat list rendered on iPhone 18 Pro Max. Manual feature testing is pending.

## 2.8.1

Syncs shared frontend `894b93f`. Federated private chats support encrypted media attachments and emoji, and federated conversations appear in the chat list. Text selection remains available in editors while ordinary interface elements avoid accidental selection. End-to-end federation testing requires compatible servers.

The clean frontend build, regression checks, and signed simulator build with `CODE_SIGNING_ALLOWED=YES` passed. The chat list rendered on iPhone 18 Pro Max. Manual feature testing is pending.

## 2.8.0

Syncs the shared frontend through `2b58260`. Timeline and Moments skip black frames when creating video covers and use a placeholder if no usable frame is found. Profile highlights Message privacy while text appearance is locked, with a dismissible reminder. New Timeline posts default to federated visibility when the server enables publishing; users can clear the checkbox before posting. The matching server handles bulk repair of existing covers.

The clean frontend build, regression checks, and signed simulator build with `CODE_SIGNING_ALLOWED=YES` passed. The chat list rendered on iPhone 18 Pro Max. The user confirmed manual testing passed.

On 2026-12-14, the signed 2.8.0 (59) Release archive and IPA passed verification. App Store Connect accepted the upload and began processing.

## 2.7.7

Syncs shared frontend `baeb638`. Timeline restores scroll position on detail and system back navigation, reuses list and detail snapshots for five minutes, and supports manual refresh. The feed loads video covers, and media persists across reconnects with an IndexedDB fallback. Text appearance unlocks manually in Message privacy, with automatic locking still available.

Clean frontend build, Capacitor sync, regression checks, and the signed simulator build with `CODE_SIGNING_ALLOWED=YES` passed. The chat list rendered on iPhone 18 Pro Max. The user confirmed manual testing passed.

On 2026-12-13, the signed 2.7.7 (58) Release archive and IPA passed verification. App Store Connect accepted the upload and began processing.

## 2.7.6

Syncs shared frontend `e924d32` and upgrades the LiveKit client used for voice and video calls to 2.26.3.

Clean frontend build, Capacitor sync, regression checks, and the signed simulator build with `CODE_SIGNING_ALLOWED=YES` passed. The app launched on iPhone 18 Pro Max. The user confirmed manual testing passed.

On 2026-12-12, the signed 2.7.6 (57) Release archive and IPA passed verification. App Store Connect accepted the upload and began processing.

## 2.7.3

Syncs the shared frontend through `b436003`. Enabled timeline sources appear automatically. Federation adds friend requests, end-to-end encrypted private text, and group invitations and QR admission. New group images, video, voice, and files are encrypted before upload, with a 64 MiB per-file limit. Calls remain local to the server. Federation requires compatible servers.
The clean frontend build, regression checks, and signed simulator build passed. The user confirmed manual testing passed on iPhone 18 Pro Max.

On 2026-12-09, the signed 2.7.3 (56) Release archive and IPA passed verification. App Store Connect accepted the upload and began processing.

## 2.7.0

Syncs shared frontend `d12cc71`, adding read-only federated timelines and per-post public sharing. The matching server manages allowed sources, and the publishing server must enable sharing. Server 2.7.0 moves friendship repair to the admin dashboard.

The clean frontend build, Capacitor sync, regression checks, signed simulator build with `CODE_SIGNING_ALLOWED=YES`, and signature verification passed. The login screen rendered on iPhone 18 Pro Max. The user confirmed simulator testing passed.

On 2026-12-08, the signed 2.7.0 (55) Release archive and IPA passed verification. App Store Connect accepted the upload and began processing.

## 2.6.8

Syncs shared frontend `9cc5486` and adopts Lucide icons for mutual identity verification, group message status, emoji categories, call voice speed, QR scanning, and settings. Emoji input, recents, and stickers remain available.
2026-11-25: Clean frontend build, Capacitor sync, regression checks and a clean Debug build with `CODE_SIGNING_ALLOWED=YES` passed. App and Share Extension versions and signatures were verified. The chat list rendered on iPhone 18 Pro Max / iOS 27.0. The user confirmed manual testing passed.

On 2026-11-25, the signed 2.6.8 (54) Release archive and IPA export passed verification. App Store Connect accepted the upload and began processing.

## 2.6.7

Absorbs shared client `43cca72`: Profile account-deletion settings offer 3, 6, 12, 24 or 36 months without login, reset after each successful login. Immediate deletion verifies the current password. Password recovery requires an already enabled authenticator and its current six-digit TOTP code; the new password must contain 6–128 characters, and existing device sessions are revoked. Deploy the matching server supporting `/api/users/account-deletion`, `/api/users/delete`, `/api/auth/reset-password` and `account_deleted` events. Native Keychain, notifications, media caching and adaptive layouts are retained. Package, Profile footer, app and Share Extension use 2.6.7 (build 53).

2026-11-20: clean frontend build, Capacitor sync, security/sync, attachment, media-cache and eight-language tests passed. The Debug build with fresh DerivedData passed with `CODE_SIGNING_ALLOWED=YES`. The user confirmed manual testing passed on iPhone 18 Pro Max / iOS 27.0.

On 2026-11-20, the signed 2.6.7 (53) Release archive and IPA were exported successfully. App Store Connect accepted the upload and reported that the build was processing.

## 2.6.6

Version 2.6.6 (build 52) absorbs shared client `79746d7`: persistent media caching, Moments/Timeline media display, video covers and scroll restoration. Native iOS integrations and Duo layouts are retained. On 2026-11-19, a clean Release archive and IPA export completed with `CODE_SIGNING_ALLOWED=YES`; the app and Share Extension both report 2.6.6 (52), and signature verification passed. Upload to App Store Connect completed successfully; Apple processing was pending at upload completion. Local distribution artifacts are in `release/2.6.6/` and are excluded from Git.

On 2026-11-19, 2.6.6 (52) passed a clean frontend build, Capacitor sync, security/sync, attachment, eight-language and media-cache suites. A fresh DerivedData Debug build targeting iPhone Duo / iOS 27.1 passed with `CODE_SIGNING_ALLOWED=YES` using Xcode 27.2 / iOS 27.2 SDK. App and Share Extension version fields are 2.6.6 (52), and deep strict signature verification passed. On 2026-11-19, a clean Release archive and IPA export completed with `CODE_SIGNING_ALLOWED=YES`; the app and Share Extension both report 2.6.6 (52), and signature verification passed. Upload to App Store Connect completed successfully; Apple processing was pending at upload completion. Local distribution artifacts are in `release/2.6.6/` and are excluded from Git. The build was installed and launched on Duo; the fully open two-column login page was visually confirmed. The user confirmed manual testing passed on 2026-11-19; detailed per-fold-state screenshot coverage was not recorded. Xcode 27.2 displays Duo in Device Hub; use Closed / Partially Open / Open for screenshot capture.

## 2.6.5 build and upload status

The frontend production build, Capacitor sync, security and offline sync regressions, attachment tests, and eight-language checks passed. The signed iOS Simulator Debug build and manual testing passed. On 2026-11-13, a clean Release archive and IPA export completed with `CODE_SIGNING_ALLOWED=YES`. Both the app and Share Extension report 2.6.5 (51). The build was successfully uploaded to App Store Connect and was processing at upload completion. Local distribution artifacts are in `release/2.6.5/`. See the [device compatibility and acceptance record](tests/ios-device-compatibility.md) for previous device coverage.

## History: 2.6.0 build and upload status

On 2026-10-17, a clean frontend build, security/sync/localization/attachment regressions and a signed Simulator build passed, followed by successful manual testing. The Release archive and IPA were generated, and 2.6.0 (49) was successfully uploaded to App Store Connect. Apple was processing the package at upload completion; consult the console for subsequent TestFlight availability and App Store review status.

Build caches include `dist/`, `node_modules/.vite/`, `build/`, `ios/App/build/`, `tsconfig.tsbuildinfo` and the DerivedData directory selected for the build. Preserve simulator data and Keychain when clearing compilation caches.

Local outputs are in `release/2.6.0/`: `PaperPhonePlus-2.6.0.xcarchive`, `PaperPhonePlus-2.6.0.ipa` and export/upload configuration. These local artifacts are not committed to Git. Distribution builds use Release, `generic/platform=iOS` and `CODE_SIGNING_ALLOWED=YES`. Export and verify both app and Share Extension versions before using the upload configuration for App Store Connect. Signing certificates, provisioning profiles and Apple account authorization must be configured locally.

---

## APNS Push Notification Setup

This project uses APNS (Apple Push Notification Service) for remote notifications and Capacitor Local Notifications for messages received while the app is active. Web Push and OneSignal have been removed from the frontend entry point, settings UI, service worker, and static assets.

### Prerequisites

1. A valid Apple Developer account
2. Create an APNS Key (.p8 file) in the Apple Developer Portal
3. Enable Push Notifications capability in Xcode

### Backend Configuration

Configure in the backend `server/.env`:

```env
APNS_TEAM_ID=your_team_id
APNS_KEY_ID=your_key_id
APNS_PRIVATE_KEY="-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----"
APNS_BUNDLE_ID=com.fm619tech.paperphoneplus
APNS_SANDBOX=false    # Use true for TestFlight, false for App Store
```

Or use the official push relay (no Apple credentials needed):

```env
APNS_RELAY_URL=https://619.chat
APNS_RELAY_KEY=EzmpqftbsENaRUO6BTABxLV96q7RuEDyokXJr1DWdDjL54cLg7yXVUQqydCQvxrX
```

When a push or message arrives, or a conversation is marked as read, the app recalculates the total unread count and synchronizes the iOS home-screen badge.

---

## Group Meetings

Group voice and video meetings use a LiveKit SFU, so each device maintains only one upstream connection and can scale better for multi-party calls. The backend `/api/calls/meeting-token` endpoint supplies meeting credentials and participant limits; a full deployment therefore requires a LiveKit service configured on the backend.

- The meeting creator becomes the host and can mute everyone.
- In discussion mode, participants can unmute themselves. Switching to lecture mode mutes non-host participants and prevents them from unmuting.
- The client enables adaptive stream and dynacast to reduce bandwidth usage in multi-party video meetings.

---

## Login Session Behavior

Ordinary network loss, WebSocket reconnection, proxy changes, IP changes, or a single HTTP 401 response do not immediately clear local login state. The client signs out only after an explicit server signal for session revocation, forced logout, account disablement, or account deletion.

---

## Upstream Project

This project is the iOS client fork of [619dev/PaperPhonePlus](https://github.com/619dev/Paperphone-plus). The upstream project contains the full backend (Rust/Axum) and frontend source code.

This repository maintains only the iOS client and does not include backend deployment templates. Use the current upstream documentation for the matching server:
- 🐳 [Server deployment and migration](https://github.com/619dev/Paperphone-plus/blob/main/DEPLOY_EN.md) (including Docker Compose)
- 📡 [LiveKit meetings and call deployment](https://github.com/619dev/Paperphone-plus/blob/main/MEETING_DEPLOYMENT.md)
- 🔔 Native push notifications (iOS APNS / Android FCM and ntfy)

---

## License

This project is licensed under the [GNU Affero General Public License v3.0 (AGPL-3.0)](LICENSE), consistent with the upstream project [619dev/PaperPhonePlus](https://github.com/619dev/Paperphone-plus).

In summary:
- ✅ Free to use and deploy for individuals and organizations
- ✅ Modification is permitted
- ⚠️ If you provide a modified version as a network service, you **must release the modified source code**
- ⚠️ Derivative works **must use the same license** (AGPL-3.0)

See the [LICENSE](LICENSE) file for the full license text.

---

## Acknowledgments

- [PaperPhone+](https://github.com/619dev/Paperphone-plus) — Upstream project
- [Capacitor](https://capacitorjs.com/) — Cross-platform native runtime
- [libsodium](https://doc.libsodium.org/) — Cryptographic library
- [CRYSTALS-Kyber](https://pq-crystals.org/kyber/) — Post-quantum cryptography

2026-11-20: Installed and launched on iPhone 18 Pro Max / iOS 27.0; the login screen and Forgot password entry were visually confirmed. The user confirmed manual feature testing passed.
