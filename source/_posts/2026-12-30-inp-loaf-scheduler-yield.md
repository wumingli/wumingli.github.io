---
title: INP 慢在哪里：用 Long Animation Frames 定位到函数，再用 scheduler.yield 把长任务切开
date: 2026-12-30 09:00
slug: inp-loaf-scheduler-yield
category: front-article
tags: [前端, performance, web-vitals, inp]
description: LoAF 给出脚本级归因与 blockingDuration，scheduler.yield 解决让出主线程后「掉队尾」的问题，附本机实测。
---

## 引言

INP（Interaction to Next Paint）只看一件事：用户点下去到下一帧画出来，花了多久。良好的门槛是 200ms，超过 500ms 就算差。排查时它会被拆成三段——输入延迟（之前已有任务在占主线程）、处理时长（事件回调本身）、呈现延迟（回调跑完到渲染完成）。

问题恰恰在这里：Lighthouse 跑一趟只能复现少数交互，真实用户的「慢点击」多数时候发生在现场。现场数据要落到「哪个文件的哪个函数」，靠的是 **Long Animation Frames API（LoAF）**；定位到之后要动手切，靠的是 **`scheduler.yield()`**。这篇文章把两件事连起来讲，代码都在 Node v22.23.4 上做过可复现的验证。

## 一、Long Tasks 的三个盲区

Long Tasks API（`longtask`）是第一代方案，判断标准是**单个任务 ≥ 50ms**。在 LoAF 出现之前（LoAF 从 Chrome 116 起源试用、Chrome 123 正式发布），它一直是主力，但有三个硬伤：

1. **小于 50ms 的任务不被看见。** 一帧里塞进 5 个 30ms 的任务，总时长 150ms、用户已经明显等待，但每个任务都低于门槛，报表一片干净。
2. **没有脚本归因。** 它告诉你「这里有个长任务」，不会告诉你是 `index-ffde4443.js` 里的 `myClickHandler`。
3. **渲染不算在内。** 渲染发生在单独的任务里，而「交互的总工作量」本应包含它。只看任务，会把最贵的那段漏掉。

LoAF 的解法是把度量单位从「任务」换成「帧」：从需要渲染的那个任务开始，到渲染完成（或判定无事可做）为止，整体超过 50ms 就算一个长动画帧。渲染被自然折进同一帧里，账面才对得上。

## 二、LoAF 的字段与时间轴

一个 `long-animation-frame` 条目最值得看的字段：

| 字段 | 含义 |
| --- | --- |
| `duration` | 整帧时长（从任务开始到渲染结束） |
| `blockingDuration` | 这帧里真正阻塞输入/高优先级任务的时长，**INP 第一关注** |
| `renderStart` | 渲染周期开始（rAF 回调、样式布局、Resize/IntersectionObserver 回调） |
| `styleAndLayoutStart` | 样式计算 + 布局开始 |
| `firstUIEventTimestamp` | 这帧里处理的第一个用户输入时间，为 0 表示没有交互 |
| `scripts[]` | 时长 > 5ms 的脚本归因，含 `sourceURL`、`sourceFunctionName`、`sourceCharPosition`、`invoker`、`invokerType`、`pauseDuration`、`forcedStyleAndLayoutDuration` |

几个组合能直接算出瓶颈在哪一段：

| 想知道 | 计算 |
| --- | --- |
| 脚本工作时长 | `renderStart ? renderStart - startTime : duration` |
| 渲染总时长 | `renderStart ? (startTime + duration) - renderStart : 0` |
| 样式布局前 | `styleAndLayoutStart ? styleAndLayoutStart - renderStart : 0` |
| 样式与布局 | `styleAndLayoutStart ? (startTime + duration) - styleAndLayoutStart : 0` |

`blockingDuration` 的口径容易被误解，它的算法是：**把超过 50ms 的每个任务减去 50ms 后求和，再把渲染时长并入最长的那一个任务**。Chrome 文档里的例子是 55ms、65ms 两个任务加 20ms 渲染，结果 `(55-50) + (65+20-50) = 40`。我把它写成函数，在 Node 里跑了一遍官方例子：

```js
function blockingDuration(scripts, renderDur = 0) {
  const list = scripts.map((s) => ({ dur: s.duration }));
  if (renderDur > 0 && list.length) {
    const maxIdx = list.reduce((m, s, i) => (s.dur > list[m].dur ? i : m), 0);
    list[maxIdx].dur += renderDur;
  }
  return list.reduce((sum, s) => sum + Math.max(0, s.dur - 50), 0);
}

blockingDuration([{ duration: 55 }, { duration: 65 }], 20);      // 40，与文档一致
blockingDuration([{ duration: 40 }, { duration: 40 }, { duration: 40 }], 0); // 0
```

第二个断言更值得记住：三个 40ms 的小任务合计 120ms，`blockingDuration` 是 0——LoAF 能看见这帧（`duration` 超了），但**不会把它算进 INP 的阻塞**。所以筛选线上问题时，`duration` 高而 `blockingDuration` 低的帧，属于「流畅度」问题而不是「响应」问题，修法完全不同（前者要减总工作量，后者才靠切任务）。

## 三、从条目到「哪个函数」

线上收集时不需要每条都上报。下面这段挂在页面里，只统计**真的有交互**的帧，按「函数 + 位置」聚合，页面切走时用 `sendBeacon` 一次发出去：

