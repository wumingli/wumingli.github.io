---
title: 跨文档 View Transitions 实战：让多页站点也有 SPA 级页面转场
date: 2026-12-21 09:00
slug: cross-document-view-transitions-mpa
category: front-article
tags: [前端, View-Transitions, CSS]
description: 用 @view-transition 与 view-transition-name 在 MPA 里实现原生页面转场，含方向感知、共享元素与降级要点。
---

## 引言

多页应用（MPA）一直有个体验短板：页面切换是浏览器的一次硬跳转，白屏一闪、滚动条归零，视觉上是「断」的。过去要么上 SPA 路由框架，要么引入 view-transition 类的转场库，代价是整站架构或额外的 JS 包体。

现在浏览器把这件事收到了 CSS 层：跨文档 View Transitions（Cross-document View Transitions）允许同源的两个普通 HTML 页面之间直接播放转场动画，不需要路由、不需要拦截点击，也不要求改成 SPA。它的思路是「渐进增强」：支持的环境里页面切换是连贯的，不支持的环境里退化成普通跳转，没有任何功能损失。本文按最小接入、共享元素、方向感知、常见坑的顺序，把落地细节和代码过一遍。

## 一、最小接入：两行 CSS

前提条件只有两个：新旧页面同源，且**两个页面都要声明**开启转场：

```css
/* 两个页面都要加载这段样式 */
@view-transition {
  navigation: auto;
}
```

就这些。默认效果是新旧两页整页交叉淡入淡出。工作机制大致是：浏览器在旧页面卸载前给它拍一张视觉快照，等新页面完成首次渲染再拍一张，然后在两层快照之间做动画；真实 DOM 只在动画结束后才接管显示。

几个容易忽略的边界：

- 只在一端写 `@view-transition` 不会触发，必须是新旧文档都声明。
- 跨域跳转、在新标签页打开链接不会触发。
- 不支持的浏览器会直接忽略这个 at-rule，正常跳转，因此**不要**把关键信息只放在动画里。

如果站点有「减少动态效果」的无障碍诉求，可以显式关掉：

```css
@media (prefers-reduced-motion: reduce) {
  @view-transition {
    navigation: none;
  }
}
```

## 二、共享元素：让同一个东西「飞过去」

整页淡入淡出只是及格线。真正拉开体验差距的是共享元素：列表页的封面图放大成详情页的封面，站点头像从右上角滑到文章页顶部。做法是给两端对应的元素一个相同的 `view-transition-name`：

```css
/* 列表页和详情页都存在的站点头像 */
.site-logo {
  view-transition-name: site-logo;
}
```

浏览器会为每个命名元素生成一组伪元素，挂在一棵独立的伪元素树上，结构大致是：

```text
::view-transition
├─ ::view-transition-group(site-logo)     牌的定位与变形
│  ├─ ::view-transition-image-pair(site-logo)
│  │  ├─ ::view-transition-old(site-logo) 旧页面的快照
│  │  └─ ::view-transition-new(site-logo) 新页面的快照
└─ ::view-transition-group(root)          其余整页内容
```

据此可以单独控制某一组动画，比如给封面一个更长的时长：

```css
::view-transition-group(post-cover) {
  animation-duration: 360ms;
  animation-timing-function: cubic-bezier(0.2, 0, 0, 1);
}
```

有两个硬限制要记住：

1. **同一时刻，一个 `view-transition-name` 只能出现在一个元素上。** 同一页面里如果两个节点同名，这组匹配会被跳过。
2. 命名元素最好在两端都可见；只在一端存在时，浏览器只会做单边的淡入或淡出，而不是变形。

这带来一个常见需求：文章列表里每张卡片都有封面，但你不能给所有封面都起名 `post-cover`。解决办法是在点击瞬间只给被点中的那张赋名：

```js
// 列表页：点击时只给当前卡片赋名，其他卡片保持无名
document.addEventListener("click", (event) => {
  const link = event.target.closest("a.card");
  if (!link) return;
  const cover = link.querySelector(".cover");
  if (cover) cover.style.viewTransitionName = "post-cover";
});
```

详情页的封面则直接在样式里写死 `view-transition-name: post-cover`。这样只有被点中的卡片会「飞」成详情页封面，其余卡片正常淡出。

## 三、方向感知：前进和返回用不同的动画

默认整页淡入淡出没有方向感。列表进详情应该「向右推进」，点返回应该「向左退回」。跨文档转场里拿方向信息要靠两个事件：旧页面的 `pageswap` 和新页面的 `pagereveal`。后者更常用，因为新页面的 DOM 已经就绪，适合在动画开始前调整页面状态：

