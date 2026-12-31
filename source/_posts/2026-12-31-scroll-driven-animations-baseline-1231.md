---
title: 滚动驱动动画进入 Baseline：进度怎么算、区间怎么设、哪儿会悄悄失效
date: 2026-12-31 09:00
slug: scroll-driven-animations-baseline-1231
category: front-article
tags: [前端, css, animation, web-platform]
description: Firefox 159 补齐最后一块拼图。用 headless Chromium 实测进度映射与 animation-range 语义，外加三个静默失效的坑。
---

## 引言

「用滚动条当时钟」的 CSS 提案 2014 年就有了，十二年过去才真正三足鼎立：Chrome 115、Safari 26 之后，**Firefox 159 于 2026 年 10 月 27 日默认开启**，滚动驱动动画（Scroll-driven Animations）正式进入 Baseline Newly available。

在这之前，「滚到一半淡入」只有两条路：`scroll` 事件 + `requestAnimationFrame` 里读 `scrollTop` 算进度——主线程越忙越抖；或者 `IntersectionObserver` 切 class——只有「进了 / 没进」两个状态，表达不了「跟着进度走」。

滚动驱动动画的路子是把动画的时钟换掉：不再挂在 `DocumentTimeline` 上按秒走，而是拿滚动进度当 0% 到 100%。这篇文章里的数字都是量出来的：headless Chromium 149（Chrome 159 系内核）、800×600 视口，逐档改 `scrollTop` 再读 `getComputedStyle`。

## 一、两种时间轴

**`scroll()`：把进度绑到某个滚动容器的偏移上。**

```css
.reading-progress {
  position: fixed;
  inset: 0 0 auto 0;
  height: 3px;
  transform-origin: 0 50%;
  background: linear-gradient(90deg, #2563eb, #16a34a);
  animation: progress linear both;
  animation-timeline: scroll(root block);
}

@keyframes progress {
  from { transform: scaleX(0); }
  to   { transform: scaleX(1); }
}
```

`scroll(<scroller> <axis>)` 里，scroller 取 `nearest`（默认，最近的可滚动祖先）、`root`（文档滚动条）或 `self`；axis 取 `block` / `inline` / `x` / `y`。进度公式只有一条：`scrollTop / (scrollHeight - clientHeight)`。拿一个 1204px 内容、200px 高的容器（最大可滚 1004px）实测：

| scrollTop | 0 | 251 | 502 | 753 | 1004 |
| --- | --- | --- | --- | --- | --- |
| scaleX | 0 | 0.25 | 0.5 | 0.75 | 1 |

分毫不差。

**`view()`：把进度绑到元素在滚动端口里的可见程度。** 还没露头是 0，完全离开是 1。卡片入场、段落高亮都靠它：

```css
.reveal {
  animation: reveal linear both;
  animation-timeline: view();
  animation-range: entry 0% entry 100%;
}

@keyframes reveal {
  from { opacity: 0; transform: translateY(24px); }
  to   { opacity: 1; transform: none; }
}
```

注意 `animation-range` 这一行不能省——省了就是另一个故事。

## 二、animation-range：默认值几乎总不是你要的

`view()` 不写 `animation-range` 时，默认区间是 `cover 0% → cover 100%`，也就是从「元素顶边刚碰到视口底边」到「元素底边离开视口顶边」。区间长度是 **视口高度 + 元素高度**，而不是元素自己。

实测一个 50×50 的方块、600px 视口（区间长 650px）：

| 元素顶边 top | 600 | 200 | 50 | 0 |
| --- | --- | --- | --- | --- |
| opacity | 0 | 0.615 | 0.846 | 0.923 |

`0.923 = 600 / 650`。元素都已经贴到屏幕顶端了，动画才走了 92%，剩下的要等它离开才演完。用它做进场淡入，用户看到的是磨磨蹭蹭一直在变的过程——「用了 view() 但节奏不对」多半就是这里。

换成 `entry 0% → entry 100%`：区间从「顶边碰视口底」到「底边碰视口底」，**长度恰好是这个元素自己的高度**。同一个 50px 元素实测：

| 元素 top | 600 | 590 | 575 | 560 | 550 |
| --- | --- | --- | --- | --- | --- |
| opacity | 0 | 0.2 | 0.5 | 0.8 | 1 |

再压一半，`entry 0% entry 50%`：

| 元素 top | 600 | 590 | 585 | 575 |
| --- | --- | --- | --- | --- |
| opacity | 0 | 0.4 | 0.6 | 1 |

区间只剩 25px（元素高度的一半），`10/25 = 0.4`、`15/25 = 0.6`。百分比是相对**当前命名区间**的，和 CSS 里其它百分比的直觉一致。

