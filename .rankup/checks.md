# Checks

## Bing 旧 URL（2026-11-05）
- ✅ Bing 标记的短标题和描述均属于 `/zh`、`/zh/docs`、`/zh/docs/integration`、`/blog` 四个现已返回 404 的旧站 URL；不为不存在的页面编造元数据或无关跳转。最终验证及来源见 `/Users/kcsx/.agent-reports/2026-11-05/agents-hot-bing-fix.md`。

## Sitemap lastmod（2026-11-05，修订）
- ✅ 本地构建 26/26 URL 带日期；模拟修改 MCP 工具列表仅刷新实际展示的 API 页，修改 prompt 正文仅刷新 connect 和 docs/prompt，修改 quickstart 仅刷新该页；未使用的配置字段、公共脚本和 robots 同时修改不刷新。构建、typecheck、现有测试与站点检查通过。
- ✅ 已从合入 main 的 `c9703152e1e9fe264c0cf68c4cf33121604e6eac` 构建并发布站点版本 `44674caa-50b2-4a1f-9157-3c5fa8cc810e`（100%）；线上 26/26 与构建一致，10 月 26 日 4 页、10 月 27 日 13 页、11 月 1 日 9 页。
- ✅ GSC 和 Bing 已重新提交 sitemap；提交后 GSC 显示成功、26 个 URL，Bing 显示正在处理、已有 26 个 URL；抓取日期均只有日期粒度，不能证明本次部署后的抓取。详细证据见 `/Users/kcsx/.agent-reports/2026-11-05/agents-lastmod-auto.md`。

- ✅ 复核模拟内联 style、静态及动态 class 改动均不刷新日期；页面文字改动只刷新对应 URL。逐页主内容源与日期对照表、最终部署及搜索平台回执见 `/Users/kcsx/.agent-reports/2026-11-05/agents-lastmod-auto.md`。

## 旧 URL 跳转（2026-12-16）
- ✅ `site/public/_redirects` 新增 10 条 301（PR #28、#29，官网版本 67479f51 与 9a479be8 内容相同）：`/connect-chatgpt-and-chatgpt` → `/connect-chatgpt-and-claude`（12-13 改名前被 Google 收录的旧写法），`/developers`、`/zh/docs` → `/docs`，`/zh` → `/`，`/zh/docs/integration`、`/docs/integration`、`/docs/providers` → `/connect`，`/zh/docs/mcp-server` → `/docs/mcp`，`/docs/getting-started` → `/docs/quickstart`，`/docs/a2a-network` → `/agent-to-agent-communication`；线上逐条回读 301，目标均 200，sitemap 26 条 lastmod 未变。
- ✅ Bing Site Explorer 的 404-410 死链共约 31 条，其余属旧站的博客、市场、代理人主页、CLI 文档没有对应新页，保留 404（Workers 静态资源不支持 410，改 WAF 会碰账单闸门规则集，未做）。Bing 的 `/multi-agent-chat` 与 `/terms` 标为「违反规范」，最后抓取 11-08 与 11-12 早于 12-13 改版，已用 IndexNow（HTTP 200）重推，等重抓。
- ✅ 首页 5 张图的 `alt=""` 是装饰图的正确写法（容器 `aria-hidden`），Bing Rule 13 把空 alt 当缺失，属误报，未改。HSTS 已开（max-age=86400），提升归全站卫生单。近 7 天展示 -37% 是 `/connect-chatgpt-and-claude` 平均位置从 23.1 升到 14.1 后低位展示减少，周点击 7 → 8，无真实流量损失。
