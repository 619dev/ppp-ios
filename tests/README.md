# Security and localization tests

Version **2.8.5**, iOS build **64**. Run from the `ppp-ios` repository root:

2.8.5 retains iPhone Duo / iOS 27.1 support for folded, partially open and fully open layouts, Mac-inspired wide-screen conversation panes, iPhone 17 family layouts, and full-display backgrounds without white safe-area bands. The deployment target remains iOS 16; build with Xcode 27.1 or newer. Detailed layout contracts and honest per-device coverage are in [iPhone compatibility](ios-device-compatibility.md).

```bash
npm ci
npm run test:security
npm run test:attachments
npm run test:media-cache
npm run test:timeline
npm run test:federated-chat
npm run test:i18n
npm run build
npx cap sync ios
```

The iOS Simulator build command is in the [main README](../README_EN.md#6-build-for-the-simulator-from-the-command-line). Use `CODE_SIGNING_ALLOWED=YES` and keep local signing enabled for Keychain access. Clean compilation caches before a clean-build check, while preserving simulator data and Keychain. Automated checks and the signed Simulator build passed on 2026-10-17, and the user confirmed manual testing passed. Detailed real-device and two-client coverage was not recorded.

On 2026-10-20, 2.6.1 (50) passed a clean frontend build, Capacitor sync, signature verification and a clean signed Simulator build targeting iPhone 17 Pro Max / iOS 27.0. The app launched into an existing signed-in session. Duo / iOS 27.1 login screenshots were inspected folded, partially open and fully open; this does not establish signed-in split-pane, keyboard, camera, microphone or APNs acceptance on every device.

On 2026-11-13, 2.6.5 (51) passed the frontend build, Capacitor sync, all three test commands, and an unsigned iOS Simulator Debug build. The generated app and Share Extension plists both report 2.6.5 (51). A second Simulator build used `CODE_SIGNING_ALLOWED=YES`, passed signature verification, and launched on iPhone 17 Pro Max / iOS 27.0. The user confirmed manual testing passed.

On 2026-11-19, 2.6.6 (52) passed a clean frontend build, Capacitor sync, security/sync, attachment, eight-language and media-cache suites. A fresh DerivedData Debug build targeting iPhone Duo / iOS 27.1 passed with `CODE_SIGNING_ALLOWED=YES` using Xcode 27.2 / iOS 27.2 SDK. App and Share Extension version fields are 2.6.6 (52), and deep strict signature verification passed. On 2026-11-19, a clean Release archive and IPA export completed with `CODE_SIGNING_ALLOWED=YES`; the app and Share Extension both report 2.6.6 (52), and signature verification passed. Upload to App Store Connect completed successfully; Apple processing was pending at upload completion. Local distribution artifacts are in `release/2.6.6/` and are excluded from Git. The build was installed and launched on Duo; the fully open two-column login page was visually confirmed. The user confirmed manual testing passed on 2026-11-19; detailed per-fold-state screenshot coverage was not recorded.

## 2.6.6 shared-client update (2026-11-19)

Absorbs shared client `79746d7`. The media-cache suite verifies persistent bytes, concurrent download deduplication, reconnect refresh, offline fallback, account isolation and unavailable storage. Timeline retains its mounted list and restores scrolling after detail/composer navigation; uploads show progress and block publishing until completion. Native Keychain and asynchronous ciphertext cache flushing remain intact.

## Cryptographic and synchronization coverage

The client security tests use the real sodium signatures,
X25519/secretbox encryption, PBKDF2 and AES-GCM. HTTP, WebSocket, identity-key
loading and encrypted-secret persistence are replaced with in-memory adapters.
They cover both copies of signed messages, message/context/signature tampering,
exact identity plaintext and AEAD binding, missing/wrong passwords, the complete
three-message mutual handshake, repeated proofs, stale challenges, unsigned
messages after pinning and substituted identity keys.

The group suite additionally covers signed key distribution using server-published identities,
message type/sender/group/epoch/nonce/ciphertext tampering, authenticated nickname
display, concurrent key publication, revoked-member exclusion, old-key failure on
new ciphertext, multi-epoch catch-up, unsigned history labelling and account
isolation. The sync suite covers more than 100 pages, ciphertext persistence
before cursor advancement (including an asynchronous native-cache flush), storage/network failures and account changes.

The attachment suite checks authenticated downloads, access-token refresh, external URL rejection, legacy R2 URL mapping, relative avatar normalization and same-origin fallback.

## Server integration test

The upstream Paperphone-plus repository contains the server and its MySQL integration fixtures. Use its `client/tests/README.md` for server test setup. Use server revision `d12cc71` or later for federation and admin repair. Run server integration checks separately from the iOS suites.

## Protocol and trust model

Both contacts need a client build incorporating these changes. Older clients cannot parse the signed
header. Legacy unsigned messages are explicitly labelled before identity
verification; once a peer is pinned, unsigned messages are refused, including
old unsigned history. Pins are local, account-scoped Keychain secrets.
A changed identity requires a new offline password check and explicit initiation
from the contact's identity-verification action.

The existing 12-group safety-number algorithm is retained. It uses the local
identity key and the peer identity key; the password-authenticated verification
transcript also binds both identities, the sender signing key, the safety
number, a fresh challenge and the receipt of the other party's challenge.
AES-GCM encrypts exactly `paperphone.app`, with the full transcript as AAD.
Ed25519 signs the resulting encrypted private-message envelope. A green badge
requires a valid peer proof and a password-authenticated receipt for the local
challenge. A signature alone is not evidence that a previously unknown key
belongs to the intended person.

The existing registration API's `kem_pub` field actually contains an Ed25519
signing public key. The signed path uses that field as a signing key and uses
X25519 encryption rather than passing it to ML-KEM and silently falling back.
This change does not introduce working post-quantum key registration. A future
migration must add a separate signing-key field and publish real ML-KEM keys.


## Group protocol and upgrade behavior
Deploy the updated upstream server and upgrade every participating group client together. New group messages
require signatures and sender-key encryption. Existing unencrypted groups are
migrated once, and encryption cannot be disabled through the API. Available
legacy history remains readable with an explicit unsigned warning and no badge.
Existing encrypted history whose sender key was already lost before this change
cannot be recovered cryptographically.

Sender Key distributions and group signatures use identities published by the
server. Live group messages check the current member list and epoch. History
uses the sender's published user keys and the exact historical Sender Key.
Members can exchange new group messages with the private text appearance password
locked or without completing a private handshake. Older messages protected by
that extra password still require it. The group message signature covers group ID, sender ID, key epoch,
client message ID, message type, identity/signing keys, nonce, nickname and
ciphertext. Only successful signature verification produces a green message badge;
missing decryption keys keep the content locked and eligible for retry. Badges are not loaded as trusted state from the encrypted message cache.

Membership changes advance a server-enforced monotonic epoch under a group row
lock. Old sender-key publications cannot authorize sends in a new epoch. Uploads
must cover exactly the current recipients, including an encrypted self copy,
and each sender can publish only once per epoch. The same lock serializes sends
and uploads against leave/kick/join. Online clients rotate on notification;
offline clients discover the durable epoch when reconnecting and before sending.
New key distribution requires published encryption and signing keys for the current recipients.

Historical distributions for continuing recipients are retained by epoch,
including distributions authored by members who later leave. All distributions
addressed to a departed member are removed, and membership checks prevent further
message/key downloads or sending. Rejoining starts a new membership interval.
Already-held old keys and already-read messages cannot be remotely erased from
a departed member's device; rotation prevents those keys decrypting future
messages. Group membership and ordering remain server-authoritative; this is
not an MLS membership-consensus implementation and cannot prevent an authorized
member from sharing plaintext or keys.

Catch-up uses server_seq, not session.last_active. A short database barrier
serializes message allocation/commit with sync reads so a global cursor cannot
skip an uncommitted lower sequence. The client paginates to completion, retains
ciphertexts awaiting keys, selects exact historical key versions, retries after
key recovery, deduplicates replays and saves its ciphertext cache before
advancing the account-scoped cursor. Group history also paginates by immutable sequence rather than timestamps,
with no fixed total-history cap. The existing auto-delete retention remains
in effect; already-expired messages are intentionally unavailable.

## Automatic trust refresh

Opening a private profile refreshes published identity keys, rechecks the pin,
and replays relevant signed verification receipts from history. An unlocked
presentation password resumes or initiates a pending handshake automatically.
Repeated opens share an in-flight refresh and preserve the existing challenge;
automatic retries are throttled. Key changes revoke trust without replacing the
pin. Opening the group member list refreshes the member-key snapshot and
propagates fresh keys to existing contact caches. Both views refresh on
focus/visibility. Private profiles update their verification labels and badges
when trust changes.

## Friendship acceptance

Use two accounts on the updated server. Verify an existing one-sided accepted
friendship is visible to both accounts after running repair in the server admin dashboard. From a profile, remove
the friendship and confirm both online lists refresh. Reconnect an offline
client and confirm its list refreshes. Send a new request, accept it on the other
account, and verify both contact lists and pending requests update.

## Eight-language validation

Run `npm run test:i18n` from the repository root to validate all security-related text keys
in Chinese, English, Japanese, Korean, French, German, Russian and Spanish.
The suite checks explicit coverage (without fallback), duplicate keys,
placeholder consistency, current-language error rendering and verbatim handling
of protocol constants and user-supplied text.


## Manual acceptance and boundaries

Use two compatible native clients to verify password setup/unlock, both directions of the handshake, profile refresh, focus/visibility refresh and changed-key rejection. Reopen profiles while verification is pending to confirm that challenges survive and retries are throttled. Exchange group messages with two accounts that have never completed a private handshake and with the text appearance password locked. Check signed and unsigned history, older messages protected by the extra password, key rotation after leave/kick, offline reconnect and pending-key recovery. Check all eight languages, especially interpolated errors, verification prompts and the green badge's meaning.

Version 2.6.0 (build 49) was archived, exported and successfully uploaded to App Store Connect on 2026-10-17; Apple processing was pending at upload completion. Upload success does not establish App Store approval or availability. Tests of this shared source do not validate published native clients or Docker images. Local caches retain at most 2,000 messages per conversation; server-side auto-delete and attachment retention remain applicable. Message signing does not end-to-end encrypt uploaded file bytes, and no upgrade can recreate previously lost keys.

See the [main README](../README_EN.md) and [中文说明](../README.md) for operating requirements. The client suites use cryptographic implementations with mocked transport/persistence; upstream server fixtures use real database/routes with transport signature fixtures. They provide regression coverage, not an independent audit or a native-device UI test.

## 2.6.7 update (2026-11-20)

Absorbs shared client `43cca72`: Profile account-deletion settings offer 3, 6, 12, 24 or 36 months without login, reset after each successful login. Immediate deletion verifies the current password. Password recovery requires an already enabled authenticator and its current six-digit TOTP code; the new password must contain 6–128 characters, and existing device sessions are revoked. Deploy the matching server supporting `/api/users/account-deletion`, `/api/users/delete`, `/api/auth/reset-password` and `account_deleted` events. Native Keychain, notifications, media caching and adaptive layouts are retained. Package, Profile footer, app and Share Extension use 2.6.7 (build 53).

For manual acceptance on iPhone 18 Pro Max / iOS 27.0, Check inactivity-period load/save/retry, password-confirmed deletion and account-deleted logout, recovery with valid/invalid TOTP, mismatched password confirmation and old-session revocation. Verify the Profile footer shows 2.6.7. Server integration and destructive account actions require disposable test accounts; client localization tests cover all eight languages.

2026-11-20: clean frontend build, Capacitor sync, security/sync, attachment, media-cache and eight-language checks passed. A fresh DerivedData Debug build with `CODE_SIGNING_ALLOWED=YES` passed, followed by the final resource build. App and Share Extension plists both report 2.6.7 (53); deep strict signature verification passed.

2026-11-20: Installed and launched on iPhone 18 Pro Max / iOS 27.0; the login screen and Forgot password entry were visually confirmed. The user confirmed manual feature testing passed.

On 2026-11-20, the signed 2.6.7 (53) Release archive and IPA were exported successfully. App Store Connect accepted the upload and reported that the build was processing.

## 2.6.8 update (2026-11-25)

Syncs shared frontend `9cc5486` and adopts Lucide icons for mutual identity verification, group message status, emoji categories, call voice speed, QR scanning, and settings. Emoji input, recents, and stickers remain available.


- Open Profile and confirm the footer reads `PaperPhonePlus v2.6.8`. Complete mutual verification and confirm the green Lucide check appears on the contact profile. Open a signed group message and confirm its signature indicator.
- Open the chat emoji panel. Confirm the toolbar and category tabs use Lucide icons. Select and send an emoji, confirm it appears in Recent, then open the sticker tab and send a sticker.
- Check that the call speed control, QR scanner, language picker, and proxy controls display Lucide icons.

2026-11-25: Clean frontend build, Capacitor sync, regression checks and a clean Debug build with `CODE_SIGNING_ALLOWED=YES` passed. App and Share Extension versions and signatures were verified. The chat list rendered on iPhone 18 Pro Max / iOS 27.0. The user confirmed manual testing passed.

## 2.7.0 update (2026-12-08)

Syncs shared frontend `d12cc71`, adding read-only federated timelines and per-post public sharing. The matching server manages allowed sources, and the publishing server must enable sharing. Server 2.7.0 moves friendship repair to the admin dashboard.

With two test servers, check allowlisted sources, named and anonymous public posts, local-only post exclusion, media, paging and read-only detail controls. Test the public sharing checkbox only with a source that has enabled publishing. Verify the Profile footer shows 2.7.0.

The clean frontend build, Capacitor sync, regression checks, signed simulator build with `CODE_SIGNING_ALLOWED=YES`, and signature verification passed. The login screen rendered on iPhone 18 Pro Max. The user confirmed simulator testing passed.

## 2.7.3 update (2026-12-09)

Syncs the shared frontend through `b436003`. Enabled timeline sources appear automatically. Federation adds friend requests, end-to-end encrypted private text, and group invitations and QR admission. New group images, video, voice, and files are encrypted before upload, with a 64 MiB per-file limit. Calls remain local to the server. Federation requires compatible servers.

On two compatible HTTPS servers, verify automatic source tabs, cross-server friend requests and private text, group invitation acceptance and QR join. Check encrypted group media, single and mixed batch exports, and local-only calls. Run `npm run test:attachments` for encryption, byte-limit, and tamper checks. Verify the Profile footer shows 2.7.3.

The clean frontend build, regression checks, and signed simulator build passed. The user confirmed manual testing passed on iPhone 18 Pro Max.

## 2.7.6 update (2026-12-12)

Syncs shared frontend `e924d32` and upgrades the LiveKit client used for voice and video calls to 2.26.3.

On compatible clients, check incoming and outgoing private calls, group voice and video calls, mute and camera controls, reconnect, and hang-up. Verify the Profile footer shows 2.7.6.

Clean frontend build, Capacitor sync, regression checks, and the signed simulator build with `CODE_SIGNING_ALLOWED=YES` passed. The app launched on iPhone 18 Pro Max. The user confirmed manual testing passed.

## 2.7.7 update (2026-12-13)

Syncs shared frontend `baeb638`. Timeline restores scroll position on detail and system back navigation, reuses list and detail snapshots for five minutes, and supports manual refresh. The feed loads video covers, and media persists across reconnects with an IndexedDB fallback. Text appearance unlocks manually in Message privacy, with automatic locking still available.

The Timeline test uses Chrome (override with `CHROME_BIN`) and a local loopback server. On iOS, open details midway down the feed, use both back controls, switch tabs, and check manual refresh. Confirm media reuse, manual text appearance unlock, automatic locking, and the Profile footer.

Clean frontend build, Capacitor sync, regression checks, and the signed simulator build with `CODE_SIGNING_ALLOWED=YES` passed. The chat list rendered on iPhone 18 Pro Max. The user confirmed manual testing passed.

## 2.8.0 update (2026-12-14)

Syncs the shared frontend through `2b58260`. Timeline and Moments skip black frames when creating video covers and use a placeholder if no usable frame is found. Profile highlights Message privacy while text appearance is locked, with a dismissible reminder. New Timeline posts default to federated visibility when the server enables publishing; users can clear the checkbox before posting. The matching server handles bulk repair of existing covers.

Upload a video with a black intro and visible later frames, then upload an all-black clip. Verify cover selection and placeholder playback in Timeline and Moments. Check the Profile reminder and both dismissal options, the federation checkbox on a publishing-enabled server, and the 2.8.0 footer.

The clean frontend build, regression checks, and signed simulator build with `CODE_SIGNING_ALLOWED=YES` passed. The chat list rendered on iPhone 18 Pro Max. The user confirmed manual testing passed.

## 2.8.1 update (2026-12-15)

Syncs shared frontend `894b93f`. Federated private chats support encrypted media attachments and emoji, and federated conversations appear in the chat list. Text selection remains available in editors while ordinary interface elements avoid accidental selection. End-to-end federation testing requires compatible servers.

The federated chat browser test uses Chrome and a loopback server. On iOS, check federated conversations, media send and export, emoji, and text selection in the composer. Confirm local attachment export and the Profile footer.

The clean frontend build, regression checks, and signed simulator build with `CODE_SIGNING_ALLOWED=YES` passed. The chat list rendered on iPhone 18 Pro Max. Manual feature testing is pending.

## 2.8.2 update (2026-12-15)

Syncs shared frontend `f88cb24`. Cross-server private chats share the standard chat screen and support replies, batch downloads, media previews, voice effects, read receipts, typing indicators, and synchronized expiry. Cross-server chats hide the tab bar and call controls. Both sites require compatible servers and clients.

On two compatible servers, verify replies, attachment export, voice effects, typing, receipts, and expiry in both directions. Verify the Profile footer shows 2.8.2.

The clean frontend build, regression checks, and signed simulator build with `CODE_SIGNING_ALLOWED=YES` passed. The chat list rendered on iPhone 18 Pro Max. Manual feature testing is pending.

## 2.8.3 update (2026-12-15)

Syncs shared frontend `77fe11f`. Cross-server profiles open from Contacts or the chat title and show presence and safety numbers, with local private remarks and signed identity verification. Both sites require compatible servers.

On two compatible servers, open profiles from both entry points, check presence, edit and clear a private remark, compare safety numbers, and complete mutual identity verification. Verify the Profile footer shows 2.8.3.

Clean frontend build, regression checks, and signed simulator build with `CODE_SIGNING_ALLOWED=YES` passed. The chat list rendered on iPhone 18 Pro Max. The user confirmed manual testing passed.

## 2.8.4 update (2026-12-17)

Syncs shared frontend `fae4b11`. Direct calls and group meetings require LiveKit end-to-end media encryption. Deploy compatible servers and clients together. Devices need WebRTC encoded transforms. Calls stop if encryption cannot be established.

`npm run test:security` covers signed media key delivery and synthetic LiveKit frame encryption, rotation and tamper rejection. Native acceptance requires a compatible server and peers. Check direct audio/video, a third meeting participant joining and leaving, reconnects, and rejection when encryption is unavailable. Check the Profile footer for 2.8.4.

Clean frontend build, regression checks, and signed simulator build with `CODE_SIGNING_ALLOWED=YES` passed. The chat list rendered on iPhone 18 Pro Max. The user confirmed manual testing passed.

## 2.8.5 update

Syncs shared frontend `e77042e`. After an administrator resets an account identity on a compatible server, the client enrolls fresh keys at authenticated login. iOS stages candidate keys in Keychain and activates them after authentication.

The security suite covers candidate persistence, successful enrollment and device mismatch. Validate the full flow on a compatible server with a disposable account, including TOTP, retry after an interrupted login and the Profile footer.

Clean frontend build, automated regression checks, and signed simulator build with `CODE_SIGNING_ALLOWED=YES` passed. The login screen rendered on iPhone 18 Pro Max. The user confirmed manual testing passed.
