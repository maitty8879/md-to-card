# 社论风 (Compact Editorial)

高密度、高对比、报纸头版质感的现代社论风格。

## 视觉规范

### 配色

| 用途 | 色值 | 说明 |
|------|------|------|
| 背景 | `#e5e0d8` | 纸张色 |
| 主文字 | `#2c241b` | 深褐 |
| 强调色 | `#c17c4a` | 爱马仕橙 |
| 分割线 | `#dcd6ce` | 浅灰暖色 |

### 字体

通过 Google Fonts 引入：

```
Noto Serif SC (wght@900) → 重磅标题
Oswald → 数据、编号
Noto Sans SC → 正文
```

### 质感

- 必须叠加 `feTurbulence` SVG 噪点（透明度 0.05）模拟纸张质感
- 阴影参数：`0 20px 40px -10px rgba(60, 48, 32, 0.15)`

## 布局结构

卡片参数：`width: 360px`，`min-height: 480px`（3:4 宽高比），`rounded-xl`

### Header 区

- 超大衬线标题（`4.5rem+`，Noto Serif SC 900）
- 英文副标题
- 底部粗黑贯穿线（`border-b-3`）

### Body 区

- **摘要区**：浅色底 `#ece8e1` + 左侧橙色粗边框
- **网格区**：2-3 列白色卡片，紧凑排列（图标 + 小标题 + 说明文字）

### Footer 区

- 全深色背景 `#2c241b`
- 白色 Oswald 超大数字展示
- 视觉重心收尾

## 动效

- 所有元素按 `animation-delay` 依次上浮入场
- 使用 `animation-fill-mode: forwards` 确保导出时为终态

## 禁止事项

- ❌ 大面积留白（Padding < 40px）
- ❌ 宽松行距
- ❌ 亮纯色背景（如纯白、纯蓝）
- ❌ 使用外部 CSS 框架（如 Tailwind CDN）

## 输出要求

仅输出完整 HTML 代码，所有 CSS 写在 `<style>` 标签内，不需要 Markdown 包裹或说明文字。
