# 斯坦星球 HTML Deck 品牌设计令牌

> 所有 CSS 变量必须以 `--stan-` 前缀，防止与宿主页面冲突。

---

## 主色系

| 令牌 | 值 | 用途 |
|------|-----|------|
| `--stan-blue` | `#1A3C96` | 主色蓝：标题、深色背景、重点文字 |
| `--stan-blue-l` | `#2E56C4` | 浅蓝：渐变辅助、链接、hover |
| `--stan-blue-p` | `#EDF1FA` | 蓝底：浅色卡片、Tag 背景 |
| `--stan-blue-darkest` | `#0A1628` | 极深蓝：封面背景渐变起点 |

## 辅色系

| 令牌 | 值 | 用途 |
|------|-----|------|
| `--stan-orange` | `#E87800` | 辅色橙：强调、CTA、分隔线、按钮 |
| `--stan-orange-l` | `#FF9A2E` | 浅橙：深色背景上的强调文字 |
| `--stan-orange-p` | `#FFF6ED` | 橙底：浅色 Tag 背景 |

## 功能色

| 令牌 | 值 | 用途 |
|------|-----|------|
| `--stan-green` | `#7CB342` | 点缀绿：正向指标、完成状态 |
| `--stan-red` | `#E53935` | 强调红：警示、重要标注 |

## 中性色（亮色页面）

| 令牌 | 值 | 用途 |
|------|-----|------|
| `--stan-bg` | `#F5F7FB` | 页面背景（浅灰蓝） |
| `--stan-card` | `#FFFFFF` | 卡片背景 |
| `--stan-txt` | `#111827` | 主文字（近黑） |
| `--stan-txt2` | `#4B5563` | 二级文字（灰） |
| `--stan-txt3` | `#9CA3AF` | 三级文字（浅灰） |
| `--stan-bdr` | `#E5E7EB` | 边框/分割线 |

## 深色模式（科技感）

| 令牌 | 值 | 用途 |
|------|-----|------|
| `--stan-dark-start` | `#0A1628` | 深色渐变起点 |
| `--stan-dark-mid` | `#122352` | 深色渐变中段 |
| `--stan-dark-end` | `#1A3C96` | 深色渐变终点 |
| `--stan-dark-bg` | `#0A1128` | 最深底色（body） |

## 字体

| 令牌 | 值 |
|------|-----|
| `--stan-font` | `"Microsoft YaHei", "PingFang SC", "Hiragino Sans GB", "Noto Sans SC", -apple-system, sans-serif` |
| `--stan-mono` | `"Consolas", "SF Mono", "Cascadia Code", ui-monospace, monospace` |

## 字号（vw/vh 相对单位）

| 令牌 | 值 | 用途 |
|------|-----|------|
| `--stan-fs-hero` | `min(8vw, 14vh)` | 封面超大标题 |
| `--stan-fs-h1` | `min(5vw, 9vh)` | 章节标题 |
| `--stan-fs-h2` | `min(3.2vw, 6vh)` | 页面标题 |
| `--stan-fs-body` | `max(14px, 1.3vw)` | 正文 |
| `--stan-fs-small` | `max(11px, 0.9vw)` | 小字/脚注 |

## 间距

| 令牌 | 值 |
|------|-----|
| `--stan-sp-xs` | `8px` |
| `--stan-sp-sm` | `16px` |
| `--stan-sp-md` | `24px` |
| `--stan-sp-lg` | `40px` |
| `--stan-sp-xl` | `64px` |

## 圆角

| 令牌 | 值 |
|------|-----|
| `--stan-radius-card` | `20px` |
| `--stan-radius-tag` | `30px` |
| `--stan-radius-btn` | `8px` |

## 封面 / 封底专用深色渐变

```css
background: linear-gradient(135deg, #0A1628 0%, #122352 40%, #1A3C96 100%);
```

## 装饰色块

```css
/* 橙色强调条 */
.accent-bar {
  width: 60px; height: 4px;
  background: var(--stan-orange);
  border-radius: 2px;
}

/* 蓝→橙渐变分割线 */
.gradient-sep {
  height: 3px;
  background: linear-gradient(90deg, var(--stan-blue), var(--stan-orange));
  border-radius: 2px;
}
```

---

*基于 stan-slides/references/brand-guide.md 提取，适配 HTML Deck 格式*
