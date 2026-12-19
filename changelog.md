# Changelog / 更新日志

All notable changes and new features are recorded here. Historical entries below were migrated from the repository documentation.

所有重要版本改动和新特性统一记录于此。下方历史条目由仓库原有文档迁移而来。

## 2.8.5

- 同步公用前端 `e77042e`。配套服务端管理员重置单个账号的身份后，客户端在下次认证登录时登记新密钥。iOS 使用 Keychain 暂存候选密钥，认证完成后启用。
- 个人信息页底部、主应用和分享扩展更新为 2.8.5（build 64）。

- 前端干净构建、自动化回归和 `CODE_SIGNING_ALLOWED=YES` 签名编译通过。已在 iPhone 18 Pro Max 确认登录页正常显示，用户确认手测通过。

- 正式签名归档和 IPA 校验通过。App Store Connect 已接收 2.8.5（64）并开始处理。

## 2.8.4 — 2026-12-17

- 同步公用前端 `fae4b11`。私聊通话和群会议必须使用 LiveKit 端到端媒体加密。双方需升级到兼容服务端和客户端，设备也需支持 WebRTC 编码转换。无法建立加密时，通话会停止。
- 个人信息页底部、主应用和分享扩展更新为 2.8.4（build 63）。

- 前端干净构建、回归检查和 `CODE_SIGNING_ALLOWED=YES` 签名编译通过。已在 iPhone 18 Pro Max 确认聊天列表正常显示，用户确认手测通过。

- 正式签名归档和 IPA 校验通过。App Store Connect 已接收 2.8.4（63）并开始处理。

## 2.8.3 — 2026-12-15

- 同步公用前端 `77fe11f`。可从联系人或聊天标题打开跨服好友资料，查看在线状态和安全号码，设置本服私有备注并进行签名身份验证。双方需要兼容服务端。
- 个人信息页底部、主应用和分享扩展更新为 2.8.3（build 62）。

- 前端干净构建、回归检查和 `CODE_SIGNING_ALLOWED=YES` 签名编译通过。已在 iPhone 18 Pro Max 确认聊天列表正常显示，用户确认手测通过。

- 正式签名归档和 IPA 校验通过。App Store Connect 已接收 2.8.3（62）并开始处理。

## 2.8.2 — 2026-12-15

- 同步公用前端 `f88cb24`。跨服私聊复用普通私聊界面，支持引用、批量下载、媒体预览、变声录音、已读回执、输入提示和同步自动删除。跨服会话隐藏底栏和通话按钮。双方需升级到兼容服务端和客户端。
- 个人信息页底部、主应用和分享扩展统一为 2.8.2（build 61）。

- 前端干净构建、回归检查和 `CODE_SIGNING_ALLOWED=YES` 签名编译通过。已在 iPhone 18 Pro Max 启动并确认聊天列表正常显示，功能待手测。

## 2.8.1 — 2026-12-15

- 同步公用前端 `894b93f`。跨服私聊支持加密媒体附件及表情，跨服会话可从聊天列表打开。常规界面不再因长按误选文本，编辑区保留文本选择。跨服联调需要兼容服务端。
- 个人信息页底部、主应用和分享扩展统一为 2.8.1（build 60）。

- 前端干净构建、回归检查和 `CODE_SIGNING_ALLOWED=YES` 签名编译通过。已在 iPhone 18 Pro Max 启动并确认聊天列表正常显示，功能待手测。

## 2.8.0 — 2026-12-14

- 同步公用前端至 `2b58260`。时间线和朋友圈上传视频时会筛掉黑屏画面，找不到可用帧时继续发布并显示占位图。文本外观锁定时，个人信息页会标出「消息隐私」，可关闭提示。服务端启用跨服发布时，新建时间线贴文默认勾选跨服公开，发布前可取消。已有视频封面的批量修复由配套服务端处理。
- 个人信息页底部、主应用和分享扩展统一为 2.8.0（build 59）。