四个可用的命名区间，语义和长度（元素高 h、视口高 v）分别是：

- `cover`：从开始进入到完全离开，长度 v + h；
- `entry`：从开始进入到完全进入，长度 h；
- `contain`：从完全进入到开始离开，长度 v − h；
- `exit`：从开始离开到完全离开，长度 h。

起止还可以各取一个区间名，比如 `animation-range: entry 0% cover 40%`，意思是「入场那时走完四成就定格」。

## 三、三个「不报错但就是不动」的坑

**坑 1：`animation` 简写会把 `animation-timeline` 冲掉。**

```css
/* 错：第二行把 timeline 重置回 auto */
.card {
  animation-timeline: view();
  animation: reveal linear both;
}
```

`animation-timeline` 在 `animation` 简写里是 reset-only 分量，简写一出现就清零。实测：这一对写法的最终 `scaleX` 是 1——动画落回默认的 `DocumentTimeline`，`animation-duration: auto` 按 0 秒算，配上 `both` 直接停在最后一帧；而顺序正确的那个，在同一个滚动位置拿到 0.486 的真实进度。修法只有两种：把 `animation-timeline` 写在 `animation` 后面，或者干脆别用简写。

**坑 2：容器不溢出，时间轴是 inactive，但看起来一切正常。**

拿一个 100px 高、内容也是 100px（`scrollHeight === clientHeight`）的容器当 `scroll()` 的时间轴，实测：元素自己的 `opacity: 0.5` 原样呈现，关键帧一帧都没应用。但 `getAnimations()` 照样返回 1 个动画，`timeline` 是 `ScrollTimeline`，`playState` 还是 `running`。所以别用「有没有动画对象」判断它有没有生效——先确认容器真的能滚。

**坑 3：命名时间轴跑到作用域外，静默演完。**

```css
.feed  { scroll-timeline-name: --feed; overflow-y: auto; }
.badge { animation-timeline: --feed; } /* 若 .badge 不在 .feed 的祖先链上 */
```

把 `scroll-timeline-name` 定义在滚动容器里、动画元素写在容器外（兄弟或更上层），`--feed` 就解析不到。实测这个元素的动画 `timeline === null`、`duration` 为 0、`playState` 直接是 `finished`，`scaleX` 停在 1——和坑 1 一模一样的「0 秒演完」，控制台一条报错都没有。解法是给共同祖先加 `timeline-scope: --feed;`。实测加上之后 `timeline` 恢复成 `ScrollTimeline`，在 300px 可滚距离里滚到一半时拿到 0.5。

## 四、怎么降级才稳

```css
/* 基础样式就写成「已经是最终态」 */
.reveal { opacity: 1; }

@supports (animation-timeline: view()) {
  .reveal {
    animation: reveal linear both;
    animation-timeline: view();
    animation-range: entry 0% entry 100%;
  }
}

@media (prefers-reduced-motion: reduce) {
  .reveal { animation: none; }
}
```

为什么不靠自动降级：在不支持 `animation-timeline` 的浏览器里，`animation: reveal linear both` 就是一段 0 秒的时间动画，配 `both` 会直接停在 `to` 帧——上面三个坑的实测数据已经证明这一点（`duration 0`、`playState finished`）。如果你的 `to` 帧正好是「显示出来」，碰巧没事；一旦动画方向相反（可见到隐藏、满到空），旧浏览器会直接停在错的状态。base 写终态、动画包进 `@supports`，是不需要猜的那种写法。

另外两条经验：

- **只动 `transform` / `opacity`。** 这类动画可以留在合成线程上跑，主线程忙也不掉帧；动 `width`、`height`、`top` 就回到主线程重新布局，等于白换。
- **`prefers-reduced-motion` 一定要关。** 滚动驱动的动画同样会让人不适，而用户没有别的开关可按。

## 小结

滚动驱动动画适合「进度映射」类的效果：进度条、视差、入场淡入、滚动到某处的高亮。反过来，如果需求是「进入过一次就播完整的 1 秒动画，之后怎么滚都不管」，它并不合适——那是 `IntersectionObserver` + class 的活，或者 Chrome 146 起才出现的 `animation-trigger` / `timeline-trigger`（滚动触发动画，Firefox 与 Safari 尚未实现）。有回弹、拖拽、时间线编排的复杂动效，仍然交给 GSAP、Motion 这类库。

Baseline 的节点：Chrome 115、Safari 26、Firefox 159（2026 年 10 月 27 日），Newly available 从 2026 年 10 月起算。「最新版都有」不等于「所有人都有」，存量用户里还混着老版本，用 `@supports` 把增强层隔开，成本一行，换来的是不用再修布局。
