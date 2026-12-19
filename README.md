# PaperPhone+ iOS 客户端

**ppp-ios** — PaperPhone+ 的 iOS 原生客户端分支，基于 Capacitor 将 React Web 应用打包为 iOS 原生 App。

[![React](https://img.shields.io/badge/React-19-blue)](#) [![TypeScript](https://img.shields.io/badge/TypeScript-5.7-blue)](#) [![Capacitor](https://img.shields.io/badge/Capacitor-8-green)](#) [![Vite](https://img.shields.io/badge/Vite-6-purple)](#) [![License: AGPL v3](https://img.shields.io/badge/License-AGPL%20v3-blue.svg)](LICENSE)

🌐 **English Version:** [README_EN.md](README_EN.md)

---

## 更新日志

完整版本更新记录已迁移至 [changelog.md](changelog.md)。

当前版本为 **2.8.5**（iOS build 64）。同步公用前端 `e77042e`。配套服务端管理员重置单个账号的身份后，客户端在下次认证登录时登记新密钥。iOS 使用 Keychain 暂存候选密钥，认证完成后启用。

### iPhone Duo 与 iPhone 17 系列适配

- 背景铺满屏幕，内容统一避开动态安全区域、摄像头、系统侧栏和键盘，避免重复预留边距形成白色空白区域。
- Duo 折叠后使用单栏；半展开、全展开时根据实际可用尺寸切换布局。宽屏登录页左右排列，登录后的会话界面参考 Mac 端采用列表与详情分栏。
- 支持 iPhone 17、17 Pro、17 Pro Max、17e 和 Air 的自适应布局、横竖屏切换；弹窗、长按菜单和视频画面随内容窗口调整。
- 已核对 Duo / iOS 27.1 三种状态的登录页截图，并在清缓存后构建的 iPhone 17 Pro Max / iOS 27.0 上确认 2.6.1 正常启动并恢复已有账号。未完成五款机型所有功能的逐机验收；iOS 27.0.1 无可下载模拟器，仍需真机确认。详见 [设备兼容性与验收记录](tests/ios-device-compatibility.md)。

---

## 项目简介

本仓库是 [PaperPhone+](https://github.com/619dev/Paperphone-plus) 的 **iOS 原生客户端**分支。PaperPhone+ 是一款仿微信 UI 的端对端加密即时通讯软件，采用无状态 ECDH + XSalsa20-Poly1305 逐消息加密，具备前向保密特性。

本项目使用 [Capacitor](https://capacitorjs.com/) 将 React + TypeScript 前端封装为 iOS 原生应用，支持 APNS 推送通知，并已上架 [App Store](https://apps.apple.com/us/app/paperphoneplus/id6769265178)。

---

## 功能特性

| 功能 | 说明 |
|------|------|
| 🔐 端对端加密 | 无状态 ECDH + XSalsa20-Poly1305，逐消息临时密钥，前向保密 |
| ✅ 身份验证与签名 | 私聊/群聊使用 Ed25519 签名；私聊使用共享文本外观密码完成双向身份验证，密钥变化撤销信任 |
| 🗝️ 安全本地密钥 | 身份私钥和群聊 Sender Keys 保存在 iOS Keychain，聊天缓存使用设备专属 AES-256-GCM 密钥加密 |
| 📹 视频/语音通话 | 基于 LiveKit SFU 的私聊与群组语音/视频通话 |
| 🧑‍🏫 会议管理 | 主持人全员静音、自由讨论/讲课模式切换、参会者列表与发言状态 |
| 🎙️ 实时变声 | 3 档可选 (0.8x / 1.0x / 1.2x)，基于 Web Audio API |
| 👥 群聊 | 最多 2000 人，新消息强制签名及 Sender Key 加密，成员变化后按 epoch 轮换密钥 |
| 💬 消息 | 文字、图片、视频、文档、语音消息、Emoji 面板、Telegram 贴纸包；可一次选择最多 20 条文件消息批量下载 |
| 🗂️ 文件存储 | 兼容服务器本地文件存储和旧 R2 地址迁移；头像、群头像、朋友圈及时间线媒体使用永久存储，聊天附件使用临时存储 |
| 🔏 消息隐私 | 可选额外密码与 8 种文本外观；在消息隐私中手动解锁 |
| 🎨 原生化界面 | 平台系统字体、内容优先的消息表面、iPhone 安全区及系统辅助功能适配 |
| 📴 离线浏览 | 缓存联系人、群组、聊天记录、朋友圈、时间线及媒体，并支持一键清理 |
| 📷 扫一扫 | 支持原生 `BarcodeDetector`，并使用 `jsQR` 兼容 iOS WKWebView |
| 🌐 朋友圈 | 发动态、点赞、评论、标签可见性控制 |
| 📰 时间线 | 小红书风格双列瀑布流，支持匿名发帖 |
| 🔔 原生通知 | 使用 Apple Push Notification Service（APNS）接收远程推送，并用本地通知展示前台消息；不集成 Web Push 或 OneSignal |
| 🔴 应用角标 | iOS 主屏角标与应用内未读消息数自动同步 |
| 🌍 多语言 | 中/英/日/韩/法/德/俄/西，8 种语言 |
| 🔑 两步验证 | TOTP (Google Authenticator 兼容) + 恢复码 |
| 📱 会话保持 | 网络中断、代理或 IP 变化时保留登录，仅在服务端明确撤销后退出 |

---

## 🔐 额外加密文本外观：工作原理与安全边界

这项功能是**建立在原有端到端加密（E2EE）之上的额外保险**，不是用文本外观代替 E2EE，也不会绕过或降低原有加密。签名私聊使用 X25519 密钥协商及 XSalsa20-Poly1305 加密，群聊使用经过身份验证的 Sender Key 协议；两者均绑定 Ed25519 消息签名。身份私钥和群聊 Sender Key 继续由 iOS Keychain 保护。

启用后，每条私聊消息按以下顺序处理：

1. 发送方先用私聊双方约定的额外密码处理消息正文。密码通过 PBKDF2-SHA-256（210,000 次迭代及随机盐）派生 AES-256-GCM 密钥；每条消息使用独立随机 IV，并通过认证标签校验完整性。
2. 额外加密后的完整数据帧（版本、盐、IV 和密文）再转换成所选的 8 种文本外观之一。这不是单纯替换字符的装饰效果，外观字符实际承载的是额外加密密文。
3. 该外观密文随后才进入项目原有加密链路：私聊使用 E2EE，群聊使用 Sender Key；服务器接收到的仍是原有 E2EE／Sender Key 密文及投递所需元数据。
4. 接收端执行相反流程：先用原有 E2EE／Sender Key 解密消息，再还原文本外观数据，并用额外密码解密出正文。

额外密码不会上传、自动同步或由服务器分发。私聊双方必须设置相同密码。文本外观不需要一致：每条消息都会携带自己的外观类型标记，接收端会自动识别并还原发送方选择的外观。例如一方发送“与佛论禅”、另一方发送“韩文”，只要额外密码相同，双方都能正常解密；每个人的外观设置只决定自己发出的密文样式。密码缺失、仍处于锁定状态或密码不一致时，消息依然能够正常发送、接收并完成原有 E2EE 解密，但应用只能显示文本外观密文，无法显示原文。

应用不会持久保存额外密码：解锁后密码只保留在当前运行内存中，本地仅保存随机盐和用于验证密码是否正确的 AES-GCM 验证数据。用户可以立即锁定，也可在应用离开前台 5、15、30 或 60 分钟后自动锁定。此额外层用于在原有 E2EE 之外增加一个独立的共享秘密；它不能替代强密码、设备锁、系统安全存储，也不能在设备已被完全控制且密码仍驻留内存时提供绝对保护。

在「个人信息 → 消息隐私」手动解锁文本外观。密码正确时恢复原文显示；锁定时仍可浏览文本外观密文。登录和自动锁定后均由用户按需解锁。

## 好友关系、群聊加密与升级

- 个人信息页底部显示 `PaperPhonePlus v2.8.5`；主应用和分享扩展均为 2.8.5（build 64）。
- 升级上游服务端至包含 `d3e95fe`、`0d65d79` 的版本，并将参与群聊的客户端一起升级。服务端 2.7.0 可在管理后台修复旧数据库中单向接受的好友关系。用户资料页可添加或双向删除好友，客户端收到 `friendship_changed` 或重连时会刷新好友列表。
- 新群消息使用 Sender Key 加密并以 Ed25519 签名。群成员公钥由服务端公布，在线消息还会校验当前成员和密钥轮次。群聊可在未完成私聊验证、额外密码锁定时收发消息；旧版加过文本外观密码的群消息仍需原密码。缺少历史 Sender Key 时等待恢复。
- 私聊双方使用同一文本外观密码完成双向身份验证。绿色私聊身份徽章反映本地信任记录；身份或签名密钥变化时需要线下确认并重新验证。
- 信任记录、身份私钥和群密钥保存在 Keychain；离线消息缓存经设备专属密钥加密，持久化完成后再推进同步游标，重启后重新验证消息签名。
- 当前注册接口的 `kem_pub` 实际承载 Ed25519 公钥，签名链路不提供 ML-KEM 后量子密钥协商。2.7.3 使用独立的附件加密流程保护新上传的群附件，旧附件继续按原格式读取。
- 验证命令与手工验收范围见 [测试说明](tests/README.md)。现有发布历史保留在 [更新日志](changelog.md)。

## 技术栈

```
前端
  React 19 + TypeScript 5.7 + Vite 6
  Zustand — 状态管理
  libsodium-wrappers-sumo — Curve25519 / XSalsa20-Poly1305 (WebAssembly)
  crystals-kyber-js — 保留的后量子库（2.6.0 签名协议不使用 ML-KEM）
  LiveKit Client 2.26.3 — 基于 SFU 的私聊与群组语音/视频通话
  Web Audio API — 实时变声
  jsQR — iOS WKWebView 二维码识别回退

原生层 (Capacitor 8)
  @capacitor/ios — iOS 原生桥接
  @capacitor/push-notifications — APNS 推送
  @capacitor/local-notifications — 本地通知
  @capacitor/splash-screen — 启动屏
  @capacitor/status-bar — 状态栏控制
  @capacitor/app — App 生命周期
  @capawesome/capacitor-badge — iOS 应用角标同步
```

---

## 项目结构

```
ppp-ios/
├── index.html                  # HTML 入口
├── capacitor.config.ts         # Capacitor 配置（appId、HTTPS scheme 等）
├── vite.config.ts              # Vite 构建配置
├── package.json                # 依赖管理
├── tsconfig.json               # TypeScript 配置
├── ios/                        # Xcode 原生工程目录
├── src/
│   ├── main.tsx                # React 入口
│   ├── App.tsx                 # 路由 + 鉴权守卫
│   ├── index.css               # 设计系统（暗色/亮色、安全区与辅助功能）
│   ├── api/                    # HTTP + WebSocket 客户端
│   ├── crypto/
│   │   ├── ratchet.ts          # ECDH + XSalsa20-Poly1305 加密
│   │   ├── keystore.ts         # 四层私钥持久化
│   │   └── groupCrypto.ts      # 群聊加密 (Sender Key)
│   ├── hooks/                  # React Hooks
│   ├── i18n/                   # 多语言 (8 种语言)
│   ├── store/                  # Zustand 状态管理
│   ├── components/             # 共享组件
│   ├── contexts/               # React Context
│   ├── utils/                  # 工具函数
│   └── pages/
│       ├── Login.tsx           # 登录/注册
│       ├── Chats.tsx           # 会话列表
│       ├── Chat.tsx            # 聊天窗口
│       ├── Contacts.tsx        # 通讯录
│       ├── Discover.tsx        # 发现页
│       ├── Profile.tsx         # 设置
│       ├── UserProfile.tsx     # 联系人资料
│       ├── GroupInfo.tsx        # 群信息
│       ├── Moments.tsx         # 朋友圈
│       └── Timeline.tsx        # 时间线
├── public/                     # 静态资源及离线媒体缓存 Service Worker（不含 Web Push）
├── assets/                     # 应用资源
├── dist/                       # 构建输出
└── build/                      # 构建产物
```

---

## 环境要求

- **Node.js** ≥ 22.22
- **npm** ≥ 9
- **Xcode** ≥ 27.1（含 iOS 27.1 SDK，用于 iPhone Duo 适配；最低部署版本仍为 iOS 16）
- **Swift Package Manager**（由 Capacitor 自动管理 iOS 原生依赖）
- macOS（iOS 开发必需）

---

## 快速开始

### 1. 克隆仓库

```bash
git clone <repo-url> && cd ppp-ios
```

### 2. 安装依赖

```bash
npm install
```

### 3. 本地界面调试

```bash
npm run dev
# 打开 http://localhost:5173
```

此命令只用于开发期界面调试；项目不再提供或部署独立 Web/PWA 客户端。

### 4. 构建并同步到 iOS

```bash
# 构建前端
npm run build

# 同步到 Capacitor iOS 项目
npx cap sync ios

# 打开 Xcode
npx cap open ios
```

### 5. 在 Xcode 中运行

1. 在 Xcode 中选择目标设备或模拟器
2. 配置签名（Signing & Capabilities）
3. 点击 Run (⌘R)

### 6. 命令行编译模拟器版本

模拟器构建必须保留 Xcode 的 `Sign to Run Locally` 本地签名，因为身份密钥和加密缓存依赖原生 Keychain。不要传入 `CODE_SIGNING_ALLOWED=NO`；该参数会生成缺少正确应用签名上下文的产物，使已有登录态在启动恢复安全密钥时显示近似白屏的错误页。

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

覆盖安装可保留模拟器中的登录状态和 Keychain；只有明确需要清除账号与本地数据时才应先卸载应用。

---

## 2.8.5

同步公用前端 `e77042e`。配套服务端管理员重置单个账号的身份后，客户端在下次认证登录时登记新密钥。iOS 使用 Keychain 暂存候选密钥，认证完成后启用。

前端干净构建、自动化回归和 `CODE_SIGNING_ALLOWED=YES` 签名编译通过。已在 iPhone 18 Pro Max 确认登录页正常显示，用户确认手测通过。

2.8.5（64）正式签名归档与 IPA 校验通过。App Store Connect 已接收并开始处理。

## 2.8.4

同步公用前端 `fae4b11`。私聊通话和群会议必须使用 LiveKit 端到端媒体加密。双方需升级到兼容服务端和客户端，设备也需支持 WebRTC 编码转换。无法建立加密时，通话会停止。

前端干净构建、回归检查和 `CODE_SIGNING_ALLOWED=YES` 签名编译通过。已在 iPhone 18 Pro Max 确认聊天列表正常显示，用户确认手测通过。

2026-12-17，2.8.4（63）正式签名归档与 IPA 校验通过。App Store Connect 已接收并开始处理。

## 2.8.3

同步公用前端 `77fe11f`。可从联系人或聊天标题打开跨服好友资料，查看在线状态和安全号码，设置本服私有备注并进行签名身份验证。双方需要兼容服务端。

前端干净构建、回归检查和 `CODE_SIGNING_ALLOWED=YES` 签名编译通过。已在 iPhone 18 Pro Max 确认聊天列表正常显示，用户确认手测通过。

2026-12-15，2.8.3（62）正式签名归档与 IPA 校验通过。App Store Connect 已接收并开始处理。

## 2.8.2

同步公用前端 `f88cb24`。跨服私聊复用普通私聊界面，支持引用、批量下载、媒体预览、变声录音、已读回执、输入提示和同步自动删除。跨服会话隐藏底栏和通话按钮。双方需升级到兼容服务端和客户端。

前端干净构建、回归检查和 `CODE_SIGNING_ALLOWED=YES` 签名编译通过。已在 iPhone 18 Pro Max 启动并确认聊天列表正常显示，功能待手测。

## 2.8.1

同步公用前端 `894b93f`。跨服私聊支持加密媒体附件及表情，跨服会话可从聊天列表打开。常规界面不再因长按误选文本，编辑区保留文本选择。跨服联调需要兼容服务端。

前端干净构建、回归检查和 `CODE_SIGNING_ALLOWED=YES` 签名编译通过。已在 iPhone 18 Pro Max 启动并确认聊天列表正常显示，功能待手测。

## 2.8.0

同步公用前端至 `2b58260`。时间线和朋友圈上传视频时会筛掉黑屏画面，找不到可用帧时继续发布并显示占位图。文本外观锁定时，个人信息页会标出「消息隐私」，可关闭提示。服务端启用跨服发布时，新建时间线贴文默认勾选跨服公开，发布前可取消。已有视频封面的批量修复由配套服务端处理。

前端干净构建、回归检查和 `CODE_SIGNING_ALLOWED=YES` 签名编译通过。已在 iPhone 18 Pro Max 启动并确认聊天列表正常显示，用户确认手测通过。

2026-12-14，2.8.0（59）正式签名归档与 IPA 校验通过。App Store Connect 已接收并开始处理。

## 2.7.7

同步公用前端 `baeb638`。时间线支持详情返回及系统返回后恢复阅读位置，列表和详情缓存五分钟并可手动刷新。列表仅读取视频封面，媒体缓存可跨重连复用，Cache Storage 不可用时回退到 IndexedDB。文本外观改在「消息隐私」手动解锁，继续支持自动锁定。

干净前端构建、Capacitor 同步、回归检查和 `CODE_SIGNING_ALLOWED=YES` 签名编译通过。已在 iPhone 18 Pro Max 启动并确认聊天列表正常显示，用户确认手测通过。

2026-12-13，2.7.7（58）正式签名归档与 IPA 校验通过。App Store Connect 已接收并开始处理。

## 2.7.6

同步公用前端 `e924d32`，将语音和视频通话使用的 LiveKit 客户端升级至 2.26.3。

干净前端构建、Capacitor 同步、回归检查及 `CODE_SIGNING_ALLOWED=YES` 签名编译通过。已安装并启动到 iPhone 18 Pro Max，用户已确认手测通过。

2026-12-12，2.7.6（57）正式签名归档与 IPA 校验通过。App Store Connect 已接收并开始处理。

## 2.7.3

同步公用前端至 `b436003`。跨服时间线自动显示后台启用的来源，支持跨服好友申请、端到端加密文字私聊及跨服群邀请和扫码入群。新发群图片、视频、语音和文件在上传前加密，单件上限 64 MiB。音视频通话仅限本服。跨服功能需要配套服务端。
干净前端构建、回归检查及签名模拟器编译通过，用户确认 iPhone 18 Pro Max 手测通过。

2026-12-09，2.7.3（56）正式签名归档与 IPA 校验通过。App Store Connect 已接收并开始处理。

## 2.7.0

同步公用前端 `d12cc71`，新增只读跨服时间线和按帖公开设置。跨服来源由配套服务端管理，发布端须启用公开分享。服务端 2.7.0 的好友关系修复由管理后台触发。

前端干净构建、Capacitor 同步和回归检查通过。使用 `CODE_SIGNING_ALLOWED=YES` 干净编译并校验签名后，已在 iPhone 18 Pro Max 模拟器确认登录页正常显示。用户已确认模拟器手测通过。

2026-12-08，2.7.0（55）正式签名归档与 IPA 校验通过。App Store Connect 已接收上传并开始处理。

## 2.6.8

同步公用前端 `9cc5486`，使用 Lucide 图标呈现双方身份验证、群消息状态、表情分类、通话变声、扫码和设置控件。保留 Emoji 输入、最近使用和贴纸。
2026-11-25：前端干净构建、Capacitor 同步、回归检查及使用 `CODE_SIGNING_ALLOWED=YES` 的干净 Debug 构建通过。签名及主应用和分享扩展版本校验通过。已在 iPhone 18 Pro Max / iOS 27.0 启动并确认聊天列表正常显示，用户确认手测通过。

2026-11-25，2.6.8（54）正式签名归档与 IPA 导出通过。App Store Connect 已接收上传并开始处理。

## 2.6.7

吸收公用前端 `43cca72`：个人信息页新增账号删除设置，可选择 3、6、12、24、36 个月未登录后自动删除账号，每次成功登录重新计时；立即删除账号需验证当前密码。登录页支持通过已启用的两步验证应用当前六位验证码重置密码，新密码为 6–128 个字符，重置后旧设备会话退出。服务端需部署支持 `/api/users/account-deletion`、`/api/users/delete`、`/api/auth/reset-password` 和 `account_deleted` 事件的对应更新。保留 iOS Keychain、原生通知、媒体缓存及自适应布局。个人信息页底部、客户端包、主应用与分享扩展统一为 2.6.7（build 53）。

2026-11-20：前端干净构建、Capacitor 同步、安全/同步、附件、媒体缓存和八语言测试通过；全新 DerivedData 的 Debug 编译使用 `CODE_SIGNING_ALLOWED=YES` 并通过。iPhone 18 Pro Max / iOS 27.0 用户确认手工测试通过。

2026-11-20，2.6.7（53）正式归档与 IPA 导出通过，已上传 App Store Connect。上传完成时 Apple 正在处理。

## 2.6.6

历史版本 2.6.6（build 52）吸收公共前端 `79746d7`：媒体持久缓存、朋友圈与时间线媒体展示、视频封面及滚动位置恢复。保留 iOS 原生能力与 Duo 布局。2026-11-19 已使用 `CODE_SIGNING_ALLOWED=YES` 完成干净 Release 归档和 IPA 导出，主应用与分享扩展均为 2.6.6（52），签名校验通过。已成功上传 App Store Connect；上传完成时等待 Apple 开始处理。正式产物位于 `release/2.6.6/`，不提交 Git。

2026-11-19：已清理旧前端产物、TypeScript 增量缓存及旧 iOS 临时构建目录，重新构建并同步 Capacitor。安全/同步、附件、八语言及媒体缓存测试通过。使用全新 DerivedData 和 `CODE_SIGNING_ALLOWED=YES` 的 Duo 签名 Debug 构建通过，主应用与分享扩展版本、深度签名校验均通过。Xcode 27.2 通过 Device Hub 显示 Duo，可使用 Closed / Partially Open / Open 控件切换截图状态；已覆盖安装并启动 Duo，目视确认全展开双栏登录页正常显示，可继续截图；用户已于 2026-11-19 确认手动测试通过。

## 2.6.5 构建与上传状态

前端生产构建、Capacitor 同步、安全与离线同步回归、附件及八语言测试均已通过。已通过带本地签名的 iOS 模拟器 Debug 构建和手动测试。2026-11-13 清理构建缓存后，以 `CODE_SIGNING_ALLOWED=YES` 完成 Release 归档和 IPA 导出，主应用及分享扩展均为 2.6.5（51）。已成功上传 App Store Connect，上传完成时 Apple 正在处理。发行产物位于 `release/2.6.5/`。历史设备验证范围见 [设备兼容性与验收记录](tests/ios-device-compatibility.md)。

## 历史：2.6.0 构建与上传状态

2026-10-17 已完成清缓存后的前端构建、安全/同步/多语言/附件回归测试及带签名的模拟器构建，手工测试通过。正式 Release 归档及 IPA 已生成，2.6.0（49）已成功上传 App Store Connect；上传完成时 Apple 正在处理，后续 TestFlight 可用性及 App Store 审核状态以控制台为准。

构建缓存可清理 `dist/`、`node_modules/.vite/`、`build/`、`ios/App/build/`、`tsconfig.tsbuildinfo` 及本次使用的 DerivedData 目录。不要清除模拟器数据或 Keychain 来代替清理编译缓存。

正式产物存放于 `release/2.6.0/`，包括 `PaperPhonePlus-2.6.0.xcarchive`、`PaperPhonePlus-2.6.0.ipa` 和导出/上传配置；这些本地产物不提交到 Git。正式打包使用 Release、`generic/platform=iOS` 和 `CODE_SIGNING_ALLOWED=YES`；先导出并核对主应用及分享扩展版本，再使用上传配置提交至 App Store Connect。签名证书、描述文件及 Apple 账号授权需在本机配置。

---

## APNS 推送配置

本项目仅使用 APNS (Apple Push Notification Service) 进行远程推送，并使用 Capacitor Local Notifications 展示应用内收到的消息。Web Push 与 OneSignal 已从前端入口、设置页面、Service Worker 和静态资源中移除。

### 前提条件

1. 有效的 Apple Developer 账号
2. 在 Apple Developer Portal 创建 APNS Key (.p8 文件)
3. 在 Xcode 中启用 Push Notifications capability

### 后端配置

在后端 `server/.env` 中配置：

```env
APNS_TEAM_ID=你的Team_ID
APNS_KEY_ID=你的Key_ID
APNS_PRIVATE_KEY="-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----"
APNS_BUNDLE_ID=com.fm619tech.paperphoneplus
APNS_SANDBOX=false    # TestFlight 用 true，App Store 用 false
```

或使用官方推送中继（无需 Apple 凭据）：

```env
APNS_RELAY_URL=https://619.chat
APNS_RELAY_KEY=EzmpqftbsENaRUO6BTABxLV96q7RuEDyokXJr1DWdDjL54cLg7yXVUQqydCQvxrX
```

应用收到推送、接收新消息或将会话标记为已读时，会重新计算未读消息总数并同步 iOS 主屏角标。

---

## 群会议说明

群语音和群视频会议使用 LiveKit SFU，每台设备只需维持一条上行连接，更适合多人会议。会议令牌和人数上限由后端的 `/api/calls/meeting-token` 接口返回，因此部署时需要同时配置后端的 LiveKit 服务。

- 发起人自动成为主持人，可执行全员静音。
- 自由讨论模式允许参会者自行开麦；切换到讲课模式后，非主持人会被静音且不能自行解除。
- 客户端启用了 adaptive stream 和 dynacast，以减少多人视频会议中的带宽消耗。

---

## 登录会话行为

普通网络中断、WebSocket 重连、代理切换、IP 变化或单次 HTTP 401 不会立即清除本地登录状态。客户端仅在收到服务端明确的会话撤销、强制退出、账号停用或删除信号后退出登录。

---

## 上游项目

本项目是 [619dev/PaperPhonePlus](https://github.com/619dev/Paperphone-plus) 的 iOS 客户端分支。上游项目包含完整的后端（Rust/Axum）和前端源码。

本仓库仅维护 iOS 客户端，不包含后端部署模板。部署配套服务端时，请使用上游当前文档：
- 🐳 [服务端部署与迁移说明](https://github.com/619dev/Paperphone-plus/blob/main/DEPLOY_CN.md)（Docker Compose 等方式）
- 📡 [LiveKit 群会议及通话部署](https://github.com/619dev/Paperphone-plus/blob/main/MEETING_DEPLOYMENT.md)
- 🔔 原生推送通知（iOS APNS / Android FCM 与 ntfy）

---

## 许可证

本项目基于 [GNU Affero General Public License v3.0 (AGPL-3.0)](LICENSE) 开源，与上游项目 [619dev/PaperPhonePlus](https://github.com/619dev/Paperphone-plus) 保持一致。

简而言之：
- ✅ 个人和企业均可自由部署和使用
- ✅ 允许修改代码
- ⚠️ 修改后通过网络提供服务时，**必须公开修改后的源代码**
- ⚠️ 衍生作品**必须使用相同协议**（AGPL-3.0）

完整协议文本请参阅 [LICENSE](LICENSE) 文件。

---

## 致谢

- [PaperPhone+](https://github.com/619dev/Paperphone-plus) — 上游项目
- [Capacitor](https://capacitorjs.com/) — 跨平台原生运行时
- [libsodium](https://doc.libsodium.org/) — 加密库
- [CRYSTALS-Kyber](https://pq-crystals.org/kyber/) — 后量子密码学

2026-11-20：已安装并启动 iPhone 18 Pro Max / iOS 27.0，已目视确认登录页和“忘记密码？”入口正常显示，用户确认功能手工测试通过。
