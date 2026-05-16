# 斯坦星球 HTML Deck 版式库

> 6 种核心版式，覆盖教育讲座全场景。每页必需指定 `data-layout`。

---

## 版式总览

| ID | 名称 | 背景 | 用途 |
|----|------|------|------|
| `L01` | 封面 Hero | 深蓝渐变 | 开场、系列标题、品牌展示 |
| `L02` | 目录 TOC | 浅蓝白底 | 大纲导航、章节概览 |
| `L03` | 章节分隔 | 深蓝+橙条 | 章节过渡、节奏切换 |
| `L04` | 正文单栏 | 白色 | 图文分栏、概念解释 |
| `L05` | 卡片网格 | 浅蓝底 | 多要点并列、课程特色 |
| `L06` | 结束页 | 深蓝渐变 | 结尾致谢、联系方式 |

---

## L01 · 封面 Hero

**CSS 类**: `.stan-slide.hero-dark`

```html
<section class="stan-slide hero-dark" data-layout="L01">
  <div class="stan-canvas">
    <div class="stan-chrome">
      <span class="stan-brand">斯坦星球</span>
      <span class="stan-date">日期</span>
    </div>
    <div class="stan-hero-center">
      <h1 class="stan-hero-title">演讲主标题</h1>
      <p class="stan-hero-sub">副标题 · 一句话说明主题</p>
      <div class="stan-hero-footer">
        <span>演讲人 · 部门</span>
        <span>← → 翻页</span>
      </div>
    </div>
  </div>
</section>
```

**规范**:
- 背景: `linear-gradient(135deg, #0A1628, #122352, #1A3C96)`
- 标题字号: `min(8vw, 14vh)`, `font-weight: 800`
- 副标题: `min(2vw, 3.6vh)`, 透明度 0.7
- 右下角品牌标识: 皇冠 + STEM 标签

---

## L02 · 目录 TOC

**CSS 类**: `.stan-slide.toc-light`

```html
<section class="stan-slide toc-light" data-layout="L02">
  <div class="stan-canvas">
    <div class="stan-chrome">
      <span>CONTENTS</span>
      <span>02 / NN</span>
    </div>
    <div class="stan-toc-grid">
      <div class="stan-toc-item">
        <span class="stan-toc-num">01</span>
        <span class="stan-toc-title">章节一标题</span>
      </div>
      <!-- 重复 4-6 项 -->
    </div>
  </div>
</section>
```

**规范**:
- 背景: `#F5F7FB`
- 每个目录项: 左边橙色序号（`var(--stan-orange)`），右边标题文字
- 2 列网格排列（`grid-template-columns: 1fr 1fr`）
- 目录项之间用细线分隔

---

## L03 · 章节分隔（橙色横幅款）

**CSS 类**: `.stan-slide.section-divider`

```html
<section class="stan-slide section-divider" data-layout="L03">
  <div class="stan-canvas">
    <div class="stan-section-banner" data-anim>
      <span class="stan-section-num">01/</span>
      <h2 class="stan-section-title">章节标题</h2>
    </div>
  </div>
</section>
```

**规范**:
- 背景: 深蓝渐变 `#0A1628 → #122352 → #1A3C96`
- 橙色横幅: 全宽 `var(--stan-orange)`，4vh 上下 padding
- 序号: 左侧大水印风格，`min(12vw, 20vh)`，白色 15% 透明度，微软雅黑
- 标题: 白色 `font-weight: 700`，字号 `min(5vw, 9vh)`
- 横幅垂直居中，简洁干净无额外装饰

---

## L04 · 正文单栏

**CSS 类**: `.stan-slide.content-single`

```html
<section class="stan-slide content-single" data-layout="L04">
  <div class="stan-canvas">
    <div class="stan-content-header">
      <div class="accent-bar"></div>
      <h3 class="stan-content-title">页面标题</h3>
    </div>
    <div class="stan-content-body">
      <!-- 单一内容区 -->
    </div>
  </div>
</section>
```

**规范**:
- 背景: `#FFFFFF`
- 标题前有橙色短条（60px × 4px）
- 标题字号: `min(3.2vw, 6vh)`, `font-weight: 700`, 颜色 `var(--stan-blue)`
- 正文字号: `max(14px, 1.3vw)`

**变体 L04-split**: 左右分栏（`.content-split`），左文右图或左图右文。

---

## L05 · 卡片网格

**CSS 类**: `.stan-slide.card-grid`

```html
<section class="stan-slide card-grid" data-layout="L05">
  <div class="stan-canvas">
    <h3 class="stan-grid-title">模块标题</h3>
    <div class="stan-card-container">
      <div class="stan-card">
        <div class="stan-card-icon">🔬</div>
        <h4>卡片标题</h4>
        <p>卡片说明文字</p>
      </div>
      <!-- 2×2 或 2×3 排列 -->
    </div>
  </div>
</section>
```

**规范**:
- 背景: `#F5F7FB`
- 卡片: 白色底，20px 圆角，`box-shadow: 0 2px 12px rgba(0,0,0,0.06)`
- 2×2（默认）或 3×2 网格
- 卡片内标题色: `var(--stan-blue)`

---

## L06 · 结束页

**CSS 类**: `.stan-slide.ending-dark`

```html
<section class="stan-slide ending-dark" data-layout="L06">
  <div class="stan-canvas">
    <div class="stan-ending-center">
      <h2 class="stan-ending-title" data-anim>感谢聆听</h2>
      <p class="stan-ending-sub" data-anim>一句总结/期待语</p>
    </div>
  </div>
</section>
```

**规范**:
- 背景: 同封面深蓝渐变
- 居中大标题 + 副标题，简洁干净
- 不需要署名、联系方式等额外信息

---

## 通用组件

### Chrome 顶部栏
```html
<div class="stan-chrome">
  <span class="stan-brand">斯坦星球</span>
  <span class="stan-page-num">03 / 12</span>
</div>
```

### 底部导航
```html
<div class="stan-nav">
  <span class="stan-nav-chapter">章节名</span>
  <span class="stan-nav-dots">● ○ ○ ○</span>
  <span class="stan-nav-hint">← → 翻页 · ESC 索引</span>
</div>
```

### 强调分割线
```html
<div class="accent-bar"></div>
```

### 高亮标记
```html
<span class="stan-highlight">重点文字</span>
<!-- 橙色背景高亮 -->
```

---

*版式基于 stan-slides PPT 模版提取，适配 16:9 横版 HTML Deck*
