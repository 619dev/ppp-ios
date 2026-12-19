# iPhone adaptive layout validation

Version **2.8.5**, build **64** retains iPhone Duo adaptation for folded, partially open and fully open displays.

Target: iPhone Duo on iOS 27.1, and iPhone 17 / 17 Pro / 17 Pro Max / 17e / Air on iOS 27 (including the 27.0.1 device update). Keep the deployment target at iOS 16; build with Xcode 27.1 or newer for Duo display support.

## Layout contract

- UIKit creates the Capacitor controller from the scene's `Main` storyboard. Scene URL callbacks forward both cold and warm links to Capacitor.
- The WebView paints edge to edge and follows the keyboard layout guide. On iOS 17+, `usesBottomSafeArea = false` prevents an unpainted strip below the WebView when the keyboard is hidden. Its current safe insets are published to CSS after navigation and on native layout changes.
- Native content inset adjustment is disabled. The HTML root paints its background across the full display, and applies native safe areas once around `app-shell`. The shell resets descendant inset variables to zero and establishes the containing block for fixed overlays. Context menu touch coordinates are converted into this coordinate system. Do not size from `UIScreen.main` or identify layouts by model name.
- Native pages fill the available width. Login cards scroll vertically on short screens and use two columns at 760pt of available content width. The authenticated workspace shows a Mac-style conversation sidebar at 760pt width and 460pt height; smaller bounds use single-column routing. The routed detail remains mounted when the sidebar appears or disappears. Browser layout keeps its existing maximum width.
- iPhone supports portrait and both landscape orientations. Remote call video uses aspect fit to avoid cropping when the window's aspect ratio changes.

## 2.6.1 validation record (2026-10-20)

Passed: frontend production build, signed arm64 simulator build with the iOS 27.1 SDK, property-list validation, security tests, attachment tests and localization tests.

Duo / iOS 27.1 (24A94425): final UI launched and visually inspected on outer, open inner and partially open inner displays. The former white trailing and bottom bands are now painted with the app background. On the wide inner display, the two-column login shows all fields, language choices and legal links together. This is layout smoke coverage, not a full signed-in functionality test.

iPhone 17 Pro Max / iOS 27.0 (24A434): after clearing build caches and old build directories, a clean signed 2.6.1 (50) build passed, the app and extension version fields were checked, and the app launched into an existing account's Discover page. Data and Keychain were preserved. The other four models have not completed final-build functional acceptance. Apple did not offer a downloadable 27.0.1 simulator; validate that exact patch on a physical device. The installed 27.1 runtime only advertises iPhone Duo as a compatible device.

## 2.6.6 validation record (2026-11-19)

On 2026-11-19, 2.6.6 (52) passed a clean frontend build, Capacitor sync, security/sync, attachment, eight-language and media-cache suites. A fresh DerivedData Debug build targeting iPhone Duo / iOS 27.1 passed with `CODE_SIGNING_ALLOWED=YES` using Xcode 27.2 / iOS 27.2 SDK. App and Share Extension version fields are 2.6.6 (52), and deep strict signature verification passed. On 2026-11-19, a clean Release archive and IPA export completed with `CODE_SIGNING_ALLOWED=YES`; the app and Share Extension both report 2.6.6 (52), and signature verification passed. Upload to App Store Connect completed successfully; Apple processing was pending at upload completion. Local distribution artifacts are in `release/2.6.6/` and are excluded from Git. The build was installed and launched on Duo; the fully open two-column login page was visually confirmed. The user confirmed manual testing passed on 2026-11-19; detailed per-fold-state screenshot coverage was not recorded.

Xcode 27.2 exposes the running Duo through Device Hub. Use Closed, Partially Open and Open controls for screenshot capture; keep existing simulator data and Keychain.

## 2.6.5 validation record (2026-11-13)

A signed 2.6.5 (51) build launched after an in-place install on iPhone 17 Pro Max / iOS 27.0. The user confirmed manual testing passed.

## Manual release checks

