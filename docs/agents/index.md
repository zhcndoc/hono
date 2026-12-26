# 面向编程智能体的 Hono

Hono 很适合编程智能体。其 API 简洁并基于 Web 标准，智能体已经熟悉其中大部分内容。本页列出帮助智能体使用 Hono 的工具和资源。

## 开始使用 {#getting-started}

创建项目，再在项目中运行智能体。

```sh
npm create hono@latest my-app
```

模板已包含所需内容：一个 `AGENTS.md`，用于说明如何检查应用，以及作为开发依赖的 [Hono CLI](/docs/agents/cli)。无需其他配置。

在已有项目中，只需运行一个命令：

```sh
npx @hono/cli agent-init
```

命令会把 Hono CLI 添加到项目，并把用法写入 `AGENTS.md`。对于 [Void](https://void.cloud) 等基于 Hono 构建的项目也适用。

## 面向智能体的文档 {#documentation-for-agents}

本站每个页面都提供 Markdown 版本。通过 `Accept: text/markdown` 请求头获取：

```sh
curl -H 'Accept: text/markdown' https://hono.dev/docs/api/routing
```

要查找所需页面，可从 [`/llms.txt`](/llms.txt) 开始，其中逐页列出简短说明。[`/llms-full.txt`](/llms-full.txt) 将全部文档合在一个文件中，[`/llms-small.txt`](/llms-small.txt) 提供较短的版本。

## Hono 技能 {#hono-skills}

[Hono 技能](https://github.com/honojs/skills)是面向 Hono 的[智能体技能](https://agentskills.io)。`hono` 技能提供可直接使用的 API 参考及用 Hono CLI 测试请求的方法。`hono-jsx` 技能介绍如何使用 `hono/jsx` 构建用户界面。`hono-void` 技能介绍如何用 Hono CLI 检查 [Void](https://void.cloud) 应用。

可通过 [skills.sh](https://skills.sh) 或 [GitHub CLI](https://cli.github.com) 安装。两者都会将技能放到智能体可以读取的位置。

```sh
# skills.sh
npx skills add honojs/skills

# GitHub CLI
gh skill install honojs/skills hono
gh skill install honojs/skills hono-jsx
gh skill install honojs/skills hono-void
```

## Hono CLI

[Hono CLI](/docs/agents/cli) 直接加载应用，智能体无需启动服务器就能检查和测试应用。所有命令都会输出 JSON。

```sh
hono routes          # all routes, without reading the source
hono request /users  # one request, through app.request()
hono batch -         # many requests with expectations, until "failed": 0
hono snapshot        # the current behavior, as batch lines
hono diff            # what changed vs the last commit
```

`hono --help` 开头有给智能体的说明，`hono <command> --help` 中有示例。无需其他配置。

## AGENTS.md

智能体会按照项目说明运行和检查应用。`npx @hono/cli agent-init` 会为你写好说明，create-hono 模板也已经提供了说明。

如需手写，只要在 `AGENTS.md` 写一行，让智能体使用 Hono CLI 即可。智能体会从 `hono --help` 学到其余用法。

```md
## Hono CLI

Run `npx hono --help` first, and use the CLI instead of a dev server.
```

也可以直接告诉智能体。相同的一行可以作为提示。

## 智能体使用 Hono 的效果如何？ {#how-well-do-agents-use-hono}

我们对此进行了测量。请在 [Agent DX](https://agent-dx.hono.dev) 查看结果。
