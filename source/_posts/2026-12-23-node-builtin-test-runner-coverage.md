---
title: 不装 Jest 也能跑 CI：Node.js 内置测试运行器 + 覆盖率阈值 + mock 计时器实测
date: 2026-12-23 09:00
slug: node-builtin-test-runner-coverage
category: front-article
tags: [前端, nodejs, testing]
description: 用 Node 22 内置 test runner 跑测试、mock 计时器、卡覆盖率阈值、出 junit 报告，附本机实测输出与三个真实坑。
---

## 为什么重新看 `node --test`

上一篇写了 Node 22 能直接跑 TypeScript（类型剥离）。既然运行时已经能吞 `.ts`，那么「跑测试」这件事是不是也可以不再拉一整套 Jest/Vitest？对一个纯逻辑库、CLI 工具或 Node 服务来说，答案是越来越可以。

内置测试运行器的好处不是省几个 MB，而是**测试进程和线上进程是同一个 Node、同一套 ESM/CJS 解析、同一套定时器与 `fetch` 实现**，少了一层「测试环境里过、线上就挂」的转换栈。代价是它没有 DOM、没有组件树、快照和 HTML 覆盖率报告也还很弱。下面用一个 20 行的真实小模块，把能用的部分和会踩的坑一次性跑出来。

本文全部命令与输出均在 **Node v22.23.4 / macOS** 实测，代码可直接复制复现。

## 一、最小闭环：三个文件，一条命令

被测模块 `src.mjs`：

```js
export function clamp(n, min, max) {
  if (max < min) throw new RangeError('max < min');
  return Math.min(Math.max(n, min), max);
}

export async function retry(fn, { retries = 2, delay = 100, sleep = (ms) => new Promise(r => setTimeout(r, ms)) } = {}) {
  let err;
  for (let i = 0; i <= retries; i++) {
    try { return await fn(i); } catch (e) { err = e; if (i < retries) await sleep(delay); }
  }
  throw err;
}

export function debounce(fn, wait, timer = { setTimeout, clearTimeout }) {
  let t;
  return (...args) => {
    timer.clearTimeout(t);
    t = timer.setTimeout(() => fn(...args), wait);
  };
}
```

测试文件 `test/src.test.mjs`：

```js
import test, { mock } from 'node:test';
import assert from 'node:assert/strict';
import { clamp, retry, debounce } from '../src.mjs';

test('clamp 边界', () => {
  assert.equal(clamp(5, 0, 10), 5);
  assert.equal(clamp(-1, 0, 10), 0);
  assert.equal(clamp(99, 0, 10), 10);
  assert.throws(() => clamp(1, 5, 1), RangeError);
});

test('retry 在第三次成功', async () => {
  let calls = 0;
  const sleep = mock.fn(async () => {});
  const r = await retry(async () => { calls++; if (calls < 3) throw new Error('boom'); return 'ok'; }, { retries: 2, delay: 50, sleep });
  assert.equal(r, 'ok');
  assert.equal(calls, 3);
  assert.equal(sleep.mock.callCount(), 2);
});

test('debounce 只执行最后一次', () => {
  mock.timers.enable({ apis: ['setTimeout'] });
  try {
    const calls = [];
    const d = debounce((x) => calls.push(x), 200);
    d('a'); d('b');
    mock.timers.tick(199);
    assert.deepEqual(calls, []);
    d('c');
    mock.timers.tick(200);
    assert.deepEqual(calls, ['c']);
  } finally { mock.timers.reset(); }
});
```

```bash
node --test
# # tests 3
# # pass 3
# # fail 0
```

不用 `package.json` 里的 `test` 脚本，也不用任何 devDependency。默认发现规则涵盖 `**/*.test.{js,mjs,cjs}`、`**/test/**`、`**/__tests__/**`；也可以显式传 glob，`node --test "test/**/*.test.mjs"` 实测同样是 3 个通过。

执行模型值得记一笔：**单个文件内的用例顺序执行，不同文件之间并行**（默认每个文件一个子进程）。并行度默认取机器的可用核心数，本机 `os.availableParallelism()` 返回 8，可用 `--test-concurrency=4` 压住，避免 CI 小机器上内存打满。

## 二、断言与 mock：`node:test` 自带的够用吗

**断言**用 `node:assert/strict`：`equal` / `deepEqual` / `throws` 都在，且 `strict` 模式下 `==` 与 `===` 不再混用，少一类低级错误。

**子测试**用 `t.test`，可以把一组相关断言收进同一个父用例，失败时定位更细：

```js
test('clamp 参数校验', async (t) => {
  await t.test('正常区间', () => assert.equal(clamp(3, 1, 5), 3));
  await t.test('上下界相等', () => assert.equal(clamp(9, 4, 4), 4));
});
```

加上一个 `mock.method` 用例（见下），总数变成 `tests 7 / pass 7`。

**函数 mock** 直接用 `mock.fn`：`retry` 那个用例里给它注入了一个假的 `sleep`，断言的是一次重试流程里「睡」了 2 次而不是真的等待，测试从 100ms 变成 0.4ms（输出里 `duration_ms: 0.466917`）。

**时间 mock** 用 `mock.timers` 控制 `setTimeout`，这一点比 Jest 的假定时器更简洁：

```js
test('mock.method 替换对象方法', () => {
  const store = { save() { throw new Error('不应执行'); } };
  const m = mock.method(store, 'save', (x) => `saved:${x}`);
  store.save('a'); store.save('b');
  assert.equal(m.mock.callCount(), 2);
  assert.deepEqual(store.save.mock.calls[0].arguments, ['a']);
  m.mock.restore();
  assert.throws(() => store.save('c'), /不应执行/);
});
```

