# sk-mobile-ui-ue-spec

<p align="center">
  <strong>简体中文</strong> · <a href="README.en.md">English</a>
</p>

![sk-mobile-ui-ue-spec hero showcase](assets/hero-banner.png)

<p align="center">
  <img src="https://img.shields.io/badge/Agent%20Skill-Open%20Spec-1677FF?style=flat-square" alt="Agent Skill" />
  <img src="https://img.shields.io/badge/Platforms-iOS%20%7C%20Android%20%7C%20%E5%B0%8F%E7%A8%8B%E5%BA%8F%20%7C%20H5-00B578?style=flat-square" alt="Platforms" />
  <img src="https://img.shields.io/badge/Theme-Adaptive%20Color%20%26%20Style-FF8F1F?style=flat-square" alt="Adaptive Theme & Style" />
  <img src="https://img.shields.io/badge/Docs-%E4%B8%AD%E6%96%87%20%7C%20English-7C3AED?style=flat-square" alt="Bilingual Docs" />
  <img src="https://img.shields.io/badge/License-MIT-64748B?style=flat-square" alt="MIT License" />
</p>

> Portable, brand-agnostic cross-platform mobile UI/UE design system Agent Skill (iOS · Android · Mini Programs · Mobile H5) with adaptive theme colors, 5 visual style profiles, and an optional lightweight App Store / Brand Promo mode. Read in [English](README.en.md).

一套**通用、可移植、无品牌绑定**的移动端跨端 UI/UE 设计与开发规范 Agent Skill，覆盖 **iOS · Android · 微信小程序 · Mobile HTML5（H5）**。

它不是死板的固定品牌模板，而是采用**「可插拔主体色 + 5 维可调主体风格 + 跨风格不变的交互与无障碍红线」**架构——接入任何 AI 编程助手（Antigravity、Claude Code、Codex、Cursor、T3 Code 等）后，Agent 会自动按当前项目主体适配视觉气质，同时严格守住安全区、44pt 热区、小程序 94pt 胶囊避让、1px 细线、深浅色对比度与 6 大页面状态底线。

---

## 核心特性

* **🎨 主体色可插拔（Brand-Agnostic Color Slot）**
  * 不绑定任何固定品牌色，仅覆写 `--theme-brand` 即可自动派生按压态、浅色底、深色模式提亮色，以及基于感知亮度的 WCAG 反色文字（如亮黄主色自动切换深色文字 `#1A1D24`）。
* **🧩 主体风格 5 维可调（Adaptive Style Profiles）**
  * 按项目主体自由组合 **圆角气质 / 表面材质 / 信息密度 / 排版气质 / 动效性格**，内置 5 套起点预设（`minimal` 现代极简、`glass` 原生清透、`pro` 专业稳重、`soft` 柔和亲和、`editorial` 极客锐利）；已有项目优先继承仓库既有视觉基因。
* **📱 四端原生级适配（iOS / Android / 小程序 / H5）**
  * 统一 `375×812pt (1x)` 基准画布与四端单位换算（`pt / dp / rpx / vw`），内置灵动岛/Home Indicator、Android 手势条、**微信小程序右上角 94pt（188rpx）胶囊避让区** 与 `env(safe-area-inset-*)` 规范。
* **🛡️ 跨风格不变的 UE / 验收硬红线**
  * 视觉高度与 `≥44×44pt`（Android `48dp`）热区分离防肥药丸、同心圆角、1px 物理细线、等宽数字 `tabular-nums`、软键盘 300–350pt 空间预算、防连点锁、6 大页面状态（正常/骨架屏/空态/断网重试/无权限/极限溢出）与 10 项上线走查门禁。
* **🖼️ 可选轻量模式：品牌宣传图 / App Store 商店图 / 产品落地页**
  * 按需加载 [`references/promo-appstore.md`](references/promo-appstore.md)，复用项目同源主体色与风格，内置 App Store (`1320×2868`) / Google Play / 品牌海报规格、4–6 屏轻量分镜、防 AI 模板装饰与真实内容红线——**零脚本、零重流程，日常 App UI 零负担**。
