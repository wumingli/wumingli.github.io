---
title: 别再猜 max-height 了：用 interpolate-size 和 calc-size 原生过渡到 height auto
date: 2026-12-18 09:00
slug: animate-to-height-auto-interpolate-size
category: front-article
tags: [前端, CSS, Web-Animation]
description: CSS 终于能原生过渡到 height auto：interpolate-size、calc-size 与 @starting-style 的用法、边界和降级方案。
---

## 引言

「展开高度从 0 到 auto 加个 transition」是前端日常需求里的常客，也是 CSS 里最经典的「做不到」之一。原因很直白：`height: auto` 不是长度值，浏览器在过渡开始前不知道终点是多少，于是只能直接跳变。

这些年大家摸索出的解法，各带一身毛病：

- **`max-height` 猜一个大值**：从 0 过渡到 999px，实际内容只有 80px 时，前面九成时间肉眼看不到动画，后面像慢动作拖尾；猜小了直接裁切。
- **JS 测 `scrollHeight`**：先设 `height: 0`，再读 `scrollHeight` 写回像素值，结束再设回 `auto`。每次展开都强制同步布局，还要处理连续点击、窗口 resize、字体加载后的高度变化。
- **`grid-template-rows: 0fr → 1fr`**：纯 CSS，目前最实用的方案，但需要额外包一层 `overflow: hidden` 的网格项，而且 `1fr` 的中间态是「按剩余空间分配」，不是内容的真实高度，做百分比或 `calc()` 派生时有局限。

Chromium 129 之后，标准层给出了第四个答案：`interpolate-size` 与 `calc-size()`。Chrome 129 起默认启用，不需要任何实验 flag。

## 一、interpolate-size：让内在关键字参与插值

`interpolate-size` 是一个**继承属性**，默认值 `numeric-only`——关键字不能参与动画本来就是默认行为。规范没有默认打开它，是因为大量旧样式表都假定「auto 不可动画」，贸然开启不向后兼容。

```css
:root {
  interpolate-size: allow-keywords;
}

.panel {
  height: 0;
  overflow: hidden;
  transition: height 0.3s ease;
}

.panel.is-open {
  height: auto;
}
```

开启之后，长度值与内在尺寸关键字之间就能插值。目前支持的关键字有 `auto`、`min-content`、`max-content`、`fit-content`，以及 `flex-basis` 上的 `content`。

几个容易踩的点：

1. **它只负责「放行」，不负责动画。** 没有 `transition`，`height: 0 → auto` 照样瞬变。
2. **必须是「长度/百分比 ↔ 关键字」**，两个关键字之间（如 `auto ↔ max-content`）不支持插值。
3. **它本身不可动画**，别写 `transition: interpolate-size`。
4. **作用范围要克制。** 挂在 `:root` 上最省事，但会改变全文档所有涉及内在尺寸的过渡；只给某个折叠组件用，就挂在它的父容器上：

```css
.accordion {
  interpolate-size: allow-keywords;
}
```

它是可继承的，常规的 `display: flex` / `grid` 容器不会打断继承链，但中间某层如果覆盖回 `numeric-only`，下面的元素就失效了。

一个实际例子：横向标签栏悬停时从固定宽度过渡到 `max-content`：

```css
nav a {
  width: 80px;
  overflow-x: clip;
  transition: width 0.35s ease;
}
nav a:hover,
nav a:focus-visible {
  width: max-content;
}
```

前提仍然是在 `:root` 或 `nav` 上声明了 `interpolate-size: allow-keywords`。

## 二、calc-size()：在内在尺寸上做算术

很多场景不是「0 到 auto」，而是「auto 再加一点」——比如展开后要留出 `2rem` 的底部间距。`calc()` 不允许 `auto` 出现在表达式里，于是有了 `calc-size()`：

```css
.panel.is-open {
  height: calc-size(auto, size + 2rem);
}
```

第一个参数是基准（可以是 `auto`、`min-content`、`max-content`、`fit-content`，也可以是具体长度），第二个参数里的 `size` 代表计算出的基准值。（规范另有一个 `any` 关键字，用于表达与基准无关的运算，日常很少用到。）

`calc-size()` 有两个值得记住的特性：