```js
const heavies = new Map();

const observer = new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    if (!entry.firstUIEventTimestamp) continue; // 没交互的帧不归 INP 管
    for (const s of entry.scripts) {
      const key = `${s.sourceFunctionName || '(anonymous)'} @ ${s.sourceURL}:${s.sourceCharPosition}`;
      const acc = heavies.get(key) ?? { total: 0, blocking: 0, count: 0 };
      acc.total += s.duration;
      acc.blocking += Math.max(0, s.duration - 50);
      acc.count += 1;
      heavies.set(key, acc);
    }
  }
});

if (PerformanceObserver.supportedEntryTypes.includes('long-animation-frame')) {
  observer.observe({ type: 'long-animation-frame', buffered: true });
}

document.addEventListener('visibilitychange', () => {
  if (document.visibilityState !== 'hidden' || !heavies.size) return;
  const top = [...heavies].sort((a, b) => b[1].blocking - a[1].blocking).slice(0, 10);
  navigator.sendBeacon('/rum/inp', JSON.stringify(top));
});
```

用之前心里要有三条边界：

- **归因有范围。** 只覆盖主线程上的脚本（含同源 iframe）。跨域 iframe、Web Worker、Service Worker、扩展代码即使拖慢了帧，也不会有脚本归因。
- **函数名是最外层。** 事件回调调了顶层函数、顶层函数再调慢子函数，报的是**顶层函数**的名字。这是规范为了性能刻意做的取舍，别指望拿到完整调用栈。
- **缓冲只有 200 条。** 用 `PerformanceObserver` 而不是 `performance.getEntriesByType('long-animation-frame')`，后者会丢条目。

还有一点常被忽略：`scripts[].forcedStyleAndLayoutDuration` 很大，说明回调里存在**强制同步布局**（改完 DOM 立刻读 `offsetWidth`/`getBoundingClientRect`）——这是「写了又读」的典型，靠读前批量写就能消掉，跟切任务无关。

## 四、修：`scheduler.yield()` 与分片实测

定位到纯 CPU 的大循环后，第一时间想到的是 `setTimeout(fn, 0)` 切分。`scheduler.yield()` 的不同在于优先级：`setTimeout` 把续体丢回宏任务队尾，中间可以被别的同优先级任务甚至渲染反复插队；`yield()` 让出之后，续体按原优先级重新排队（默认 `user-visible`，也可从外层 `postTask` 继承），**让权不让位**。

带 50ms 预算的分片写法，加兜底和取消检查：

```js
function yieldToMain() {
  if (globalThis.scheduler && typeof scheduler.yield === 'function') return scheduler.yield();
  return new Promise((resolve) => setTimeout(resolve, 0));
}

async function filterRows(rows, predicate, { isCancelled = () => false, onProgress } = {}) {
  const out = [];
  let deadline = performance.now() + 50;
  for (let i = 0; i < rows.length; i++) {
    if (predicate(rows[i])) out.push(rows[i]);
    if (performance.now() >= deadline) {
      onProgress?.(i + 1, rows.length);   // 先写进度，再让出
      await yieldToMain();
      if (isCancelled()) throw new DOMException('filterRows aborted', 'AbortError');
      deadline = performance.now() + 50;  // 重新起算 50ms 预算
    }
  }
  return out;
}
```

本地用 70 万条模拟数据实测（Node v22.23.4，无 `scheduler`，走 `setTimeout(0)` 兜底）：

- 同步 `rows.filter(predicate)`：**250.6ms 一次性阻塞**；
- 分片版：**5 次让出**，每片约 13 万条（≈50ms），总耗时 **277.5ms**，结果完全一致；
- 在第一次 `onProgress` 里 `abort()`：正确抛出 `AbortError`。

多出来的 27ms 是调度开销——这就是切分的代价。换来的东西是：那 250ms 不再是一整块黑洞，用户中途的点击最坏只需等一个 ≤50ms 的片。

几个工程细节：

- **先写进度再 yield。** 先 `await yieldToMain()` 再改 loading 状态，等于让浏览器在没东西可画的空帧上空等一次，白白多加十几毫秒。
- **取消检查必须放在 yield 之后。** 让出期间用户可能又点了筛选按钮，续跑前要确认自己是不是已经被新一次请求作废。
- **别每项都 yield。** 每次让出都有调度和可能的重渲染开销；预算式切分（50ms 一片）比逐项切稳得多。
- **浏览器支持要兜底。** Chromium 系、Edge 早已可用，Firefox 在 2025 年下半年跟上，Safari 至今未实现，还没进 Baseline。`yieldToMain` 里的特性检测是必需的，polyfill 也模拟不了优先级继承那一层。

## 五、几句克制的话

切任务能压 `blockingDuration`，**压不了 `duration`**。如果 LoAF 显示时间大头在 `styleAndLayoutStart` 之后，那是样式选择器或布局本身贵，切不出一分钱——这种情况只能减工作量：删第三方脚本、简化选择器、给列表上 `content-visibility: auto`。

另外，切分之后总时长往往不降反升（多出调度与渲染），所以别用一个记录「总耗时」的埋点做验收，盯 `blockingDuration` 和 INP 的 P75 才对。

## 小结

一条完整的闭环：`long-animation-frame` 条目 → 看 `firstUIEventTimestamp` 有没有交互 → 用 `blockingDuration` 区分「响应慢」还是「帧慢」→ 在 `scripts[]` 里按 `sourceURL + sourceFunctionName` 聚合 → 对纯 CPU 的长循环用 `scheduler.yield()` 按 50ms 预算切片，配上兜底与取消检查。工具链不复杂，难的是别只用 Long Tasks 那一张旧地图——它看不见的东西，恰好是用户抱怨最多的那些。