* **📦 附带离线交互式规范手册与多端 Design Tokens**
  * 开箱即用的 W3C JSON Tokens、CSS 变量文件，以及单文件零依赖交互式 HTML 手册（支持实时取色、切换风格与四端真机模拟，一键导出 `CSS / JSON / WXSS / SwiftUI / Android XML`）。

---

## 交互式规范手册预览

打开 [`resources/mobile-design-system.html`](resources/mobile-design-system.html) 即可直接在浏览器离线运行（支持实时取色、切换 5 套主体风格、四端容器切换、44pt 热区透视与多端 Token 导出）：

#### 浅色模式 · iOS 灵动岛 · 现代极简（`minimal`）
![Light Mode Handbook](assets/handbook-light.png)

#### 深色模式 · 微信小程序胶囊 · 柔和亲和（`soft`）
![Dark Mode Handbook](assets/handbook-dark.png)

### 品牌宣传图 / App Store 商店图示例（可选轻量模式）

按 [`references/promo-appstore.md`](references/promo-appstore.md) 输出的 5 屏 App Store 6.9"（`1320×2868`）构图节奏示范——复用项目同源主题色 `#00A870`，前三张在搜索缩略图尺寸下自成闭环，依次采用「定位主视觉 → 破框弹出 → 节奏反色卡 → 去机身特写 → 纯文字品牌收尾」：

![App Store 6.9 inch Promo Showcase](assets/appstore-showcase.png)

#### 英文版跨端与 App Store 示例（English Visuals）
![English Hero Showcase](assets/hero-banner-en.png)

![App Store 6.9 inch Promo Showcase English](assets/appstore-showcase-en.png)

---

## 快速安装与移植

本仓库遵循通用 **Agent Skills** 规范，零外部依赖、无绝对路径，支持以下任意方式安装：

### 方式一：使用 Agent Skills CLI（推荐）
```bash
npx skills add shaveKevin/sk-mobile-ui-ue-spec
```

### 方式二：Git Clone 到对应工具的 Skills 目录

```bash
# 通用标准 / Codex / T3 Code（全局生效）
git clone https://github.com/shaveKevin/sk-mobile-ui-ue-spec.git ~/.agents/skills/sk-mobile-ui-ue-spec

# Antigravity (AGY)（全局生效）
git clone https://github.com/shaveKevin/sk-mobile-ui-ue-spec.git ~/.gemini/config/skills/sk-mobile-ui-ue-spec

# Claude Code（全局生效）
git clone https://github.com/shaveKevin/sk-mobile-ui-ue-spec.git ~/.claude/skills/sk-mobile-ui-ue-spec

# Cursor（全局生效）
git clone https://github.com/shaveKevin/sk-mobile-ui-ue-spec.git ~/.cursor/skills/sk-mobile-ui-ue-spec

# WorkBuddy（全局生效）
git clone https://github.com/shaveKevin/sk-mobile-ui-ue-spec.git ~/.workbuddy/skills/sk-mobile-ui-ue-spec
```

### 方式三：随项目仓库团队共享
```bash
git clone https://github.com/shaveKevin/sk-mobile-ui-ue-spec.git .agents/skills/sk-mobile-ui-ue-spec
```

---

## 使用方法

安装后，当你在对话中涉及移动端页面设计、组件开发、样式重构或 UI/UE 走查时，Agent 会自动按需加载 `sk-mobile-ui-ue-spec`。你也可以直接用自然语言指定项目主体色与风格：

### 示例 1：设计并实现新页面（指定主题色与风格）
> 按 `sk-mobile-ui-ue-spec` 规范，为我们的微信小程序设计并实现「订单确认页」：主体色 `#FFCC00`，主体风格用 `soft`（柔和亲和），需要兼容顶部胶囊避让、底部安全区和深色模式，并补齐骨架屏、空态和提交防连点。

