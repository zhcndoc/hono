# Fly.io

[Fly.io](https://fly.io) 将应用作为容器运行在 Fly Machines 上。这些虚拟机启动迅速，分布在全球各地。

Fly.io 从项目构建容器镜像，因此 create-hono 的 Node.js 起始模板可以直接运行。

## 1. 安装 CLI {#_1-install-the-cli}

安装 Fly.io 的 CLI [flyctl](https://docs.fly.io/flyctl/install)。

例如，在 macOS 上使用 Homebrew：

```sh
brew install flyctl
```

注册账户。

```sh
fly auth signup
```

如果已有账户，可以直接登录。

```sh
fly auth login
```

## 2. Hello World

使用“create-hono”命令创建项目，选择 `nodejs`。

```sh
npm create hono@latest my-app
```

进入 `my-app` 并安装依赖。

```sh
cd my-app
npm i
```

在本地运行开发服务器，然后用浏览器打开 `http://localhost:3000`。

```sh
npm run dev
```

## 3. 部署 {#_3-deploy}

创建并部署应用。

```sh
fly launch
```

`fly launch` 会检测 Node.js，生成 `Dockerfile` 和 `fly.toml`，并将 `@flydotio/dockerfile` 加入开发依赖。创建应用前，它会显示选定的应用名称、区域等设置，供你修改。生成的 `fly.toml` 会将流量发往 `3000` 端口，起始模板已监听该端口，无需修改代码。

部署完成后，在浏览器中打开应用。

```sh
fly apps open
```

修改代码后，运行以下命令重新部署：

```sh
fly deploy
```