- 前端干净构建、回归检查和 `CODE_SIGNING_ALLOWED=YES` 签名编译通过。已在 iPhone 18 Pro Max 启动并确认聊天列表正常显示，用户确认手测通过。

- 正式签名归档和 IPA 校验通过。App Store Connect 已接收 2.8.0（59）并开始处理。

## 2.7.7 — 2026-12-13

- 同步公用前端 `baeb638`。时间线支持详情返回及系统返回后恢复阅读位置，列表和详情缓存五分钟并可手动刷新。列表仅读取视频封面，媒体缓存可跨重连复用，Cache Storage 不可用时回退到 IndexedDB。文本外观改在「消息隐私」手动解锁，继续支持自动锁定。
- 个人信息页底部读取客户端版本，主应用和分享扩展统一为 2.7.7（build 58）。

- 干净前端构建、Capacitor 同步、回归检查和 `CODE_SIGNING_ALLOWED=YES` 签名编译通过。已在 iPhone 18 Pro Max 启动并确认聊天列表正常显示，用户确认手测通过。

- 正式签名归档和 IPA 校验通过。App Store Connect 已接收 2.7.7（58）并开始处理。

## 2.7.6 — 2026-12-12

- 同步公用前端 `e924d32`，将语音和视频通话使用的 LiveKit 客户端升级至 2.26.3。
- 个人信息页底部、主应用和分享扩展统一为 2.7.6（build 57）。

- 干净前端构建、Capacitor 同步、回归检查及 `CODE_SIGNING_ALLOWED=YES` 签名编译通过。已安装并启动到 iPhone 18 Pro Max，用户已确认手测通过。

- 正式签名归档和 IPA 校验通过。App Store Connect 已接收 2.7.6（57）并开始处理。

## 2.7.3 — 2026-12-09

- 同步公用前端至 `b436003`。跨服时间线自动显示后台启用的来源，支持跨服好友申请、端到端加密文字私聊及跨服群邀请和扫码入群。新发群图片、视频、语音和文件在上传前加密，单件上限 64 MiB。音视频通话仅限本服。跨服功能需要配套服务端。
- 个人信息页底部、主应用和分享扩展统一为 2.7.3（build 56）。
- 干净前端构建、回归检查及签名模拟器编译通过，用户确认 iPhone 18 Pro Max 手测通过。

- 正式签名归档和 IPA 校验通过。App Store Connect 已接收 2.7.3（56）并开始处理。

## 2.7.0 — 2026-12-08

- 同步公用前端 `d12cc71`，新增只读跨服时间线和按帖公开设置。跨服来源由配套服务端管理，发布端须启用公开分享。服务端 2.7.0 的好友关系修复由管理后台触发。
- 个人信息页底部、主应用和分享扩展统一为 2.7.0（build 55）。

- 前端干净构建、Capacitor 同步和回归检查通过。使用 `CODE_SIGNING_ALLOWED=YES` 干净编译并校验签名后，已在 iPhone 18 Pro Max 模拟器确认登录页正常显示。用户已确认模拟器手测通过。

- 正式签名归档和 IPA 校验通过。App Store Connect 已接收 2.7.0（55）并开始处理。

## 2.6.8 — 2026-11-25

- 同步公用前端 `9cc5486`，使用 Lucide 图标呈现双方身份验证、群消息状态、表情分类、通话变声、扫码和设置控件。保留 Emoji 输入、最近使用和贴纸。
- 主应用、分享扩展和个人信息页底部统一为 2.6.8，iOS build 54。
- 2026-11-25：前端干净构建、Capacitor 同步、回归检查及使用 `CODE_SIGNING_ALLOWED=YES` 的干净 Debug 构建通过。签名及主应用和分享扩展版本校验通过。已在 iPhone 18 Pro Max / iOS 27.0 启动并确认聊天列表正常显示，用户确认手测通过。

