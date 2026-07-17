# IELTS 雅思备考

## 基本信息
- 目标：雅思备考词汇冲刺
- 方案：冲刺版（基础80词 + 听力50词 + 口语12短语/天）
- 开始日期：待定
- 预计完成：35天（约5周）

## 词汇资料
| 资料 | 总词量 | 每日量 | 预计天数 | 状态 |
|---|---|---|---|---|
| 基础词汇 V1 | 2,715词 | 80词 | 34天 | 未开始 |
| 听力词汇 V2 | 1,704词 | 50词 | 35天 | 未开始 |
| 口语必用词汇 V2 | 272短语 | 12短语 | 23天 | 未开始 |

> 数据文件：`basic_vocabulary.json` / `listening_vocabulary.json` / `speaking_vocabulary.json`
> 每日计划：`daily_plan.json`（35天，每天三本各取对应量，已打散混排）

## 每日训练流程（90分钟）

### 1. 复习旧词（15分钟）
- 前一天的词汇英→中 + 中→英抽查
- 出错≥2次的词记入「易错词库」

### 2. 新课学习（30分钟）
- 基础词汇80词 + 听力词汇40词
- 看形识意，注意一词多义

### 3. 自测（25分钟）
- 英→中：遮中文，看英文秒反应（10分钟）
- 中→英：遮英文，看中文拼写（15分钟）

### 4. 听力测试（15分钟）
- 使用 macOS `say` 命令报英文，听音辨中文
- 命令格式：`say -v Samantha "word"`

### 5. 口语短语（碎片时间）
- 每学一个短语造一个句子

## 学习规则

### 词汇已打散重排
- 基础词汇按**场景话题**分类后随机打散，每天混搭多个话题，避免字母顺序疲劳
- 话题包括：教育、环境与自然、科技与创新、健康与医疗、社会与文化、经济与商业、政府与法律、交通与旅行、艺术与娱乐、科学与研究、工作与职业、食品与农业、通用

### 抽查标准
- 英→中：2秒内反应，正确率≥95%
- 中→英：3秒内反应，允许拼写错误≤10%
- 听力辨音：听一遍，2秒内反应中文

### 每周日：复习+做真题

---

## 进度追踪

### 基础词汇进度
- 当前天数：0 / 34
- 已完成：0 / 2,715词
- 易错词数：0

### 听力词汇进度
- 当前天数：0 / 35
- 已完成：0 / 1,704词

### 口语词汇进度
- 当前天数：0 / 23
- 已完成：0 / 272短语

---

## 每日学习记录

> 每次学习后更新此表

| 日期 | 基础词汇(天) | 听力词汇(天) | 口语词汇(天) | 用时 | 正确率 | 备注 |
|---|---|---|---|---|---|---|
| - | - | - | - | - | - | - |

---

## 易错词库

> 出错≥2次的词记入此处，定期复习

| 单词 | 中文 | 错误次数 | 最近出错日期 |
|---|---|---|---|
| - | - | - | - |

---

## 错题本（刷题记录）

> 做真题/模拟题时遇到的错题统一记录在此，按科目分类

### 听力错题

| 序号 | 日期 | 题目来源 | 错误类型 | 原题/关键信息 | 正确答案 | 我的答案 | 原因分析 |
|---|---|---|---|---|---|---|---|
| - | - | - | - | - | - | - | - |

### 阅读错题

| 序号 | 日期 | 题目来源 | 题型 | 错题描述 | 正确答案 | 我的答案 | 原因分析 |
|---|---|---|---|---|---|---|---|
| - | - | - | - | - | - | - | - |

### 写作问题

| 序号 | 日期 | 题目 | 问题类型 | 原文摘录 | 修改建议 |
|---|---|---|---|---|---|
| - | - | - | - | - | - |

### 口语问题

| 序号 | 日期 | 话题 | 问题描述 | 改进方向 |
|---|---|---|---|---|
| - | - | - | - | - |

---

## 口语题库

> 待用户提供后更新，按 Part 1/2/3 分类

### Part 1（日常话题）
*待更新*

### Part 2（话题卡）
*待更新*