1. On each phone, launch with and without an existing account. Verify the header, navigation, chat composer and home-indicator area.
2. Focus login fields and the chat composer with the software keyboard enabled. The viewport should shrink above a docked keyboard, and the focused field, submit/send controls and modal content should remain reachable by scrolling. Dismiss the keyboard and confirm the viewport expands again.
3. On Duo, repeat closed, open and partially open, in both rotations. Fold while typing and while a modal is open; preserve input and navigation state.
4. Confirm the Profile footer displays `PaperPhonePlus v2.8.5` and that the app and Share Extension report 2.8.5 (64). Open the attachment/export picker, QR scanner, notifications, privacy unlock and incoming/outgoing call UI. Verify long translated labels and large accessibility text.
5. Exercise camera, microphone, APNs, background/foreground and active calls on physical devices. Simulator launch screenshots do not establish those hardware and server-backed behaviors.

References: [Apple Duo preparation](https://developer.apple.com/iphone-duo/prepare/), [UIKit scene migration](https://developer.apple.com/documentation/uikit/transitioning-to-the-uikit-scene-based-life-cycle).

## 2.6.7 update (2026-11-20)

Absorbs shared client `43cca72`: Profile account-deletion settings offer 3, 6, 12, 24 or 36 months without login, reset after each successful login. Immediate deletion verifies the current password. Password recovery requires an already enabled authenticator and its current six-digit TOTP code; the new password must contain 6–128 characters, and existing device sessions are revoked. Deploy the matching server supporting `/api/users/account-deletion`, `/api/users/delete`, `/api/auth/reset-password` and `account_deleted` events. Native Keychain, notifications, media caching and adaptive layouts are retained. Package, Profile footer, app and Share Extension use 2.6.7 (build 53).

For manual acceptance on iPhone 18 Pro Max / iOS 27.0, Check inactivity-period load/save/retry, password-confirmed deletion and account-deleted logout, recovery with valid/invalid TOTP, mismatched password confirmation and old-session revocation. Verify the Profile footer shows 2.6.7. Server integration and destructive account actions require disposable test accounts; client localization tests cover all eight languages.

2026-11-20: clean frontend build, Capacitor sync, security/sync, attachment, media-cache and eight-language checks passed. A fresh DerivedData Debug build with `CODE_SIGNING_ALLOWED=YES` passed, followed by the final resource build. App and Share Extension plists both report 2.6.7 (53); deep strict signature verification passed.

2026-11-20: Installed and launched on iPhone 18 Pro Max / iOS 27.0; the login screen and Forgot password entry were visually confirmed. The user confirmed manual feature testing passed.

On 2026-11-20, the signed 2.6.7 (53) Release archive and IPA were exported successfully. App Store Connect accepted the upload and reported that the build was processing.

## 2.6.8 update (2026-11-25)

Syncs shared frontend `9cc5486` and adopts Lucide icons for mutual identity verification, group message status, emoji categories, call voice speed, QR scanning, and settings. Emoji input, recents, and stickers remain available.

2026-11-25: Clean frontend build, Capacitor sync, regression checks and a clean Debug build with `CODE_SIGNING_ALLOWED=YES` passed. App and Share Extension versions and signatures were verified. The chat list rendered on iPhone 18 Pro Max / iOS 27.0. The user confirmed manual testing passed.

## 2.7.0 update (2026-12-08)

Syncs shared frontend `d12cc71`, adding read-only federated timelines and per-post public sharing. The matching server manages allowed sources, and the publishing server must enable sharing. Server 2.7.0 moves friendship repair to the admin dashboard.

The clean frontend build, Capacitor sync, regression checks, signed simulator build with `CODE_SIGNING_ALLOWED=YES`, and signature verification passed. The login screen rendered on iPhone 18 Pro Max. The user confirmed simulator testing passed.

## 2.7.3 update (2026-12-09)

Syncs the shared frontend through `b436003`. Enabled timeline sources appear automatically. Federation adds friend requests, end-to-end encrypted private text, and group invitations and QR admission. New group images, video, voice, and files are encrypted before upload, with a 64 MiB per-file limit. Calls remain local to the server. Federation requires compatible servers.

The clean frontend build, regression checks, and signed simulator build passed. The user confirmed manual testing passed on iPhone 18 Pro Max.

## 2.7.6 update (2026-12-12)

Syncs shared frontend `e924d32` and upgrades the LiveKit client used for voice and video calls to 2.26.3.

Clean frontend build, Capacitor sync, regression checks, and the signed simulator build with `CODE_SIGNING_ALLOWED=YES` passed. The app launched on iPhone 18 Pro Max. The user confirmed manual testing passed.

## 2.7.7 update (2026-12-13)

Syncs shared frontend `baeb638`. Timeline restores scroll position on detail and system back navigation, reuses list and detail snapshots for five minutes, and supports manual refresh. The feed loads video covers, and media persists across reconnects with an IndexedDB fallback. Text appearance unlocks manually in Message privacy, with automatic locking still available.

Clean frontend build, Capacitor sync, regression checks, and the signed simulator build with `CODE_SIGNING_ALLOWED=YES` passed. The chat list rendered on iPhone 18 Pro Max. The user confirmed manual testing passed.

## 2.8.0 update (2026-12-14)

Syncs the shared frontend through `2b58260`. Timeline and Moments skip black frames when creating video covers and use a placeholder if no usable frame is found. Profile highlights Message privacy while text appearance is locked, with a dismissible reminder. New Timeline posts default to federated visibility when the server enables publishing; users can clear the checkbox before posting. The matching server handles bulk repair of existing covers.

The clean frontend build, regression checks, and signed simulator build with `CODE_SIGNING_ALLOWED=YES` passed. The chat list rendered on iPhone 18 Pro Max. The user confirmed manual testing passed.

## 2.8.1 update (2026-12-15)

Syncs shared frontend `894b93f`. Federated private chats support encrypted media attachments and emoji, and federated conversations appear in the chat list. Text selection remains available in editors while ordinary interface elements avoid accidental selection. End-to-end federation testing requires compatible servers.

The clean frontend build, regression checks, and signed simulator build with `CODE_SIGNING_ALLOWED=YES` passed. The chat list rendered on iPhone 18 Pro Max. Manual feature testing is pending.

## 2.8.2 update (2026-12-15)

Syncs shared frontend `f88cb24`. Cross-server private chats share the standard chat screen and support replies, batch downloads, media previews, voice effects, read receipts, typing indicators, and synchronized expiry. Cross-server chats hide the tab bar and call controls. Both sites require compatible servers and clients.

The clean frontend build, regression checks, and signed simulator build with `CODE_SIGNING_ALLOWED=YES` passed. The chat list rendered on iPhone 18 Pro Max. Manual feature testing is pending.

## 2.8.3 update (2026-12-15)

Syncs shared frontend `77fe11f`. Cross-server profiles open from Contacts or the chat title and show presence and safety numbers, with local private remarks and signed identity verification. Both sites require compatible servers.

Clean frontend build, regression checks, and signed simulator build with `CODE_SIGNING_ALLOWED=YES` passed. The chat list rendered on iPhone 18 Pro Max. The user confirmed manual testing passed.

## 2.8.4 update (2026-12-17)

Syncs shared frontend `fae4b11`. Direct calls and group meetings require LiveKit end-to-end media encryption. Deploy compatible servers and clients together. Devices need WebRTC encoded transforms. Calls stop if encryption cannot be established.

Clean frontend build, regression checks, and signed simulator build with `CODE_SIGNING_ALLOWED=YES` passed. The chat list rendered on iPhone 18 Pro Max. The user confirmed manual testing passed.

## 2.8.5 update

Syncs shared frontend `e77042e`. After an administrator resets an account identity on a compatible server, the client enrolls fresh keys at authenticated login. iOS stages candidate keys in Keychain and activates them after authentication.

Clean frontend build, automated regression checks, and signed simulator build with `CODE_SIGNING_ALLOWED=YES` passed. The login screen rendered on iPhone 18 Pro Max. The user confirmed manual testing passed.