```js
window.addEventListener("pagereveal", (event) => {
  // 没有发生跨文档转场，或不是从站内某个页面跳来的，直接跳过
  if (!event.viewTransition) return;
  const from = navigation.activation?.from;
  if (!from) return;

  const fromUrl = new URL(from.url);
  const toUrl = new URL(navigation.activation.entry.url);

  // 路径变浅视为返回（如 /posts/foo/ -> /posts/），变深视为前进
  const isBack = toUrl.pathname.length < fromUrl.pathname.length;
  document.documentElement.dataset.nav = isBack ? "back" : "forward";
});
```

注意这段代码放在了 `pagereveal` 里、改动的是 `<html>` 的 `data-nav` 属性，而不是去操作 `::view-transition-*` 伪元素——伪元素只能靠样式表控制。对应的 CSS 用属性选择器切换两组关键帧：

```css
@keyframes slide-in-right {
  from { transform: translateX(24px); opacity: 0; }
}
@keyframes slide-out-left {
  to { transform: translateX(-24px); opacity: 0; }
}
@keyframes slide-in-left {
  from { transform: translateX(-24px); opacity: 0; }
}
@keyframes slide-out-right {
  to { transform: translateX(24px); opacity: 0; }
}

/* 自定义动画时要关掉默认的混合模式，否则透明度叠加会发灰 */
::view-transition-old(root),
::view-transition-new(root) {
  mix-blend-mode: normal;
  animation-duration: 240ms;
  animation-timing-function: cubic-bezier(0.2, 0, 0, 1);
}

html[data-nav="forward"]::view-transition-old(root) {
  animation-name: slide-out-left;
}
html[data-nav="forward"]::view-transition-new(root) {
  animation-name: slide-in-right;
}
html[data-nav="back"]::view-transition-old(root) {
  animation-name: slide-out-right;
}
html[data-nav="back"]::view-transition-new(root) {
  animation-name: slide-in-left;
}
```

这里有两个细节值得说明：

- 先写基础规则、再写方向规则，而不是依赖默认交叉淡入淡出。覆盖 `animation-name` 会一次性替换 UA 的默认动画，所以淡入淡出要自己补齐。
- 给 `::view-transition-old/new(root)` 设置 `mix-blend-mode: normal` 很重要。浏览器默认用 `plus-lighter` 做混合，配合位移和透明度会出现发白或发灰的观感。

## 四、几个上线前必须知道的坑

**1. 新页面首次渲染太慢，转场会被直接跳过。** 浏览器要等新文档完成首次渲染才能拍快照，这个等待有上限（Chromium 的实现约为数秒）。如果 stylesheet、同步脚本或服务端响应拖慢首屏，用户看到的就是一次普通硬跳转。所以做转场前先把渲染阻塞资源压下去，别指望动画掩盖性能问题。

**2. 别在 `pagereveal` 里做重活。** 这个事件触发时转场已经 pending，里面如果有同步的长任务，会推迟首帧，轻则掉帧，重则跳过转场。只做读 `location`、设 `dataset` 这类微任务，数据获取放 `pageshow` 或更早。

**3. 时长控制在 200~300 毫秒。** 跨文档转场天然带一点「等待感」，动画每多 100ms，用户会觉得链接变慢。共享元素的位移可以略长，整页切换不宜超过 300ms。

**4. 命名元素在两端尺寸差异过大时，变形会糊。** 浏览器对 `old` 和 `new` 快照做的是拉伸与交叉淡入淡出，封面图从 120×80 拉到 1200×800，中间过程会明显失真。常见做法是给容器加圆角、`object-fit: cover`，并给这一组单独配更短的交叉淡入时长；也可以直接接受「轻微模糊」的观感，视觉上反而更像镜头对焦。

**5. 调试要放慢动画。** 在 DevTools 的 Animations 面板里把 playback rate 调到 10%，或者临时把 `animation-duration` 改成 2s，才能看清是哪一个伪元素在动。排查「共享元素没生效」时，先检查两端计算样式里的 `view-transition-name` 是否一致且唯一。

## 小结

跨文档 View Transitions 的价值不在「炫」，而在于它把页面转场从框架能力还原成了平台能力：内容站、文档站、电商列表到详情，都可以在不改架构的前提下获得连贯的切换体验。我的建议是分三步落地：先用两行 CSS 开启整页淡入淡出，验证两个页面都声明、首屏够快；再给一到两个真正有意义的共享元素（头像、封面、标题）命名；最后加方向感知和 `prefers-reduced-motion` 兜底。至于那些每张卡片都要参与转场的复杂场景，现阶段仍要权衡收益——转场是锦上添花，首屏速度才是底线。
