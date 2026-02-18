---
name: ui-ux-pro-max
description: "UI/UX 设计智能助手。包含 50+ 样式、97 个配色方案、57 个字体搭配、99 条 UX 指南、25 种图表类型，覆盖 9 个技术栈（React、Next.js、Vue、Svelte、SwiftUI、React Native、Flutter、Tailwind、shadcn/ui）。支持：规划、构建、设计、实施、审查、修复、优化、增强、重构、检查 UI/UX 代码。"
---

# UI/UX Pro Max - 设计智能助手

用于 Web 和移动应用设计的综合指南。包含可搜索的数据库，包含优先级推荐。

## 前提条件

需要 Python 3.x（无需额外依赖）：

```bash
python3 --version || python --version
```

## 使用方法

### Step 1: 生成设计系统（推荐）

使用 `--design-system` 获取包含推理的全面推荐：

```bash
python3 .opencode/skills/ui-ux-pro-max/scripts/search.py "<产品类型> <行业> <关键词>" --design-system [-p "项目名称"]
```

示例：
```bash
python3 .opencode/skills/ui-ux-pro-max/scripts/search.py "saas fintech dashboard" --design-system -p "Finance App"
```

### Step 2: 补充详细搜索

获取更多细节：

```bash
python3 .opencode/skills/ui-ux-pro-max/scripts/search.py "<关键词>" --domain <领域> [-n <结果数量>]
```

### Step 3: 技术栈指南

获取特定技术栈的最佳实践（默认 `html-tailwind`）：

```bash
python3 .opencode/skills/ui-ux-pro-max/scripts/search.py "<关键词>" --stack <技术栈>
```

## 可用领域

| 领域 | 用途 | 示例关键词 |
|------|------|-----------|
| `product` | 产品类型推荐 | SaaS, e-commerce, portfolio, healthcare |
| `style` | UI 样式、颜色、效果 | glassmorphism, minimalism, dark mode, brutalism |
| `typography` | 字体搭配、Google Fonts | elegant, playful, professional, modern |
| `color` | 按产品类型的配色方案 | saas, ecommerce, healthcare, beauty |
| `landing` | 页面结构、CTA 策略 | hero, testimonial, pricing, social-proof |
| `chart` | 图表类型、库推荐 | trend, comparison, timeline, funnel, pie |
| `ux` | 最佳实践、反模式 | animation, accessibility, z-index, loading |
| `react` | React/Next.js 性能 | waterfall, bundle, suspense, memo, rerender |
| `web` | Web 界面指南 | aria, focus, keyboard, semantic, virtualize |

## 可用技术栈

| 技术栈 | 重点 |
|--------|------|
| `html-tailwind` | Tailwind 工具类、响应式、无障碍（默认）|
| `react` | 状态、Hooks、性能、模式 |
| `nextjs` | SSR、路由、图片、API 路由 |
| `vue` | Composition API、Pinia、Vue Router |
| `svelte` | Runes、Stores、SvelteKit |
| `swiftui` | Views、State、Navigation、Animation |
| `react-native` | Components、Navigation、Lists |
| `flutter` | Widgets、State、Layout、Theming |
| `shadcn` | shadcn/ui 组件、主题化、表单、模式 |
| `jetpack-compose` | Composables、Modifiers、State Hoisting |

## 优先级规则

| 优先级 | 类别 | 影响 |
|--------|------|------|
| 1 | Accessibility | 关键 |
| 2 | Touch & Interaction | 关键 |
| 3 | Performance | 高 |
| 4 | Layout & Responsive | 高 |
| 5 | Typography & Color | 中 |
| 6 | Animation | 中 |
| 7 | Style Selection | 中 |
| 8 | Charts & Data | 低 |

## 快速参考

### Accessibility（关键）
- `color-contrast` - 普通文本最低 4.5:1 对比度
- `focus-states` - 交互元素上的可见焦点环
- `alt-text` - 有意义图像的描述性 alt 文本
- `aria-labels` - 仅图标按钮的 aria-label
- `keyboard-nav` - Tab 顺序与视觉顺序匹配
- `form-labels` - 使用带 for 属性的 label