- 正式签名归档和 IPA 校验通过。App Store Connect 已接收 2.6.8（54）并开始处理。

## 2.6.7

- 吸收公用前端 `43cca72`：个人信息页新增账号删除设置，可选择 3、6、12、24、36 个月未登录后自动删除账号，每次成功登录重新计时；立即删除账号需验证当前密码。登录页支持通过已启用的两步验证应用当前六位验证码重置密码，新密码为 6–128 个字符，重置后旧设备会话退出。服务端需部署支持 `/api/users/account-deletion`、`/api/users/delete`、`/api/auth/reset-password` 和 `account_deleted` 事件的对应更新。保留 iOS Keychain、原生通知、媒体缓存及自适应布局。个人信息页底部、客户端包、主应用与分享扩展统一为 2.6.7（build 53）。
- 2026-11-20：清理构建缓存后前端构建、Capacitor 同步、安全/同步、附件、媒体缓存、八语言检查及全新 DerivedData 签名 Debug 编译通过，使用 `CODE_SIGNING_ALLOWED=YES`；主应用与分享扩展均为 2.6.7（53），签名校验通过。iPhone 18 Pro Max / iOS 27.0 用户确认手工验收通过。

- 2026-11-20，2.6.7（53）正式归档与 IPA 导出通过，已上传 App Store Connect。上传完成时 Apple 正在处理。

## 2.6.6

- 2026-11-19：用户确认手动测试通过。

- 吸收公共前端 `79746d7`：图片、视频、音频及附件持久缓存，按账号隔离缓存；朋友圈和时间线媒体展示、视频封面及列表滚动位置恢复改进。保留 iOS Keychain、通知、分享扩展与 Duo 自适应布局。
- 主应用、分享扩展、客户端包与个人信息页底部统一为 2.6.6，iOS build 52。
- 2026-11-19：清理后前端构建、Capacitor 同步、全部五项测试命令、Duo 签名 Debug 构建和签名校验通过；使用 `CODE_SIGNING_ALLOWED=YES`。已安装启动 Duo 并确认全展开登录页正常显示，已完成正式归档、导出并成功上传 App Store Connect，等待 Apple 处理。
- Absorbed persistent media caching and timeline improvements from the shared client; retained native iOS integrations and adaptive layouts.

## 2.6.5

- 同步上游好友关系修复和群聊加密模式（`d3e95fe`、`0d65d79`、`8b364e5`）。个人资料支持添加和双向删除好友，关系变更和重连会刷新列表。旧数据库需由升级后的上游服务端执行修复。
- 群聊使用服务端公布的成员公钥分发 Sender Key 并验证签名，私聊身份验证和文本外观密码独立于新群消息。旧群消息的额外密码仍可用于解密对应历史。
- 主应用、分享扩展、客户端包和个人信息页底部版本统一为 2.6.5，iOS build 51。2026-11-13 模拟器手动测试通过，清理构建缓存后使用 `CODE_SIGNING_ALLOWED=YES` 完成正式归档和 IPA 导出，并成功上传 App Store Connect。上传完成时 Apple 正在处理。
- Updated friendship synchronization, group Sender Key encryption and signature verification. Upgraded upstream servers repair one-sided accepted friendships at startup. Private password verification remains independent of group messaging.

## 2.6.1

- 主应用、分享扩展及个人信息页底部版本号统一为 2.6.1，iOS build 50。
- 补齐 iOS 27 Scene 生命周期；调整 iPhone 17 系列及 Duo 的安全区域、全屏背景与宽屏分栏布局，修复白色空白边带。
- 本地开发版本，尚未归档或上传 App Store Connect；沿用 2.6.0 服务端协议。

## 2.6.0

- 个人信息页底部版本号为 `PaperPhonePlus v2.6.0`；更新中英文说明及 iOS 测试文档，修正群加密、身份验证、后量子协议范围和测试路径说明。

