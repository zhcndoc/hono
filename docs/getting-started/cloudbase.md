# 腾讯云 CloudBase

[腾讯云 CloudBase](https://docs.cloudbase.net/en/) 是腾讯云的无服务器后端平台。[HTTP 云函数](https://docs.cloudbase.net/en/cloud-function/develop/how-to-writing-functions-code)以普通 Node.js 进程运行。应用监听 `9000` 端口，CloudBase 通过 [`scf_bootstrap`](https://docs.cloudbase.net/en/cloud-function/develop/scf-bootstrap) 启动它。[`@hono/node-server`](https://github.com/honojs/node-server) 可直接使用，无需额外的 Hono 适配器。

## 1. 配置项目 {#_1-setup}

使用“create-hono”命令创建项目，选择 `nodejs`。

::: code-group

```sh [npm]
npm create hono@latest my-app
cd my-app
npm i
```

```sh [yarn]
yarn create hono my-app
cd my-app
yarn
```

```sh [pnpm]
pnpm create hono my-app
cd my-app
pnpm i
```

```sh [bun]
bun create hono@latest my-app
cd my-app
bun i
```

:::

## 2. Hello World

编辑 `src/index.ts`。CloudBase HTTP 云函数必须监听 `9000` 端口。

```ts
import { serve } from '@hono/node-server'
import { Hono } from 'hono'

const app = new Hono()

app.get('/', (c) => c.text('Hello CloudBase!'))

serve({
  fetch: app.fetch,
  port: 9000,
})
```

## 3. 运行 {#_3-run}

```sh
npm run dev
```

然后访问 `http://localhost:9000`。

## 4. 启动脚本 {#_4-bootstrap}

在项目根目录创建 `scf_bootstrap`（无扩展名），并赋予执行权限：

```sh
#!/bin/bash
/var/lang/node20/bin/node dist/index.js
```

```sh
chmod +x scf_bootstrap
```

使用 LF 换行符。Node 路径须与函数运行时对应，Node.js 20.19 使用 `/var/lang/node20/bin/node`。

## 5. 部署 {#_5-deploy}

构建应用，然后用 [CloudBase CLI](https://docs.cloudbase.net/en/cli-v1/functions/deploy) 部署 HTTP 函数（Node.js 20.19）：

```sh
npm run build
tcb fn deploy <function-name> --httpFn
```

若需通过控制台上传 zip，参阅 [Node.js HTTP 云函数快速入门](https://docs.cloudbase.net/en/cloud-function/quickstart/httpfunc/nodejs)。
