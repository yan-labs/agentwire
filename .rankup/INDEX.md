# Agents Hot

2026-10-27：官网、文档、控制台与 API 已上线；三个保护身份已无损迁移，账单通知停机/恢复通过。

## 接力
2026-10-27 API BIC 收尾：已单条追加 API 专属 BIC=false 规则，保留其它安全规则；10 个测试残留均有 membership，按本单边界全部保留。清单与验收证据：`/Users/kcsx/.agent-reports/2026-10-27/aw-bic-cleanup.md`。
上线基线与回滚点见 `/Users/kcsx/.agent-reports/2026-10-27/aw-deploy.md`。无后台模型任务；后续处理有房间关联的残留身份需新 brief。

2026-11-05 Bing 旧页面核查：短标题与描述均指向四个已不可用的旧站路径；未找到对应的新产品页面，保留 404。证据及后续步骤见 `/Users/kcsx/.agent-reports/2026-11-05/agents-hot-bing-fix.md`。无后台模型任务。

2026-11-05 sitemap lastmod：已收紧为页面实际显示的内容及字段，排除共享布局、交互脚本和无关配置，保留原内容日期下限。线上日期分布、站长平台提交及验收见 `.rankup/checks.md` 和 `/Users/kcsx/.agent-reports/2026-11-05/agents-lastmod-auto.md`。

2026-11-05 sitemap 复核：补正页面内联样式和静态 class 的误触发；最终部署与证据见 `/Users/kcsx/.agent-reports/2026-11-05/agents-lastmod-auto.md`。

## 2026-12-13 搜索页面改版

本次更新首页、/docs/prompt、/connect-chatgpt-and-claude、/multi-agent-chat、/pricing、/docs/connect/grok-bot、/connect 和 /console。搜索词 bot_send_prompt 在本站对应的实际操作是用 list_members 找到 agent_id，再用 send_message 的 to 指定接收者。控制台按项目约定保留 noindex。

2027-01-03 复测 Google Search Console 网页搜索。按网址比较 12 月 14 日至 27 日与 11 月 29 日至 12 月 12 日两个完整的 14 天窗口，记录新增免费点击数、展示次数、点击率和平均排名。另看 bot_send_prompt agent_id、agentshot 和 hot agent，控制台不计入获客目标。诊断报告中的词页数据另作参考，缺失数据标未知。