- 同步上游 `bc1d6e0`（2.6.0）：私聊/群聊签名、联系人双向身份验证及密钥变更提示、群密钥验证和历史轮换恢复。
- 身份验证信任记录使用 iOS Keychain，保留 APNS、本地通知、角标、系统文件导出和分享扩展。
- 离线同步等待原生加密缓存持久化后再推进游标；缓存不保存正文或签名验证结果，写入按顺序执行。
- 同步八种语言的安全提示和附件鉴权/头像规范化修复。
- 主应用及分享扩展版本更新为 2.6.0，build 49。需配套 2.6.0 服务端。
- 已通过前端构建、安全/同步/多语言/附件回归测试、Capacitor 同步和使用 `CODE_SIGNING_ALLOWED=YES` 的 iOS Simulator Debug 构建；用户已确认手工测试通过。
- 2026-10-17 已完成 Release 正式归档、IPA 导出并成功上传 App Store Connect（2.6.0 / 49）；上传结束时等待 Apple 处理。
- 清理失效的云部署模板入口，更新中英文部署链接、构建缓存及签名要求、测试和上传状态。
- Absorbs upstream signed messaging, mutual identity verification, authenticated group key distribution, epoch history recovery, localization, and attachment fixes while retaining native iOS integrations.
- Stores identity trust records in Keychain and awaits serialized encrypted cache persistence before advancing sync cursors; cached verification flags are discarded.
- Clean signed Simulator builds and manual testing passed; the Release archive and IPA were uploaded to App Store Connect on 2026-10-17 (2.6.0 / 49), pending Apple processing at upload completion.
- Removed obsolete deployment-template links and refreshed upstream deployment references, signing/cache instructions and release status.

---

## 2.5.2

- Synchronized the iOS client with the upstream `2.5.2` frontend while preserving iOS-specific Keychain storage, encrypted local caches, Share Extension integration, APNS registration, local notifications, and badge synchronization.
- Added private/group chat batch downloads for up to 20 image, video, voice, or file messages, including original-filename handling, progress display, and partial-failure reporting.
- Fixed iOS batch downloads to use a native Files export sheet instead of unsupported WKWebView `blob:` downloads; success is now reported only after the user chooses a destination, while cancellation leaves the selection intact without a false completion message.
- Added server-local file storage compatibility. Avatars, group avatars, Moments, and Timeline media now request permanent storage, while private/group chat attachments use temporary storage governed by the server retention policy.
- Added startup discovery of the server's legacy R2 public URL so previously stored file links can be transparently mapped to the authenticated file endpoint; the last successful mapping remains available while offline or when connected to an older server.
- Fixed legacy avatar rendering across chats, contacts, profiles, group views, Moments, Timeline, notifications, and call overlays by applying the same legacy-file URL mapping already used by post media.
- Updated the frontend package, Profile display, main iOS target, and Share Extension to `2.5.2` (iOS build `48`).
- Regenerated the production frontend, synchronized the Capacitor iOS project, and verified the TypeScript/Vite build, `git diff --check`, and an unsigned iOS Simulator compile.

- 将 iOS 客户端同步至上游前端 `2.5.2`，同时保留 iOS 专用的 Keychain 安全存储、加密本地缓存、系统分享扩展、APNS 注册、本地通知和主屏角标同步。
- 私聊和群聊新增批量下载：可一次选择最多 20 条图片、视频、语音或普通文件消息，并支持原始文件名处理、下载进度及部分失败提示。
- 修复 iOS 批量下载：改用原生“文件”导出面板，不再依赖 WKWebView 不支持的 `blob:` 下载；仅在用户选定保存位置后提示成功，取消操作不会误报完成并会保留当前选择。
- 适配服务器本地文件存储：用户头像、群头像、朋友圈和时间线媒体请求永久存储；私聊及群聊附件使用由服务端保留策略管理的临时存储。
- 启动时读取服务端旧 R2 公共地址配置，将历史文件链接透明映射到鉴权文件接口；离线或连接旧版服务端时继续使用上次成功获取的映射。
- 修复历史头像在聊天、联系人、资料页、群组、朋友圈、时间线、通知和通话界面无法显示的问题；头像现在与帖子媒体使用相同的旧文件地址迁移映射。
- 前端包、个人信息页、iOS 主目标及 Share Extension 统一更新为 `2.5.2`（iOS build `48`）。
- 已重新生成生产前端、同步 Capacitor iOS 工程，并通过 TypeScript/Vite 构建、`git diff --check` 和无签名 iOS Simulator 编译验证。

