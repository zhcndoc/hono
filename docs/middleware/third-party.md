# 第三方中间件

第三方中间件指的是未捆绑在 Hono 包内的中间件。
这些中间件大多数利用外部库。

### 认证

- [Auth.js(Next Auth)](https://github.com/honojs/middleware/tree/main/packages/auth-js)
- [Casbin](https://github.com/honojs/middleware/tree/main/packages/casbin)
- [Clerk 认证](https://github.com/honojs/middleware/tree/main/packages/clerk-auth)
- [Cloudflare Access](https://github.com/honojs/middleware/tree/main/packages/cloudflare-access)
- [OAuth 提供商](https://github.com/honojs/middleware/tree/main/packages/oauth-providers)
- [OIDC 认证](https://github.com/honojs/middleware/tree/main/packages/oidc-auth)
- [Firebase 认证](https://github.com/honojs/middleware/tree/main/packages/firebase-auth)
- [验证 RSA JWT (JWKS)](https://github.com/wataruoguchi/verify-rsa-jwt-cloudflare-worker)
- [Rolebook（授权）](https://rolebook.dev/docs/hono)
- [SSOJet Auth](https://github.com/ssojet/ssojet-hono)
- [Stytch 认证](https://github.com/honojs/middleware/tree/main/packages/stytch-auth)
- [Shopify Auth](https://github.com/besart-k/hono-shopify-auth)
- [Workload Authorization Grant (WAG)](https://github.com/agentregistrar/hono-wag)

### 验证器

- [Ajv 验证器](https://github.com/honojs/middleware/tree/main/packages/ajv-validator)
- [AllSwap 加密货币地址验证器](https://allswap.io/tools/address-validator)（[GitHub](https://github.com/zhangglnuo-art/hono-address-validator)）
- [ArkType 验证器](https://github.com/honojs/middleware/tree/main/packages/arktype-validator)
- [Class 验证器](https://github.com/honojs/middleware/tree/main/packages/class-validator)
- [Conform 验证器](https://github.com/honojs/middleware/tree/main/packages/conform-validator)
- [Effect Schema 验证器](https://github.com/honojs/middleware/tree/main/packages/effect-validator)
- [Standard Schema 验证器](https://github.com/honojs/middleware/tree/main/packages/standard-validator)
- [TypeBox 验证器](https://github.com/honojs/middleware/tree/main/packages/typebox-validator)
- [Typia 验证器](https://github.com/honojs/middleware/tree/main/packages/typia-validator)
- [unknownutil 验证器](https://github.com/ryoppippi/hono-unknownutil-validator)
- [Valibot 验证器](https://github.com/honojs/middleware/tree/main/packages/valibot-validator)
- [VeerSwap 地址验证器](https://github.com/naonao7k7k-cloud/hono-veerswap-address-validator)
- [Zod 验证器](https://github.com/honojs/middleware/tree/main/packages/zod-validator)

### OpenAPI

- [Zod OpenAPI](https://github.com/honojs/middleware/tree/main/packages/zod-openapi)
- [Scalar](https://github.com/scalar/scalar/tree/main/integrations/hono)
- [Swagger UI](https://github.com/honojs/middleware/tree/main/packages/swagger-ui)
- [Swagger Editor](https://github.com/honojs/middleware/tree/main/packages/swagger-editor)
- [Hono OpenAPI](https://github.com/rhinobase/hono-openapi)
- [hono-zod-openapi](https://github.com/paolostyle/hono-zod-openapi)
- [RapiDoc](https://github.com/rapi-doc/RapiDoc/tree/master/packages/rapidoc-hono)

### 开发

- [apiprofiler（逐请求性能分析：SQL、N+1 检测、时间线）](https://github.com/jul6art/apiprofiler/tree/master/packages/hono)
- [ESLint 配置](https://github.com/honojs/middleware/tree/main/packages/eslint-config)
- [hono-testkit](https://github.com/md-sagban/hono-testkit)
- [SSG 插件必备](https://github.com/honojs/middleware/tree/main/packages/ssg-plugins-essential)

### 监控 / 追踪

- [Apitally (API 监控与分析)](https://docs.apitally.io/frameworks/hono)
- [Auditstream（数据库审计记录上下文）](https://auditstream.dev/docs/typescript/http/)（[GitHub](https://github.com/auditstream/auditstream-js)）
- [FlareLog（错误跟踪和日志）](https://docs.flarelog.dev/frameworks/hono)
- [Highlight.io](https://www.highlight.io/docs/getting-started/backend-sdk/js/hono)
- [LogBrew（错误监控和追踪）](https://docs.logbrew.co/guides/hono)（[GitHub](https://github.com/LogBrewCo/sdk/tree/main/js/logbrew-hono)）
- [LogTape (日志记录)](https://logtape.org/manual/integrations#hono)
- [OpenTelemetry](https://github.com/honojs/middleware/tree/main/packages/otel)
- [Prometheus 指标](https://github.com/honojs/middleware/tree/main/packages/prometheus)
- [Sentry](https://github.com/honojs/middleware/tree/main/packages/sentry)
- [Pino 日志记录器](https://github.com/maou-shonen/hono-pino)

### 服务器 / 适配器

- [GraphQL Server](https://github.com/honojs/middleware/tree/main/packages/graphql-server)
- [oRPC](https://orpc.dev/docs/adapters/hono)
- [tRPC Server](https://github.com/honojs/middleware/tree/main/packages/trpc-server)
- [mcp-use（MCP 服务器）](https://github.com/mcp-use/mcp-use)
- [hono-mcp-bridge（将路由公开为 MCP 工具）](https://github.com/serikshaikamalov/hono-mcp-bridge)
- [chanx-js（带类型的 WebSocket 和 AsyncAPI 文档）](https://js.chanx.dev/server/integrations/hono)
- [InertiaJS](https://github.com/dogbyte-labs/hono-inertiajs)

### UI / 渲染器

- [Asyntai AI 聊天机器人](https://asyntai.com/documentation/integrations/hono/)
- [React 兼容性](https://github.com/honojs/middleware/tree/main/packages/react-compat)
- [React 渲染器](https://github.com/honojs/middleware/tree/main/packages/react-renderer)

### 队列 / 任务处理

- [GlideMQ (消息队列 REST API + SSE)](https://github.com/avifenesh/glidemq-hono)

### 国际化

- [Intlayer i18n](https://intlayer.org/doc/environment/hono)

### 工具

- [Event Emitter](https://github.com/honojs/middleware/tree/main/packages/event-emitter)
- [Geo](https://github.com/ktkongtong/hono-geo-middleware/tree/main/packages/middleware)
- [Guard Core（IP 过滤、速率限制和攻击检测）](https://github.com/Guard-Core/guard-core-ts/tree/master/packages/hono)
- [hono-feed（RSS 2.0 / Atom 1.0 / JSON Feed 1.1 响应助手）](https://github.com/betterlib/hono-feed)
- [Hono Rate Limiter](https://github.com/rhinobase/hono-rate-limiter)
- [Hono Problem Details (RFC 9457)](https://github.com/paveg/hono-problem-details)
- [Hono Simple DI](https://github.com/maou-shonen/hono-simple-DI)
- [InferDI](https://inferdi.com/adapters/hono)：依赖注入，可推断服务类型并在编译时检查生命周期
- [Idempotency (Stripe-style idempotency keys)](https://github.com/paveg/hono-idempotency)
- [idempot-js](https://js.idempot.dev) - 符合规范的中间件，支持多种存储后端（redis、postgres、mysql、sqlite）
- [jsonv-ts (Validator, OpenAPI, MCP)](https://github.com/dswbx/jsonv-ts)
- [MCP](https://github.com/honojs/middleware/tree/main/packages/mcp)
- [OpenReceive（将比特币闪电网络付款收至自己的钱包）](https://openreceive.org/integrations/hono)（[GitHub](https://github.com/OpenReceive/openreceive/tree/master/packages/js/hono)）
- [Paymos（加密货币支付 Webhook 和 API 客户端）](https://paymos.io/docs/webhooks)（[GitHub](https://github.com/Paymos-labs/hono-paymos)）
- [Session](https://github.com/honojs/middleware/tree/main/packages/session)
- [StitchAPI (Typed, resilient API calls + SSE)](https://github.com/rejifald/StitchAPI/tree/main/packages/hono)
- [tsyringe](https://github.com/honojs/middleware/tree/main/packages/tsyringe)
- [UniRate（汇率和货币换算）](https://unirateapi.com)（[GitHub](https://github.com/UniRate-API/hono-unirate)）
- [基于 User Agent 的拦截器](https://github.com/honojs/middleware/tree/main/packages/ua-blocker)
