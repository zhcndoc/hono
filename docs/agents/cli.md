# Hono CLI

Hono CLI（`hono`）是为编程智能体设计的 Hono 命令行工具。它直接加载 Hono 应用，智能体无需启动服务器就能检查和测试应用。命令默认输出 JSON。手动查看输出时，可为 `routes`、`request`、`benchmark` 和 `ssg` 传入 `--plain`。

## 快速开始 {#quick-start}

在你的 Hono 项目中运行：

```sh
npx @hono/cli agent-init
```

此命令会将 `@hono/cli` 加入项目，并把用法写入 `AGENTS.md`。之后，编程智能体会用 Hono CLI 验证自己的修改，无需启动服务器。参阅[`agent-init`](#agent-init)。

可以自行试用：

```sh
npx hono request /
```

## 安装 {#installation}

如果只需要此命令，可将其安装到项目中。编程智能体会在 `package.json` 中找到它。

```sh
npm install -D @hono/cli
```

也可以全局安装：

```sh
npm install -g @hono/cli
```

## 输出 {#output}

命令将 JSON 输出到标准输出。`snapshot` 则输出用于批处理的 JSONL。

- 成功：`{ "ok": true, "data": ... }`，退出码为 0
- 失败：`{ "ok": false, "error": { "code", "message", "suggestions", "docs" } }`，退出码为 1

失败时，`error.suggestions` 提供下一步建议，`error.docs` 指向本站的一页文档。日志输出到标准错误。

`hono --help` 开头有一段给编程智能体的说明，`hono <command> --help` 提供各命令的示例和说明。智能体据此即可使用 CLI。

## 命令 {#commands}

| 命令 | 用途 |
| ---------------------------- | ------------------------------------------------------ |
| `hono routes [file]` | 显示 Hono 应用的路由 |
| `hono request [path] [file]` | 使用 `app.request()` 向应用发送请求 |
| `hono batch <source> [file]` | 使用 `app.request()` 运行来自 JSONL 的多个请求 |
| `hono browse <path> [file]` | 加载页面、运行其 JavaScript，并执行填充和点击操作 |
| `hono snapshot [file]` | 将当前行为输出为用于批处理的 JSONL |
| `hono diff` | 显示未提交的更改对应用的影响 |
| `hono benchmark [file]` | 测量 Hono 应用的性能 |
| `hono ssg [file]` | 根据 Hono 应用生成静态文件 |
| `hono init` | 在当前目录添加 Hono 应用 |
| `hono agent-init` | 告知项目中的编程智能体使用 Hono CLI |

`file` 是应用入口文件的路径。省略时，会查找 `src/index.ts`、`src/index.tsx`、`src/index.js` 或 `src/index.jsx`。支持 TypeScript 和 JSX。

### routes

显示 Hono 应用的所有路由，效果与 [`showRoutes()`](/docs/helpers/dev#showroutes) 类似。路由从实际的应用实例解析，因此会展开已挂载的子应用和 `basePath`。

```sh
hono routes
hono routes --verbose src/app.ts
```

- `--verbose`：包含中间件
- `--plain`：输出便于阅读的文本，省略 JSON
- `-e, --external <package>`：将包标记为外部依赖（可多次使用）

```json
{
  "ok": true,
  "data": {
    "router": "SmartRouter + RegExpRouter",
    "routes": [
      {
        "method": "GET",
        "path": "/",
        "name": "[handler]",
        "isMiddleware": false
      },
      {
        "method": "POST",
        "path": "/posts",
        "name": "[handler]",
        "isMiddleware": false
      }
    ]
  }
}
```

### request

通过 `app.request()` 向应用发送请求，无需服务器。`path` 默认为 `/`。

```sh
hono request /
hono request /users/123
hono request /api/users -X POST -d '{"name":"Alice"}'
hono request /todos -X POST -d 'title=milk'
hono request /api/protected -H 'Authorization: Bearer token'
cat payload.json | hono request /api/users -X POST -d @-
hono request /api/users/123 --trace
hono request / --runtime bun
```

- `-X, --method <method>`：HTTP 方法（默认为 `GET`）
- `-d, --data <data>`：请求体（`@file` 从文件读取，`@-` 从标准输入读取）。JSON 对象或数组以 JSON 发送，其他值按表单发送，除非用 `-H` 设置了 `Content-Type`
- `-H, --header <header>`：自定义请求头（可多次使用）
- `--trace`：在输出中列出匹配的路由
- `--runtime <runtime>`：在 `node`（默认）、`bun`、`deno`、`workerd` 或 `vite` 上运行该应用
- `--compact`：单行 JSON，省略响应头
- `--no-bindings`：跳过加载本地 Cloudflare 绑定
- `-w, --watch`：监听变化并重新发送请求
- `-o, --output <file>`：将响应体写入文件
- `--plain`：像 curl 一样输出原始响应体（`-i` 添加状态和响应头，`-I` 只显示状态和响应头）

JSON 响应体会作为对象嵌入：

```json
{
  "ok": true,
  "data": {
    "status": 200,
    "headers": { "content-type": "application/json" },
    "body": { "message": "Hello World" }
  }
}
```

使用 `--trace` 时，输出包含 `matchedRoutes`，展示匹配的中间件和处理程序以及响应由谁生成。收到 404 时，输出会提示运行此选项。

也可以用 `-` 作为文件参数，从标准输入传入应用代码。`app` 已预定义并导出：

```sh
echo 'app.get("/hello", (c) => c.json({ ok: true }))' | hono request /hello -
```

#### Cloudflare 绑定 {#cloudflare-bindings}

如果项目具有 Wrangler 配置，在 Node.js 上运行时，`c.env` 会自动包含实际的本地绑定（KV、D1、R2、变量）。适用于 `request`、`batch`、`snapshot` 和 `ssg`。可通过 `--no-bindings` 跳过。项目需安装 [wrangler](https://developers.cloudflare.com/workers/wrangler/)。

`--runtime workerd` 会按 Wrangler 配置在 workerd 中运行整个应用。开销更大，但提供完整的运行时。入口取 Wrangler 配置中的 `main`，因此无需传入文件参数。

#### Vite

对于由 Vite 插件构建的应用，`--runtime vite` 会经由项目的 Vite 开发服务器发送请求。应用由 Vite 配置提供，因此无需传入文件参数。项目同时有 `cloudflare.config.ts` 和 Vite 配置时默认使用此模式，此时 `c.env` 包含绑定。项目没有 `src/index.ts` 时也默认使用此模式。适用于 `request`、`batch` 和 `snapshot`。传入文件参数、`--no-bindings`、`--trace` 或 `--watch` 会改用 Node.js 运行应用。

### batch

一次调用按顺序对同一个应用实例运行 JSONL 中的多个请求，各步骤共用内存状态。

```sh
hono batch - <<'JSONL'
{"path":"/users","expect":{"status":200}}
{"method":"POST","path":"/users","body":{"name":"Momo"},"expect":{"status":201,"body":{"name":"Momo"}},"save":{"id":".id"}}
{"path":"/users/{{id}}","expect":{"status":200}}
{"method":"DELETE","path":"/users/{{id}}","expect":{"status":204}}
JSONL
```

每行一个 JSON 对象，可包含 `method`、`path`、`body`、`headers`、`expect` 和 `save`。

- `expect` 声明验收条件。`status` 必须完全匹配。`body` 会进行深度部分匹配：已声明的字段必须匹配，响应中的其他字段会被忽略。
- `save` 按点分路径保存响应体中的值，后续步骤可通过 `{{id}}` 引用它。
- 字符串 `body` 以表单发送，内容为 JSON 对象或数组时以 JSON 发送；`headers` 可覆盖内容类型。对象类型的 `body` 以 JSON 发送。
- Cookie 像在浏览器中一样在步骤间传递。某一步登录并设置 cookie 后，后续步骤将处于登录状态。该步骤显式提供 `cookie` 请求头时，以其为准。
- 未声明 `expect` 的步骤收到 2xx 或 3xx 时通过，收到 4xx 或 5xx 时失败。如果预期收到 4xx，请通过 `expect.status` 声明。
- 失败步骤会包含 `diff`，每个不匹配项占一行。

输出包含各步骤的实际 `status`、`body`、是否通过（`pass`）及 `summary`。重复运行，直至 `failed` 为 0。

- `-H, --header <header>`：所有步骤共享的请求头
- `--compact`：仅输出失败步骤和摘要
- `--runtime <runtime>`：`node`（默认）、`workerd` 或 `vite`
- `--no-bindings`：跳过加载本地 Cloudflare 绑定

### snapshot

将应用的当前行为以批处理可用的 JSONL 输出到标准输出，无需写入文件。

```sh
hono snapshot
hono snapshot --status-only src/app.ts
```

命令会执行无参数的 GET 路由，并把实际状态和响应体记录为 `expect`。对于带参数的 GET 路由，如果应用已经在链接或以该参数命名的 JSON 字段中给出了路径，也会执行。其他带参数的路由和非 GET 路由会直接输出，需手动补充 `expect`。另有一条探测记录保存未匹配任何路由的响应。

与 `routes` 不同，此命令会发送实际请求，因此会运行中间件。

在重构前捕获行为，然后用 `hono batch` 重跑所得记录，直至 `failed` 为 0。

- `--status-only`：仅捕获状态码，省略响应体
- `--runtime <runtime>`：`node`（默认）、`workerd` 或 `vite`
- `--no-bindings`：跳过加载本地 Cloudflare 绑定

### diff

显示未提交的更改对应用的影响。分别按最近一次提交和当前代码运行应用，再对比两边的响应。无需提前捕获。

```sh
hono diff
hono diff --base main
```

- `--base <ref>`：用于对比的提交引用（默认 `HEAD`）

命令会在两边都运行 `hono snapshot` 涵盖的 GET 路由并探测 404 响应。`changed` 列出响应不同的请求，并显示状态和响应体的差异。新增或消失的路由列在 `added` 和 `removed`。其他带参数的路由及非 GET 路由不会运行，可用 `hono batch` 检查。

两边分别在临时 Git 工作树中运行，并使用全新的本地数据，测试时写入的数据不计入。两边共享 `node_modules`，且会复制 `.dev.vars`。重构后 `changed` 为空，表示 GET 路由的响应与之前一致。

```json
{
  "ok": true,
  "data": {
    "base": "HEAD",
    "compared": 6,
    "changed": [
      { "route": "GET /api/posts", "status": "200 -> 401" }
    ],
    "added": ["POST /login"],
    "removed": []
  }
}
```

### benchmark

测量 Hono 应用性能。这是一项针对路由和处理程序的微基准测试，直接调用 `app.request()`，不经过 HTTP 协议栈或网络。每次运行都使用一个新进程，便于比较结果。

```sh
hono benchmark
hono benchmark -P /users
hono benchmark -P /users -X POST -d '{"name":"Alice"}' -H 'Content-Type: application/json'
hono benchmark --hono 4.12.3 --hono 4.13.0
hono benchmark --hono ../hono
```

- `-P, --path <path>`：仅对该路径进行基准测试（可多次使用）
- `-X`、`-d`、`-H`：指定 `-P` 路径的请求方法、请求体和请求头
- `--duration <ms>`：每条路由测量的时长（默认 `500`）
- `--warmup <count>`：测量前发出的请求数（默认 `30`）
- `--hono <version-or-path>`：使用另一版本 Hono 为同一应用进行基准测试，可指定 npm 版本或本地检出路径

几个百分点的差异可能来自噪声。比较时请多跑几次，确认差异能重复出现。

### ssg

从 Hono 应用生成静态文件，效果与 [SSG 助手](/docs/helpers/ssg)类似。

```sh
hono ssg
hono ssg -o dist/static src/app.ts
hono ssg --exclude '/api/*'
```

- `-o, --outdir <dir>`：输出目录（默认 `static`）
- `--include <path>` / `--exclude <path>`：按路径选择路由。`*` 可匹配任意内容
- `--no-bindings`：跳过加载本地 Cloudflare 绑定

响应状态非 200 的页面不会写入，并会连同状态列在 `skipped` 中，可用 `hono request <path>` 检查。

```json
{
  "ok": true,
  "data": {
    "output": "static",
    "files": ["static/index.html", "static/about.html"],
    "skipped": [{ "path": "/counter", "status": 500 }]
  }
}
```

### init

使用 [create-hono](/docs/guides/create-hono) 模板在当前目录添加 Hono 应用。用于已有项目中无法运行 `npm create hono` 的情况。

```sh
npm install -D @hono/cli
npx hono init --template cloudflare-workers --install
npx hono request /
```

- `-t, --template <template>`：选择模板，可选 `aws-lambda`、`bun`、`cloudflare-workers`、`deno`、`fastly`、`lambda-edge`、`netlify`、`nextjs`、`nodejs`、`vercel` 或 `x-basic`
- `-i, --install`：使用锁文件对应的包管理器，或启动 `hono` 时使用的包管理器，安装依赖

未传入 `--template` 时，根据目录中的文件选择模板：`wrangler.jsonc` 或 `cloudflare.config.ts` 对应 `cloudflare-workers`，`deno.json` 对应 `deno`，`bun.lock` 对应 `bun`，依此类推。没有线索时，终端会显示选择列表。没有终端时，错误信息会列出可用模板。

已存在的文件不会被覆盖，并会列在 `skipped` 中。`package.json` 会合并，已有值优先，但 `type` 会由模板设为 `module`。若已存在 Wrangler 配置，模板不会添加 `cloudflare.config.ts`，反之亦然。未使用 `--install` 时，请接着运行包管理器。

```json
{
  "ok": true,
  "data": {
    "template": "cloudflare-workers",
    "detectedFrom": "wrangler.jsonc",
    "written": ["src/index.ts"],
    "skipped": ["wrangler.jsonc"]
  }
}
```

### agent-init

告知当前项目中的编程智能体使用 Hono CLI 检查更改。适用于未通过 `npm create hono` 创建的项目。

```sh
npx @hono/cli agent-init
```

- `--no-install`：不将 `@hono/cli` 加入 `devDependencies`

命令会把“Hono CLI”区块写入 `AGENTS.md`，如果仅有 `CLAUDE.md`，则写入后者。它还会使用锁文件对应的包管理器将 `@hono/cli` 加入 `devDependencies`。再次运行会就地替换该区块。

区块会为 [Void](https://void.cloud)、Cloudflare Workers 或普通 Hono 应用补充说明。其中的命令会使用你的包管理器，例如 pnpm 项目会用 `pnpm exec hono`。

```json
{
  "ok": true,
  "data": {
    "framework": "hono",
    "file": "AGENTS.md",
    "action": "created",
    "added": "@hono/cli@1.0.0"
  }
}
```