### Touch & Interaction（关键）
- `touch-target-size` - 最小 44x44px 触摸目标
- `hover-vs-tap` - 主要交互使用 click/tap
- `loading-buttons` - 异步操作期间禁用按钮
- `error-feedback` - 问题附近显示清晰错误信息
- `cursor-pointer` - 为可点击元素添加 cursor-pointer

### Performance（高）
- `image-optimization` - 使用 WebP、srcset、懒加载
- `reduced-motion` - 检查 prefers-reduced-motion
- `content-jumping` - 为异步内容预留空间

### Layout & Responsive（高）
- `viewport-meta` - width=device-width initial-scale=1
- `readable-font-size` - 移动端正文最小 16px
- `horizontal-scroll` - 确保内容适应视口宽度
- `z-index-management` - 定义 z-index 层级 (10, 20, 30, 50)

## 常见专业 UI 规则

### 图标 & 视觉元素

| 规则 | 应做 | 不应做 |
|------|------|--------|
| **无表情包图标** | 使用 SVG 图标 (Heroicons, Lucide) | 使用 🎨 🚀 ⚙️ 作为 UI 图标 |
| **稳定的悬停状态** | 悬停时使用 color/opacity 过渡 | 使用 scale 变换导致布局偏移 |
| **正确的品牌 logo** | 从 Simple Icons 研究官方 SVG | 猜测或使用不正确的 logo 路径 |
| **一致的图标大小** | 使用固定 viewBox (24x24) 配合 w-6 h-6 | 随机混合不同的图标大小 |

### 交互 & 光标

| 规则 | 应做 | 不应做 |
|------|------|--------|
| **Cursor pointer** | 为所有可点击/悬停卡片添加 `cursor-pointer` | 交互元素保留默认光标 |
| **悬停反馈** | 提供视觉反馈（颜色、阴影、边框）| 无指示元素可交互 |
| **平滑过渡** | 使用 `transition-colors duration-200` | 即时状态变化或太慢（>500ms）|

### 浅色/深色模式对比度

| 规则 | 应做 | 不应做 |
|------|------|--------|
| **浅色模式玻璃卡片** | 使用 `bg-white/80` 或更高不透明度 | 使用 `bg-white/10`（太透明）|
| **浅色模式文本对比度** | 文本使用 `#0F172A` (slate-900) | 正文使用 `#94A3B8` (slate-400) |
| **浅色模式柔和文本** | 最小使用 `#475569` (slate-600) | 使用 gray-400 或更浅 |
| **边框可见性** | 浅色模式使用 `border-gray-200` | 使用 `border-white/10`（不可见）|

### 布局 & 间距

| 规则 | 应做 | 不应做 |
|------|------|--------|
| **浮动导航栏** | 添加 `top-4 left-4 right-4` 间距 | 导航栏贴靠 `top-0 left-0 right-0` |
| **内容 padding** | 考虑固定导航栏高度 | 内容隐藏在固定元素后面 |
| **一致的 max-width** | 使用相同的 `max-w-6xl` 或 `max-w-7xl` | 混合不同的容器宽度 |

## 交付前检查清单

交付 UI 代码前验证以下项目：

### 视觉质量
- [ ] 无使用表情包作为图标（改用 SVG）
- [ ] 所有图标来自一致的图标集 (Heroicons/Lucide)
- [ ] 品牌 logo 正确（从 Simple Icons 验证）
- [ ] 悬停状态不会导致布局偏移
- [ ] 直接使用主题颜色 (bg-primary) 而非 var() 包装器

### 交互
- [ ] 所有可点击元素有 `cursor-pointer`
- [ ] 悬停状态提供清晰的视觉反馈
- [ ] 过渡平滑 (150-300ms)
- [ ] 键盘导航的焦点状态可见

### 浅色/深色模式
- [ ] 浅色模式文本有足够对比度（最低 4.5:1）
- [ ] 浅色模式玻璃/透明元素可见
- [ ] 两种模式下边框可见
- [ ] 交付前测试两种模式

### 布局
- [ ] 浮动元素与边缘有适当间距
- [ ] 无内容隐藏在固定导航栏后面
- [ ] 在 375px、768px、1024px、1440px 响应式
- [ ] 移动端无水平滚动

### 无障碍
- [ ] 所有图片有 alt 文本
- [ ] 表单输入有标签
- [ ] 颜色不是唯一指示器
- [ ] 尊重 `prefers-reduced-motion`
