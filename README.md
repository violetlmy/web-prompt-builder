# VibUI · Web Prompt Builder, Cursor Design Rules & Agent Skill

**Live Demo:** **[https://violetlmy.github.io/web-prompt-builder/](https://violetlmy.github.io/web-prompt-builder/)** · **[中文说明](#中文说明)**

A zero-dependency, offline-ready **AI Website Prompt Builder**, **Cursor Design Rules (`.cursorrules` + `.mdc`)**, and **Agent Skill (`SKILL.md`)** crafted for **Cursor, v0, Lovable, Bolt.new, and Claude**. Turn a product idea into a sharp, art-directed UI brief that skips generic AI markup.

---

## What Is Included

| Feature / Artifact | Details | Works With |
| :--- | :--- | :--- |
| **Live Web Prompt Builder** (`index.html`) | 10 high-demand templates (Full Pages, Sections, Visuals), 4 visual presets, custom accent hex, EN / 中文 toggle, instant copy & `.cursorrules` export | Browser (GitHub Pages or offline local file) |
| **5 AI Builder Modes** | Dynamically adapts prompt architecture (`globals.css` token law & file scope for Cursor; single-pass art direction & anti-slop guardrails for v0 / Lovable / Bolt.new; self-contained artifact rules for Claude) | Cursor, v0, Lovable, Bolt.new, Claude |
| **Cursor Design Rules** | Ready-to-drop [`.cursorrules`](.cursorrules) and [`.cursor/rules/vibui-design-system.mdc`](.cursor/rules/vibui-design-system.mdc) enforcing token law, typography scale/tracking, asymmetric layout, anti-slop rules, and 360px/a11y QA | Cursor IDE |
| **Standard Agent Skill** | Portable [`skills/vibui-web-design/SKILL.md`](skills/vibui-web-design/SKILL.md) with structured art direction, presets, and pre-ship QA checklist | Claude Code, Cursor, Agent Skills hosts |
| **Zero Dependency & Offline** | Pure HTML/CSS/JS—no build step, no API key, no telemetry; all inputs stay on your device | Any modern browser |

### 10 Built-In Templates

- **Full Pages**: SaaS Landing Page · AI Tool Launch Page · Interactive Analytics Dashboard · Developer / Designer Portfolio · Waitlist / Coming Soon Page
- **Sections**: Editorial Hero Section · Bento Feature Grid · Tiered Pricing Table (monthly/annual toggle + semantic comparison matrix)
- **Visuals**: Animated Mesh / Ambient Background (CSS/Canvas, no video file) · Liquid Glass Hero Card

### 4 Visual Style Presets

- **Linear Dark Minimal** (`#0A0A0C` canvas, crisp 1px hairlines, emerald accent)
- **Editorial Warm Light** (`#FAF8F5` paper canvas, ink-black typography, deep teal accent)
- **Technical Mono Dark** (`#090B0E` console slate, tabular figures, cyan accent)
- **Ambient Glass** (`#0B0E14` nocturnal backdrop, frosted translucent surfaces, specular rim)

---

## 30-Second Quick Start

### 1. Use the Live Web Prompt Builder
1. Open **[https://violetlmy.github.io/web-prompt-builder/](https://violetlmy.github.io/web-prompt-builder/)** (or download [`index.html`](index.html) and open it offline).
2. Pick a **Template**, select your **Target AI Builder** (`Cursor`, `v0`, `Lovable`, `Bolt.new`, or `Claude / General`), and choose a **Visual Style Preset**.
3. Enter your product name, target audience, 1-sentence value prop, and accent hex.
4. Click **Copy Prompt** to paste into your AI builder, or click **Download `.cursorrules`** to save a project-specific rules file.

### 2. Drop VibUI Design Rules into Cursor
Copy either file into your repository root:

```bash
# Classic project-wide rules file
curl -fsSL https://raw.githubusercontent.com/violetlmy/web-prompt-builder/main/.cursorrules -o .cursorrules

# Or modern Cursor scoped rule (.mdc)
mkdir -p .cursor/rules
curl -fsSL https://raw.githubusercontent.com/violetlmy/web-prompt-builder/main/.cursor/rules/vibui-design-system.mdc -o .cursor/rules/vibui-design-system.mdc
```

### 3. Install the Agent Skill (`SKILL.md`)
Copy [`skills/vibui-web-design/SKILL.md`](skills/vibui-web-design/SKILL.md) into your agent's skills directory (for example `.claude/skills/vibui-web-design/SKILL.md` or `.agents/skills/vibui-web-design/SKILL.md`):

```bash
mkdir -p .claude/skills/vibui-web-design
curl -fsSL https://raw.githubusercontent.com/violetlmy/web-prompt-builder/main/skills/vibui-web-design/SKILL.md -o .claude/skills/vibui-web-design/SKILL.md
```

---

## 中文说明

**在线体验：** **[https://violetlmy.github.io/web-prompt-builder/#zh](https://violetlmy.github.io/web-prompt-builder/#zh)**

这是一个零依赖、离线可用的开源 **AI 网页设计提示词生成器 + Cursor 设计规范 + Agent Skill**，专为 **Cursor、v0、Lovable、Bolt.new 和 Claude** 打造，帮助你快速生成高审美、去“AI 模板味”的前端设计需求。

### 30 秒上手

1. **在线或离线生成提示词**：直接打开 [在线页面](https://violetlmy.github.io/web-prompt-builder/#zh)（或下载 [`index.html`](index.html) 双击运行，支持中英文切换），从 **10 个高频模板**（整页 / 核心区块 / 视觉组件）、**5 种 AI 工具模式**与 **4 套视觉预设** 中自由组合，填写产品信息后一键复制提示词或下载定制 `.cursorrules`。
2. **在 Cursor 中复用设计规范**：将本仓库根目录的 [`.cursorrules`](.cursorrules) 或 [`.cursor/rules/vibui-design-system.mdc`](.cursor/rules/vibui-design-system.mdc) 放入你的项目，即可自动约束 CSS 变量令牌、标题字重字距（`font-weight: 500` / `-0.025em`）、非对称排版、防伪造数据规则及 `360px` / `:focus-visible` 自检。
3. **安装标准 Agent Skill**：将 [`skills/vibui-web-design/SKILL.md`](skills/vibui-web-design/SKILL.md) 放入 Claude Code、Cursor 或支持 Agent Skills 的目录，即可在各类建站任务中稳定复用同一套视觉指导与质检标准。

本仓库所有文件均完全开源、纯本地运行，不会上传任何输入内容。

---

## Project Background / 项目来源

This open-source repository is maintained by **[VibUI](https://vibui.dev/free?utm_source=github&utm_medium=readme&utm_campaign=web_prompt_builder)** — a curated library of **5,100+ web design prompts** for AI coding tools.

- Everything in this GitHub repository (the 10-template builder, `.cursorrules`, `.mdc` rule, and `SKILL.md`) is free and open source with zero account or API key required.
- Want to browse more curated designs? Explore free samples on **[vibui.dev/free](https://vibui.dev/free?utm_source=github&utm_medium=readme&utm_campaign=web_prompt_builder)** (sign-in required on the website to copy prompts).
- Need full access to all **5,100+ prompts**? See **[vibui.dev/membership](https://vibui.dev/membership?utm_source=github&utm_medium=readme&utm_campaign=web_prompt_builder)** — transparent **one-time payment** (**$9.99 / 90 days**, **$19.99 / 365 days**, or **$39.99 lifetime** — no subscription, no auto-renewal).

本项目由 **[VibUI](https://vibui.dev/free?utm_source=github&utm_medium=readme&utm_campaign=web_prompt_builder)** 团队开源维护。本仓库全部模板、规范文件与 Skill 均可免费离线使用；如需浏览更多案例，可访问 [VibUI 免费示例](https://vibui.dev/free?utm_source=github&utm_medium=readme&utm_campaign=web_prompt_builder) 或了解包含 **5,100+ 提示词** 的 [完整会员库](https://vibui.dev/membership?utm_source=github&utm_medium=readme&utm_campaign=web_prompt_builder)（一次性买断：$9.99 / 90 天、$19.99 / 365 天、$39.99 终身，无订阅、无自动续费）。