两个容易忘的细节：`mock.timers.enable({ apis: ['setTimeout'] })` 只接管列出的 API，用到 `Date.now()` 要额外加 `'Date'`；`mock.timers.reset()` 一定要放 `try/finally`，否则一个用例失败会污染同文件后面的用例。`m.mock.restore()` 同理，不还原就会把桩方法泄漏到后续测试。

## 三、覆盖率：真正的坑是「统计了谁」

```bash
node --test --experimental-test-coverage
```

在本机的工作目录里第一次跑，报告让我愣了一下：`all files | 40.47 | 55.07 | 38.71`，表里还列出一堆压根不属于项目的 `.cjs` 文件——因为进程启动时被预加载、被 require 的模块都会被 V8 计入覆盖。**覆盖率默认统计的是整个进程加载过的所有 JS，而不只是你的源码。**

两个修法，实测都有效：

1. 白名单：`--test-coverage-include='src.mjs'` → `all files` 只剩被测模块，输出 `95.00 / 90.91 / 83.33`，未覆盖行号直接标出 `11`。
2. 黑名单：`--test-coverage-exclude='**/test/**'` 或 `--test-coverage-exclude='**/*.cjs'`，实测排掉测试文件和预加载脚本后 `all files` 升到 `98.11`，剩下的差距来自测试文件自身。

有个反直觉的点：`--test-coverage-exclude` **不支持 `!` 取反语义**，写 `--test-coverage-exclude='!**'` 不会变成「只统计全部」，输出与不传时一模一样。所以想精确圈定范围，就用 `include` 白名单，别指望用排除表达式做反向选择。

**卡阈值**才是接入 CI 的关键：

```bash
node --test --experimental-test-coverage --test-coverage-include='src.mjs' --test-coverage-lines=100
# # pass 3
# # fail 0
# # Error: 95.00% line coverage does not meet threshold of 100%.
# 退出码 = 1
```

注意测试本身是「全绿」的，但进程仍以 1 退出，CI 就会红——这正是我们想要的闸门。对应的还有 `--test-coverage-branches`、`--test-coverage-functions`，选项名不用带 `experimental`。实践建议：第一次接 CI 先把 `lines` 门槛设成当前值（比如 80）再逐步往上加；分支覆盖在 Node 侧口径会比 Istanbul 松一点，别一上来就卡 90。

## 四、接 CI：reporter、分片与按名过滤

**reporter**：`--test-reporter=spec` 是默认的人读格式；要喂给 Jenkins/GitLab 就上 junit：

```bash
node --test --test-reporter=junit --test-reporter-destination=junit.xml
```

实测生成的 XML 形如 `<testcase name="clamp 边界" time="0.000567" classname="test"/>`，末尾还把 `tests/suites/pass/fail` 以注释形式写入。`--test-reporter-destination` 可以写多次，一个 reporter 对 stdout、另一个写文件。

**分片**：`--test-shard=1/2` 与 `--test-shard=2/2`。实测坑点在于**分片粒度是文件**：我这个项目只有一个测试文件，结果 `1/2` 跑了全部 3 个用例，`2/2` 跑了 `tests 0`。想让 CI 四个节点真正并行，前提是把测试拆成足够多的文件，而不是靠 shard 参数硬切用例。

**按名过滤**：`--test-name-pattern="clamp"` 只跑名字命中的 1 个用例；配合 `test.only` 与 `--test-only` 可以本地只跑改动相关的那几条。提醒一句：过滤之后覆盖率只剩被跑到的部分，门槛会直接崩，CI 流水线里别把过滤和阈值检查串在一条命令上。

## 五、边界：什么时候老实上 Vitest

内置 runner 能覆盖的是「Node 环境里的纯逻辑」——工具库、数据管道、SDK、CLI、BFF 服务、定时任务。它明确不擅长这些：

- **没有 DOM**：组件渲染、事件、样式断言得自己接 jsdom/happy-dom，接完零依赖的优势也基本没了；
- **快照要手工养**：`t.assert.snapshot()` 确实可用，但首次得跑 `node --test --test-update-snapshots` 生成同名 `.snapshot` 文件（实测生成 `exports[\`snap2 1\`] = \`"hello"\``），之后才靠比对通过；没有自定义 serializer 和 inline snapshot，复杂对象得先自己序列化 stabilize；
- **转换链缺失**：`paths` 别名、Vite 插件、SFC/JSX 编译，要么交给原生 TS 剥离，要么补 flag；
- **模块 mock 仍需显式开关**：`--experimental-test-module-mocks` 至今还挂着 experimental 前缀；
- **覆盖率产物单一**：只有终端文本表，没有 HTML / lcov 报表，团队想看行级高亮还得另配。

所以比较务实的切法是「按层选工具」：纯函数与 Node 侧逻辑用 `node --test`，把 CI 镜像和依赖树瘦下来；组件层与端到端仍交给 Vitest/Playwright，别为了统一而把简单的东西搞重。

## 小结

一行命令 + 一个 `test` 目录就能跑起来的测试栈，最大的价值是让「给小模块补测试」的心理成本降到几乎为零。如果今天就要接进 CI，可以直接用这条：

```bash
node --test --experimental-test-coverage \
  --test-coverage-include='src/**' \
  --test-coverage-lines=80 \
  --test-reporter=junit --test-reporter-destination=junit.xml
```

记住三个实测结论：覆盖率必须用 `include/exclude` 圈范围，否则统计的是整个进程；阈值不达标会让「测试全绿」的命令返回退出码 1；分片按文件切，不是按用例切。

参考：Node.js 官方文档 Test runner（<https://nodejs.org/api/test.html>）。