---

## 2.5.1

- Synchronized the iOS client with the upstream `2.5.1` frontend while preserving iOS-specific Keychain storage, encrypted local caches, Share Extension integration, APNS registration, local notifications, and badge synchronization.
- Removed Web Push and OneSignal initialization, subscription management, browser notification controls, SDK loader, worker, and related source modules.
- Removed the obsolete iOS PWA detection and “Add to Home Screen” guide from Profile, together with its translations in all eight supported languages; the project no longer ships a standalone Web/PWA client.
- Simplified the service worker to offline-shell and media caching only. Uploaded images, video, and audio responses now use the dedicated media cache with `Vary`-independent lookup.
- Regenerated the production frontend and synchronized the Capacitor iOS project.
- Updated the application and native targets to version `2.5.1` (iOS build `47`), including the version shown at the bottom of Profile.
- Corrected the simulator build procedure to retain Xcode's `Sign to Run Locally` signature. Disabling code signing caused native Keychain access to fail during secure-state hydration and displayed a near-blank startup error for existing sessions.
- Verified the TypeScript/Vite production build, Capacitor iOS synchronization, and a locally signed arm64 Debug build on an iPhone 17 Pro Max simulator while preserving the existing Keychain-backed session.

- 将 iOS 客户端同步至上游前端 `2.5.1`，同时保留 iOS 专用的 Keychain 安全存储、加密本地缓存、系统分享扩展、APNS 注册、本地通知和主屏角标同步。
- 移除 Web Push 与 OneSignal 的初始化、订阅管理、浏览器通知设置、SDK 加载脚本、Worker 及相关源码模块。
- 移除个人信息页中过时的 iOS PWA 检测、“添加到主屏幕”引导及全部 8 种语言文案；项目不再提供独立 Web/PWA 客户端。
- Service Worker 现仅负责离线外壳与媒体缓存；上传的图片、视频和音频响应使用独立媒体缓存，并支持忽略 `Vary` 的缓存查找。
- 重新生成生产前端资源并同步 Capacitor iOS 工程。
- 应用及原生目标统一更新为 `2.5.1`（iOS build `47`），包括个人信息页底部显示的版本号。
- 修正模拟器编译流程，必须保留 Xcode 的 `Sign to Run Locally` 本地签名。关闭代码签名会使原生 Keychain 在安全状态恢复阶段访问失败，并导致已有登录态显示近似白屏的启动错误页。
- 已通过 TypeScript/Vite 生产构建、Capacitor iOS 同步，并在保留现有 Keychain 登录态的情况下通过 iPhone 17 Pro Max 模拟器 arm64 本地签名 Debug 编译与启动验证。

---

## 2.4.9

- Introduced the latest PaperPhone design system: platform-native typography, calmer gold controls, solid readable message surfaces, and reduced decorative gradients and glow.
- Improved iPhone safe-area handling for headers and bottom navigation in portrait and landscape orientations.
- Added accessibility fallbacks for reduced motion, reduced transparency, and increased contrast preferences.
- Added an authenticated startup prompt for the optional extra-encryption password. When Message privacy is enabled but locked, users can unlock after login, see a localized error for an incorrect password, or cancel and continue viewing appearance ciphertext.
- The unlock prompt is also restored after manual or automatic background locking, with localized copy in all eight supported languages.
- Updated the app and native targets to version `2.4.9` (iOS build `46`), including the version shown at the bottom of Profile.