### Part 3（深度讨论）
*待更新*

---

## 使用说明

每次学习时，告诉Claude：
- 「开始第N天」— 从 daily_plan.json 提取当天三本词汇，按训练流程带你过
- 「抽查第N天」— 随机抽查指定天的词汇
- 「听力测试第N天」— 用say命令报词做听力练习
- 「复习易错词」— 重点复习错词库
- 「更新进度」— 记录今日学习成果
- 「记录错题」— 将刷题中的错题按科目录入错题本
- 「查看错题」— 回顾错题本中的错题

词汇数据存储在 `ielts_vocabulary_plan.json` 中，CLAUDE.md 仅记录计划和进度。

---

## macOS 桌面 App / iPad App

项目路径：`../ielts-app/`（即 `~/Desktop/ielts-app/`）

### 启动 Mac 版（二选一）

```bash
# 方式1：双击桌面图标
open ~/Desktop/IELTS\ 词汇.app

# 方式2：命令行开发模式
cd ~/Desktop/ielts-app && swift run
```

### 部署到 iPad

**前提：** Mac 上需安装 Xcode（App Store 免费下载），有 Apple ID（免费，无需付费开发者账号）

```bash
# 1. 用 Xcode 打开项目
open ~/Desktop/ielts-app/IELTS.xcodeproj

# 2. 在 Xcode 顶部选择目标设备：点击 "IELTS" scheme → 选择你的 iPad
# 3. 首次需用 USB 线连接 iPad，之后同 WiFi 下可无线部署
# 4. 按 ⌘R 编译并安装到 iPad
# 5. iPad 上首次打开时：设置 → 通用 → VPN与设备管理 → 信任开发者
```

> **每次改代码后都需要重新 ⌘R 部署**，不是自动更新的。

### 首次 iPad 部署成功（2026-07-13）

**环境状态：**
- Mac：MacBook Air M1，**macOS 26.6**
- Xcode：**Xcode 27 Beta 3**（`/Applications/Xcode-beta.app`），Build 27A5218g
- iPad：iPad Air 11-inch (M4)，iPadOS 26.5.2 Beta

**部署流程：**
1. 升级 macOS 14 → 26.6
2. 解压 Xcode 27 Beta：`xip --expand ~/Downloads/Xcode_27_beta_3.xip`
3. 移到 /Applications：`sudo mv ~/Downloads/Xcode-beta.app /Applications/`
4. 首次启动前需清理旧 Xcode 框架（否则崩溃）：`sudo rm -rf /Library/Developer/PrivateFrameworks/`
5. 首次启动 Xcode Beta 会自动安装 SDK 和组件
6. USB 连接 iPad → iPad 上点「信任此电脑」
7. Xcode Settings → Accounts → 登录 Apple ID（免费账号即可）
8. 打开项目 → 顶部选 iPad 设备 → ⌘R 编译部署
9. iPad 上：设置 → 通用 → VPN与设备管理 → 信任开发者

**Xcode 27 Beta 启动崩溃修复：**
- 症状：Xcode Beta 启动后意外退出
- 错误：`_XPCTypeBool` symbol not found in Mercury.framework
- 根因：旧 Xcode 16.2 在 `/Library/Developer/PrivateFrameworks/` 安装了 CoreDevice.framework，引用旧版 Mercury.framework 符号，与 macOS 26 不兼容
- 修复：`sudo rm -rf /Library/Developer/PrivateFrameworks/`，让 Xcode 27 Beta 重新安装匹配版本

**Xcode 项目修复（xcodebuild iOS 编译通过）：**
1. `Info.plist` 重复冲突 — pbxproj 中同时有 GENERATE_INFOPLIST_FILE=YES 和手动 Copy Bundle Resources，删除了 Copy Resources 引用
2. 文件路径双写 — pbxproj 中各子目录（Views/Managers/Models/Resources）的 `path` 属性与 FileReference 中 `path` 前缀重复，修正了所有 FileReference 的 path
3. `Bundle.module` → 条件编译 `#if SWIFT_PACKAGE`，Xcode 中 fallback 到 `Bundle.main`
4. `List(selection:content:)` 在 iOS 不可用 → 改为 Button + 手动选中高亮
5. **iOS 图标缺失** — 项目仅有 macOS icns 图标，需创建 `iOS/Assets.xcassets/AppIcon.appiconset/` 并生成 13 张 iOS 尺寸 PNG（20~1024px），在 pbxproj 中添加 ASSETCATALOG_COMPILER_APPICON_NAME = AppIcon

