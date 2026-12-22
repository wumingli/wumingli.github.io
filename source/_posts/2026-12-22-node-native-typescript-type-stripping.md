---
title: Node.js 原生跑 TypeScript：能剥掉什么，又会在哪里翻车
date: 2026-12-22 09:00
slug: node-native-typescript-type-stripping
category: front-article
tags: [前端, Nodejs, TypeScript]
description: 不用 tsx 也能 node app.ts：类型剥离的原理、三条硬边界（enum、扩展名、无类型检查）和可落地的 tsconfig 配法。
---

## 引言

在 Node 里直接跑 `.ts`，以前的标准答案是 `ts-node` 或 `tsx`：一个负责编译或转译，一个负责重写模块解析。从 Node 22.6 引入 `--experimental-strip-types` 之后，这条路有了官方版本；到我这台机器的 v22.23.4，`node app.ts` 已经开箱可用，`process.features.typescript` 返回的正是 `strip`。不用装任何依赖，也不用写 loader。

但有个前提必须先说清楚：这不是「Node 支持 TypeScript 了」，而是「Node 在交给 V8 之前把类型擦掉」。没有编译、没有类型检查，也不生成 `.d.ts`。把它当成 tsx 的轻量替代可以，把它当成 tsc 的替代会出事。下面所有结论都在 Node 22.23.4 上跑过，版本不同行为可能有差异。

## 一、它做的事情：删掉类型，不是转译

```ts
// hello.ts
interface User {
  id: number;
  name: string;
}

export function greet(user: User): string {
  return `hi, ${user.name} (#${user.id})`;
}