- **返回值自带插值能力**：属性值里出现 `calc-size()` 时，浏览器会自动对该部分应用 `allow-keywords` 语义，所以哪怕祖先没开 `interpolate-size`，`calc-size(auto, size + 2rem)` 也能参与过渡。只想对单个属性启用时，它比全局开关更精准。
- **不能嵌套**：`calc-size(calc-size(auto, size + 1rem), ...)` 这种写法不合法。

## 三、和 display 一起过渡：@starting-style 与 allow-discrete

高度能过渡之后，`<details>`、`<dialog>`、Popover 这类「从 `display: none` 到显示」的元素还差一步：`display` 是离散属性，默认不参与过渡。要让它动起来需要两把钥匙：

- `transition-behavior: allow-discrete`：让离散属性在过渡期间保持旧状态；
- `@starting-style`：提供「进入前」的初始样式，否则首次显示时浏览器没有上一帧可供过渡。

Chrome 131+ 支持 `::details-content` 伪元素，可以直接给 `<details>` 的内容做高度动画：

```css
:root {
  interpolate-size: allow-keywords;
}

details::details-content {
  block-size: 0;
  overflow: hidden;
  transition:
    block-size 0.3s ease,
    content-visibility 0.3s allow-discrete;
}

details[open]::details-content {
  block-size: auto;
}
```

`<details>` 切换时，浏览器会在 `content-visibility: hidden` 与 `visible` 之间切换；把它加入过渡并标记 `allow-discrete`，内容就会在整段高度动画期间保持可见，动画结束后再隐藏。旧浏览器不认识 `::details-content`，这条规则被忽略，`<details>` 退回原生行为，功能不受影响——是干净的渐进增强。

`<dialog>` 的入场过渡用 `@starting-style` 这样写：

```css
dialog {
  opacity: 0;
  transform: translateY(-8px);
  transition:
    opacity 0.25s ease,
    transform 0.25s ease,
    overlay 0.25s allow-discrete,
    display 0.25s allow-discrete;
}

dialog[open] {
  opacity: 1;
  transform: none;
}

@starting-style {
  dialog[open] {
    opacity: 0;
    transform: translateY(-8px);
  }
}
```

`overlay` 属性必须和 `display` 一起过渡，否则关闭时 `allow-discrete` 会让顶层的 dialog 一直留在 top layer 上，挡住页面点击。

## 四、兼容性与降级：现在该怎么落地

现实是：截至 2026 年 12 月，`interpolate-size` 与 `calc-size()` 仍然只有 Chromium 129+（Chrome、Edge、Opera、Samsung Internet 等）支持，**Safari 和 Firefox 都还没实现**。所以它目前不是「替代旧方案」，而是「叠加在旧方案上的增强」。

推荐三层策略：

1. **基线**：继续用 `grid-template-rows: 0fr → 1fr`，兼容性最好（Chrome 107+、Safari 16+、Firefox 66+）。

```css
.collapse {
  display: grid;
  grid-template-rows: 0fr;
  transition: grid-template-rows 0.3s ease;
}

.collapse.is-open {
  grid-template-rows: 1fr;
}

.collapse > .collapse-inner {
  overflow: hidden;
}
```

2. **增强**：用 `@supports` 检测，让 Chromium 走真实高度，其他浏览器留在 grid 方案：

```css
@supports (interpolate-size: allow-keywords) {
  .collapse {
    display: block;
    block-size: 0;
    overflow: hidden;
    transition: block-size 0.3s ease;
  }

  .collapse.is-open {
    block-size: auto;
  }
}
```

3. **注意动态内容**：`block-size: auto` 的终点由浏览器实时计算，过渡期间图片加载、字体切换导致内容变高时，Chromium 会重新计算目标值，这是它比 JS 测量省心的地方。但如果内容里有脱离文档流的绝对定位元素，`auto` 高度本来就不计入它们，那是布局问题，不是动画问题。

## 小结

`interpolate-size` 解决的是一个语义问题——承认 `auto` 是可以被插值的尺寸；`calc-size()` 补齐了在内在尺寸上做运算的表达能力；`@starting-style` 和 `allow-discrete` 则打通了 `display` 这一关。三者合起来，把过去必须用 JS 或 hack 才能做的展开、收起、抽屉入场，变成了一段声明式 CSS。

我的建议是：现阶段把它当增强特性用，基线仍用 grid 方案，不要为了少一层包裹就把 Safari 和 Firefox 用户丢掉。等两家浏览器跟上之后，`max-height` hack 大概才能真正退休。