### 功能

| 标签页 | 功能 |
|--------|------|
| 今日学习 | 按 daily_plan.json 加载当天词汇，翻卡看释义，标记认识/模糊/不认识（快捷键 ← ↓ →），**切 tab 不丢进度** |
| **阅读训练** | RSS 英文新闻（SCMP/BBC/The Guardian/Sixth Tone/ECNS），点词查释义，生词本，**AI 出雅思阅读题**（需 DeepSeek API Key） |
| 自测 | 英→中选择题 / 中→英拼写，自动计分，错词自动收录，**模式选择持久化** |
| 听力训练 | 调用 macOS `AVSpeechSynthesizer` 朗读单词，听音后输入释义或拼写，**模式选择持久化** |
| 进度追踪 | 完成天数/正确率/易错词数总览，日历热力图，每日记录，易错词复习 |

### 技术栈

- SwiftUI (macOS 13+ / iOS 16+) — **跨平台，Mac + iPad 共用同一套代码**
- AVFoundation（语音合成）
- 进度数据持久化到 `~/Documents/ielts_progress.json`
- **阅读训练**：RSS XMLParser + Free Dictionary API + DeepSeek API（出题）
- **全状态持久化**：文章缓存、已读标记、来源筛选、生词本、API 配置、学习进度 session
- 平台差异仅通过 `#if os(iOS)` / `#if os(macOS)` 条件编译处理颜色和窗口修饰符
- **重要**：macOS SwiftUI 的 `.sheet` / `.toolbar` 关闭按钮在 macOS 上不可见，必须在内容区画 ✕ 按钮 [[sheets-always-need-close-button]]

### 分发

给其他人使用 macOS App（未签名）：
1. 将 `IELTS 词汇.app` 压缩为 zip 发给对方
2. 对方解压后，**右键点击 → 打开**（不要直接双击）
3. 在弹出的对话框中点击「打开」即可绕过 Gatekeeper

若需正式分发（无警告），需要 Apple Developer 账号（$99/年）进行代码签名和公证。

### 备份

代码和词汇数据独立存放，互不依赖：

| 内容 | 路径 | 说明 |
|------|------|------|
| App 源码 | `~/Desktop/ielts-app/` | Swift 工程（跨平台）+ Xcode 项目 + 图标脚本 |
| 词汇数据 | `~/Desktop/雅思/` | JSON 词汇库 + CLAUDE.md |
| Xcode 项目 | `~/Desktop/ielts-app/IELTS.xcodeproj/` | iOS/iPad 部署用，引用同套 Swift 源码 |
| iOS 配置 | `~/Desktop/ielts-app/iOS/` | iOS Info.plist |

建议用 git 管理源码：
```bash
cd ~/Desktop/ielts-app
git init && git add -A && git commit -m "IELTS 词汇 App v1.0"
```

### 数据流

- `Resources/` 下 4 个 JSON 文件打包进 app bundle
- `DataManager` 加载词汇，`ProgressManager` 管理进度和错词
- `SpeechManager` 封装 `AVSpeechSynthesizer` 发音

### 重新编译 & 打包 .app

```bash
cd ~/Desktop/ielts-app

# 仅编译
swift build

# 编译 + 打包为 .app（带图标）
./build_app.sh
```

### App 图标

- macOS：`AppIcon.iconset/`（10 张 PNG）→ `iconutil -c icns` → `AppIcon.icns`
- iOS：`iOS/Assets.xcassets/AppIcon.appiconset/`（13 张 PNG，20~1024px）
- 源图：`icon_512x512@2x.png`（1024x1024）统一缩放生成各尺寸
- 生成脚本：`generate_icon.py`（macOS 用 PIL 渲染图标 + IELTS 文字叠加）