const u: User = { id: 1, name: 'wumingli' };
console.log(greet(u));
```

`node hello.ts` 输出 `hi, wumingli (#1)`——如果 `package.json` 里没写 `"type": "module"`，会多一条 `MODULE_TYPELESS_PACKAGE_JSON` 警告，提示它按 ESM 重新解析、有一次额外开销。想干净，就给 `package.json` 加上 `"type": "module"`。

擦除到底长什么样？Node 把这一步暴露成了公开 API `module.stripTypeScriptTypes`：

```js
const { stripTypeScriptTypes } = require('node:module');
const fs = require('node:fs');

const out = stripTypeScriptTypes(fs.readFileSync('hello.ts', 'utf8'));
console.log(out);
```

打印结果里，`interface User` 整段消失，参数和变量的类型标注变成空格，`export function greet(user      )         {` 还是那个函数。再到运行时层面验证一次：

```ts
const n: number = '42';
console.log(n + 1); // 421
```

类型标错了照样输出 `421`。因为剥离之后就是 `const n = '42'`，V8 根本不认识 `number` 这两个字。记住这句话：**运行时的一切正确性，都只来自剥离后剩下的 JS。**

## 二、三道会翻车的坎

### 1. 只能剥「可擦除语法」

不是所有 TS 语法都能被删干净。最容易撞上的是 `enum`：

```ts
enum Color { Red, Green }
console.log(Color.Green);
```

```
SyntaxError [ERR_UNSUPPORTED_TYPESCRIPT_SYNTAX]: TypeScript enum is not supported in strip-only mode
```

同一个错还会出现在这些地方，全部实测过：

- `namespace NS { export const v = 1 }` —— `TypeScript namespace declaration is not supported in strip-only mode`
- `const enum E { A = 1 }` —— 和 enum 同一条错误
- 构造函数参数属性 `constructor(public x: number)` —— 它等价于声明字段再加赋值，需要生成代码，同样被拒
- 装饰器 `@log class Svc {}` —— 直接 `SyntaxError: Invalid or unexpected token`，Node 22 的解析器不认
- `.tsx` 后缀 —— 会按 JSX 语法处理，纯 TS 的写法反而报 `SyntaxError: Missing initializer in const declaration`

原因是这些语法在运行时「有实体」：enum 要生成双向映射对象，namespace 要包一层作用域。它们不是标注，删掉就改变行为，剥离模式索性不接受。

两个绕法。单次执行加 `node --experimental-transform-types app.ts`，它退化成真正的转译，enum、namespace 都能跑（有 ExperimentalWarning，实测输出 `1`）。或者在 `module.stripTypeScriptTypes(code, { mode: 'transform' })` 里看它怎么把 enum 展开成一个自执行函数。

但我更推荐第三种：改代码。用 `as const` 对象加联合类型替掉 enum：

```ts
const Color = { Red: 0, Green: 1 } as const;
type Color = (typeof Color)[keyof typeof Color];

console.log(Color.Green); // 1
```

运行时是普通对象，类型上保留了字面量联合，剥离模式零障碍。

### 2. 相对导入必须写全扩展名

```ts
// app.ts
import { helper } from './lib';      // ✗
import { helper } from './lib.ts';   // ✓
```

写 `./lib` 会得到 `Cannot find module '/…/lib'`，因为没有扩展名的路径解析是打包器/tsx 帮你补的，剥离模式只是删类型，不管模块解析。这是 ESM 一贯的规矩：Node 从不猜扩展名，原来写 `./lib.js`，现在写 `./lib.ts`（`.mts`、`.cts` 同理，`node app.mts` 也能直接跑）。类型导入同理，`import type { Foo } from './types.ts'` 和 `import { type Foo }` 都实测可剥，只是路径一样要带后缀。

接下来的问题是：tsc 默认不许你在 import 里写 `.ts`。这就得靠 tsconfig 配合，见下一节。

### 3. 没有类型检查，CI 不能省 tsc

`node app.ts` 只保证语法能剥、运行不崩。类型错了它不报，上面 `n: number = '42'` 就是例子。所以类型检查必须作为独立环节存在：

```json
{
  "scripts": {
    "dev": "node --watch src/server.ts",
    "check": "tsc --noEmit"
  }
}
```

`--watch` 对 `.ts` 同样生效，实测能起、能重跑；`node --run dev` 比 `npm run` 少一层启动开销，Node 22 起自带。

## 三、工程落地：一份可用的 tsconfig

```json
{
  "compilerOptions": {
    "target": "es2023",
    "module": "nodenext",
    "moduleResolution": "nodenext",
    "strict": true,
    "noEmit": true,
    "erasableSyntaxOnly": true,
    "allowImportingTsExtensions": true,
    "verbatimModuleSyntax": true
  }
}
```

逐个说为什么要开：

- `erasableSyntaxOnly`（TS 5.8 起）：把所有「剥离模式跑不了」的语法在编辑器里就标红——enum、namespace、参数属性一次性被拦下。开了它，上面第一节那类运行时报错基本不会活到 `node` 启动。
- `allowImportingTsExtensions`：放行源码里的 `.ts` 后缀，前提是 `noEmit`（或只产声明文件）。
- `verbatimModuleSyntax`：强制类型导入写成 `import type`。好处是源码里一眼能分清算术意义上的导入和纯类型，也避免「导入了一个运行时根本不存在的东西」。
- 真要 `tsc` 出产物到 `dist/`：去掉 `noEmit`，加 TS 5.7 的 `rewriteRelativeImportExtensions: true`，编译时会把 `./lib.ts` 自动改写成 `./lib.js`。

dev 和 build 分开看：开发期直接用 `node --watch` 跑源码，构建期可以选择 `tsc` 编译，也可以交给打包器。什么时候仍然需要 tsx 或 esbuild？老项目里成套的 `enum`、装饰器（NestJS 那类）、路径别名 `@/`，剥离模式全都过不去，保留原来的工具链更省事。新项目或者脚本、CLI 这类小东西，原生剥离已经够用，至少省掉一个依赖和一层 loader。

顺带一个被低估的能力：`module.stripTypeScriptTypes` 让「顺手剥个类型」成了标准 API。做代码生成、写自定义 loader、要动态执行用户提交的 TS 片段时，以前得拉 esbuild 的 transform，现在几行标准库就能搞定。

## 小结

剥离模式的定位是：把「只跑 `.ts` 源码」从第三方工具变成运行时自带，代价是放弃一切需要生成运行时代码的语法。我的取舍是这样：

- 新项目开 `erasableSyntaxOnly`，不用 enum、不用参数属性，`as const` 对象替代；
- 老项目别硬迁，先在脚本、CLI、原型这些「没有历史包袱」的地方用上 `node app.ts`；
- 不管哪种，`tsc --noEmit` 都是唯一的类型真相来源，别省。