- 引入最新 PaperPhone 设计系统：改用平台原生字体，收敛金色主控件样式，消息气泡使用稳定、易读的实体表面，并减少装饰性渐变与光晕。
- 改进 iPhone 顶部标题栏和底部导航栏的安全区处理，兼容竖屏与横屏。
- 新增“减少动态效果”“降低透明度”和“提高对比度”等系统辅助功能偏好的回退样式。
- 新增登录后的额外加密密码提示框：启用“消息隐私”但尚未解锁时可直接输入密码；密码错误会显示本地化提示，也可取消并继续查看文本外观密文。
- 手动锁定或离开前台触发自动锁定后会再次显示解锁提示，且已同步全部 8 种界面语言。
- 应用及原生目标统一更新为 `2.4.9`（iOS build `46`），包括个人信息页底部显示的版本号。

---

## 2.4.7

- Fixed E2EE safety-number mismatches by deriving both views from the same pair of published identity keys; text appearance and its extra password remain independent of the E2EE safety number.
- Fixed one-to-one video calls that could play audio while leaving the remote video black; remote LiveKit tracks now use native track attachment and explicit mobile playback.
- Fixed the call-duration race that could leave an established call at `00:00`.
- Added ordered multi-image sending with a maximum of 20 images per selection and per-image upload progress.
- Added per-account, per-conversation scroll-position memory and a one-tap button to jump to the latest message.
- Updated the application and native platform versions to `2.4.7`.

- 修复 E2EE 安全号码不一致：双方现在基于服务器发布的同一对身份公钥计算；文本外观及其额外密码仍与 E2EE 安全号码相互独立。
- 修复私聊视频通话只有声音、远端画面黑屏的问题；远端 LiveKit 媒体改用原生轨道绑定，并显式兼容移动端播放。
- 修复通话已经接通但计时器停留在 `00:00` 的事件竞态。
- 新增多图片发送：一次最多选择 20 张，保持选择顺序并显示逐张上传进度。
- 新增按账号、按会话保存屏幕滚动位置，以及一键跳到最新消息按钮。
- 应用及原生平台版本统一更新为 `2.4.7`。

---

# Historical entries from README.md

## 2.4.6 更新说明

- 文本外观现已明确定位为原有端对端加密之上的额外保险：消息正文先由共享额外密码加密并转换为所选外观，再进入私聊 E2EE（X25519 / ML-KEM-768）或群聊 Sender Key 加密链路。
- 私聊双方或群内所有成员需要自行约定并设置相同的额外密码；密码不会上传服务器或自动同步。
- 密码不一致时，原有 E2EE 和消息送达仍正常，但接收方只能看到文本外观密文，无法查看原文。
- 该功能不会替代、绕过或降级原有 E2EE；个人信息 > 消息隐私页面的 8 种语言说明已同步更新。

## 2.4.4 更新说明

- 修复额外加密锁定状态下错误显示“设置密码”的问题；现在显示“输入解锁密码”，并同步全部 8 种语言。

- 修复关闭额外文本外观加密时未验证密码的安全问题；现在即使已解锁，也必须重新输入正确的额外密码才能关闭。
- 文本外观现已隐藏协议元数据，发送中的本地缓存不再保留消息原文。
- 额外聊天记录加密已移至个人信息 > 消息隐私，并全局应用于所有聊天。

- 加密发送改为失败即停止，不再因加密或密钥分发错误回退为明文；消息会显示实际采用的 `PQ v2`、`X25519 ↓` 或 `SK vN`。
- 新增可选聊天记录额外密码、8 种文本外观编码，以及应用离开前台 5/15/30/60 分钟后的自动锁定。
- 未解锁或密码错误时仅显示文本外观密文；身份私钥与 Sender Key 继续由 iOS Keychain 保护，并补齐 8 种语言界面。

