<p align="center">
  <img src="assets/screenshots/01-cover.png" alt="StemStar HTML Slides" width="879" />
</p>

<p align="center">
  <strong>给 StemStar 教研团队定制的 HTML 演讲 Skill — 告别 PPT，一键生成品牌投屏演示</strong>
</p>

---

## 能力

| 能力 | 说明 |
|------|------|
| 🎨 品牌专属主题 | StemStar（斯坦星球）深蓝 + 橙色 VI，唯一默认风格，不搞多套选择 |
| 📄 单文件 HTML | 纯手写 CSS/JS，零外部依赖，双击浏览器直接投屏 |
| ⌨️ 多模态翻页 | 键盘 ← → · 空格 · PageUp/Down · Home/End / 滚轮 / 触屏滑动 |
| 🗂️ ESC 缩略图索引 | 网格卡片概览所有页面，点击直达 |
| 📺 F 键全屏 | 一键进入全屏投屏模式 |
| 🎬 入场动画 | 每页内容 staggered 渐入，节奏感强 |
| 🏷️ 6 种核心版式 | 封面 / 目录 / 章节分隔 / 正文 / 卡片网格 / 结束页 |
| 🌏 中文优化 | 微软雅黑字体栈，字号 vw/vh 自适配，16:9 横版 |

---

## 效果预览

| Cover | Section Divider |
|-------|-----------------|
| ![](assets/screenshots/01-cover.png) | ![](assets/screenshots/02-section.png) |

| Content List | Card Grid |
|--------------|-----------|
| ![](assets/screenshots/03-content.png) | ![](assets/screenshots/04-cards.png) |

| Ending | ESC Overview |
|--------|-------------|
| ![](assets/screenshots/05-ending.png) | ![](assets/screenshots/06-overview.png) |

---

## 安装

<details open>
<summary><strong>方法一：让 AI 助手帮你装（推荐）</strong></summary>

直接对 WorkBuddy / CodeBuddy 说：

> **"帮我把 github.com/Amasun93/stemstar-html-slides 这个 skill 装到我的本地"**

AI 助手会自动 clone、注册、配置好。
</details>

<details>
<summary><strong>方法二：git clone（手动）</strong></summary>

```bash
# WorkBuddy
git clone https://github.com/Amasun93/stemstar-html-slides.git ~/.workbuddy/skills/stemstar-html-slides

# CodeBuddy
git clone https://github.com/Amasun93/stemstar-html-slides.git ~/.codebuddy/skills/stemstar-html-slides
```
</details>

---

## 使用

安装后，直接对 AI 助手说：

> *"帮我做一个关于'科创教育实践'的 StemStar 讲座，面向家长，大概 12 页"*

> *"生成一个 HTML 演讲稿，主题是 AI 辅助教学，受众是教研团队"*

> *"把这个讲座大纲做成 StemStar 风格的 slides"*

Skill 会先确认受众和页数，然后生成**单文件 HTML**，浏览器直接打开就能投屏。

---

## 版式

| ID | 名称 | 背景 | 适用 |
|----|------|------|------|
| L01 | Cover 封面 | 深蓝渐变 | 开场、标题展示 |
| L02 | TOC 目录 | 浅蓝底 #F5F7FB | 大纲导航 |
| L03 | Section 章节分隔 | 深蓝 + 橙色大横幅 | 章节节奏切换 |
| L04 | Content 正文 | 白底 | 要点列表、概念解释 |
| L05 | Card Grid 卡片 | 浅蓝底 | 多要点并列 |
| L06 | Ending 结束 | 深蓝渐变 | 简洁致谢收尾 |

---

## 品牌色

| 颜色 | HEX | 用途 |
|------|-----|------|
| 🔵 主色蓝 | `#1A3C96` | 标题、深色背景 |
| 🟠 辅色橙 | `#E87800` | 强调、CTA、章节横幅 |
| 🌑 深蓝渐变 | `#0A1628 → #1A3C96` | 封面、章节页、结束页 |

---

## 文件结构

```
stemstar-html-slides/
├── SKILL.md                    # AI 使用指引（触发词、工作流、版式速查）
├── README.md                   # 本文件
├── assets/
│   ├── template.html           # HTML 单文件骨架模板
│   └── screenshots/            # 效果截图
└── references/
    ├── brand-tokens.md         # 品牌设计令牌（CSS 变量全集）
    └── layouts.md              # 6 种版式 HTML 规范
```

---

## 设计哲学

**Skill = 品牌共识 + 版式约束，不是自由画布。**

不给 AI 十几套风格选项——因为 StemStar 品牌只有一个。把品牌色值、字体、版式写成硬约束，AI 没得选，反而输出一致性最高。

**用版式约束代替审美教育。** 6 种版式覆盖了 StemStar 讲座 95% 的场景。AI 不需要懂设计，只要把内容填进对的版式。

> 目标是：任何同事生成的 slides，看起来都像同一个人做的。

---

<p align="center">
  <sub>由 <b>大卫老师 · StemStar（斯坦星球）IdeaLab</b> 维护 · MIT License</sub><br/>
  <sub>基于 <a href="https://github.com/op7418">guizang-ppt-skill</a> 技术骨架 + <a href="#">stan-slides</a> 品牌规范</sub>
</p>