### 示例 2：在现有项目中保持风格统一
> 参考 `sk-mobile-ui-ue-spec` 新增一个「资产明细页」（iOS / Android），自动沿用当前仓库已有的主题色与 `pro` 紧凑金融风格，数字使用等宽字体，确保 44pt/48dp 最小热区。

### 示例 3：发版前 UI/UE 视觉与交互走查
> 请对照 `sk-mobile-ui-ue-spec` 的 10 项上线前验收清单，走查当前 H5 个人中心页在 375px 屏宽、深色模式及软键盘弹起态下的布局与交互问题。

### 示例 4：轻量产出 App Store 宣传图 / 品牌海报
> 使用 `sk-mobile-ui-ue-spec` 的品牌宣传图模式，为这款 App 设计 5 张 App Store 6.9" 宣传图（`1320×2868`）：延续当前 `#1677FF` 主题色与 `minimal` 风格，先给 5 屏分镜文案，再输出单文件 HTML 稿（前三张保证搜索缩略图一眼可读，不编造假评分/奖项）。

### 示例 5：工程代码直接复用 Design Tokens
```css
/* 引入 resources/design-tokens.css 后，只需覆写主题色与 data-style 即可换肤 */
:root {
  --theme-brand: #00A870;    /* 替换为你的应用主体色 */
  --theme-on-brand: #FFFFFF; /* 亮色主色（L > 0.36）切换为 #1A1D24 */
}
```
```html
<html data-theme="light" data-style="soft">
```

---

## 内置主体风格预设速查

| 风格预设 (`data-style`) | 适用项目主体 | 圆角（按钮 / 卡片） | 表面材质 | 密度 | 动效 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`minimal`** 现代极简 | 效率工具、SaaS、通用业务 | `8pt / 12pt` | 灰底白卡 + 0.5pt 细线 | 标准 (`16pt`) | 顺滑 `260ms` |
| **`glass`** 原生清透 | iOS 原生感、影音、系统工具 | `10pt / 14pt` | 顶/底栏毛玻璃 + 轻描边 | 标准 (`16pt`) | 顺滑 `280ms` |
| **`pro`** 专业稳重 | 金融、交易、数据看板、B端 | `6pt / 8pt` | 清晰 1px 描边、无重阴影 | 紧凑 (`12pt`) | 利落 `180ms` |
| **`soft`** 柔和亲和 | 消费电商、生活服务、社交、健康 | `Full 胶囊 / 16pt` | 柔影留白分层 | 舒展 (`18pt`) | 灵动 `300ms` |
| **`editorial`** 极客锐利 | 内容阅读、设计创意、极客工具 | `4pt / 6pt` | 高对比边框 + 强字阶 | 标准 (`16pt`) | 干脆 `200ms` |

---

## 目录结构

```text
sk-mobile-ui-ue-spec/
├── SKILL.md                           # Agent Skill 主入口（渐进式加载指令 + 10 项门禁清单）
├── README.md                          # 中文项目文档与安装指南
├── README.en.md                       # English documentation
├── LICENSE.md                            # MIT 开源协议
├── assets/                            # 中英文示例预览图
│   ├── hero-banner.png
│   ├── hero-banner-en.png
│   ├── handbook-light.png
│   ├── handbook-dark.png
│   ├── appstore-showcase.png
│   └── appstore-showcase-en.png
├── references/
│   ├── spec-full.md                   # 完整跨端 UI/UE 设计与交互规范手册
│   └── promo-appstore.md              # 可选轻量指南：品牌宣传图 / App Store 商店图 / 产品落地页
└── resources/
    ├── design-tokens.json             # W3C 标准 Design Tokens（含主题插槽与 5 套风格）
    ├── design-tokens.css              # CSS 变量 + 风格切换 + 1px 细线 + 安全区工具类
    └── mobile-design-system.html      # 零依赖离线交互式规范手册与多端 Token 导出器
```

## License

[MIT](LICENSE.md)