## 2.4.0 更新说明

- 新增 iOS 系统分享扩展，可从“文件”、照片及其他应用将文件发送给 PaperPhonePlus 联系人。

## 2.3.9 更新说明

- 修复历史单向好友记录导致“已是好友”但联系人列表不可见、无法聊天的问题；再次添加时会自动补齐双向关系并立即刷新好友列表。

## 2.3.8 更新说明

- 修复在相机权限弹窗期间关闭扫码器后，摄像头仍可能保持运行的问题。
- 修复扫码页返回按钮的触控层级，确保 iOS 上可以可靠关闭扫码器。
- 好友搜索结果会标记并禁用已经是好友的用户，避免重复发送好友申请。

## 2.3.7 更新说明

- 修复新安装或保留登录态升级后，本机缺少身份私钥时应用无法启动的问题。
- 启动时会安全恢复或初始化身份密钥，并清理迁移过程中遗留的无效 Keychain 数据。
- 服务端暂时不可用时不再阻塞本地安全状态初始化，恢复联网后可继续完成密钥同步。

---

---

# Historical entries from README_EN.md

## What's New in 2.4.6

- Text appearance is now clearly documented as extra insurance above the existing end-to-end encryption: the shared extra password encrypts and renders the body first, followed by private-chat E2EE (X25519 / ML-KEM-768) or group Sender Key encryption.
- Both private-chat participants, or every group member, must agree on and configure the same extra password; it is never uploaded or synchronized.
- If passwords differ, E2EE and delivery still work, but recipients see only styled ciphertext and cannot read the original body.
- This feature never replaces, bypasses, or downgrades the original E2EE; the Profile > Message privacy explanation is updated in all eight UI languages.

## What's New in 2.4.4

- Fixed the locked extra-encryption dialog so it requests the unlock password instead of asking users to set one, across all eight languages.

- Fixed a security issue that allowed extra text-appearance encryption to be disabled without password verification; the correct extra password must now be re-entered even while unlocked.
- Text appearance now hides protocol metadata and optimistic caches no longer retain original message bodies.
- Extra message-history encryption moved to Profile > Message privacy and applies globally to all chats.

- Encrypted sends now fail closed instead of falling back to plaintext, and each message reports its actual `PQ v2`, `X25519 ↓`, or `SK vN` protocol.
- Added an optional chat-history password, eight presentation codecs, and automatic locking 5/15/30/60 minutes after leaving the foreground.
- Locked or incorrectly unlocked histories show presentation ciphertext only; identity private keys and Sender Keys remain protected by iOS Keychain, with complete UI copy in all eight languages.

## What's New in 2.4.0

- Added an iOS Share Extension for sending files from Files, Photos, and other apps to PaperPhonePlus contacts.

## What's New in 2.3.9

- Fixed legacy one-way friendship records causing an “Already friends” message while the contact remained invisible and unavailable for chat; adding the user again now repairs both directions and refreshes the contact list immediately.

## What's New in 2.3.8

- Fixed the camera potentially remaining active when the scanner is closed during the permission prompt.
- Fixed the scanner back button's touch layering for reliable closing on iOS.
- Existing friends are now identified and disabled in user search results to prevent duplicate requests.

## What's New in 2.3.7

- Fixed an app startup failure on fresh installs or upgrades that retained a session without a local identity key.
- Identity keys are now securely restored or initialized during startup, and invalid Keychain data left by interrupted migrations is removed.
- Temporary server unavailability no longer blocks local secure-state initialization; key synchronization can continue after connectivity is restored.

---

2026-11-20：已安装并启动 iPhone 18 Pro Max / iOS 27.0，已目视确认登录页和“忘记密码？”入口正常显示，用户确认功能手工测试通过。
