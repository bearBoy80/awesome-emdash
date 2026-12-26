# EmDash Plugins List / 插件列表

> Curated list of EmDash plugins (official + community). / EmDash 插件精选列表（官方 + 社区）。
>
> Submit additions via PR — see [CONTRIBUTING.md](./CONTRIBUTING.md). / 通过 PR 投稿 —— 见 [CONTRIBUTING.md](./CONTRIBUTING.md)。

## Marketplace / 市场

- [emdashcms.org](https://emdashcms.org) - Unofficial community marketplace for plugins and themes (sandboxed, scanned, AI-reviewed; not affiliated with Cloudflare / EmDash) / 非官方社区插件与主题市场（沙箱运行 + 安全扫描 + AI 审核；与 Cloudflare / EmDash 官方无关）
  - [Plugins catalog](https://emdashcms.org/plugins) - Browse community plugins / 浏览社区插件
  - [Source: chrisjohnleah/emdashcms-org](https://github.com/chrisjohnleah/emdashcms-org) - Marketplace source repo / 市场源码仓库
- [Installing Plugins](https://docs.emdashcms.com/plugins/installing/) - Official install guide / 官方安装指南

## Official / First-party / 官方插件

Shipped in the [emdash monorepo `packages/plugins`](https://github.com/emdash-cms/emdash/tree/main/packages/plugins):

### Feature plugins / 功能插件

| Plugin | Package | Description / 说明 |
| --- | --- | --- |
| [ai-moderation](https://github.com/emdash-cms/emdash/tree/main/packages/plugins/ai-moderation) | `@emdash-cms/plugin-ai-moderation` | AI-powered comment moderation via Cloudflare Workers AI (Llama Guard) / 基于 Workers AI（Llama Guard）的评论审核 |
| [atproto](https://github.com/emdash-cms/emdash/tree/main/packages/plugins/atproto) | `@emdash-cms/plugin-atproto` | AT Protocol / standard.site syndication / AT Protocol / standard.site 内容联合发布 |
| [audit-log](https://github.com/emdash-cms/emdash/tree/main/packages/plugins/audit-log) | `@emdash-cms/plugin-audit-log` | Audit logging for content changes / 内容变更审计日志 |
| [color](https://github.com/emdash-cms/emdash/tree/main/packages/plugins/color) | `@emdash-cms/plugin-color` | Color picker field widget / 颜色选择器字段组件 |
| [embeds](https://github.com/emdash-cms/emdash/tree/main/packages/plugins/embeds) | `@emdash-cms/plugin-embeds` | Embed blocks (YouTube, Vimeo, Twitter, Bluesky, Mastodon, and more) / 嵌入块（YouTube、Vimeo、Twitter、Bluesky、Mastodon 等） |
| [field-kit](https://github.com/emdash-cms/emdash/tree/main/packages/plugins/field-kit) | `@emdash-cms/plugin-field-kit` | Composable field widgets for JSON fields (object forms, lists, grids, tags) / 可组合的 JSON 字段组件（对象表单、列表、网格、标签） |
| [forms](https://github.com/emdash-cms/emdash/tree/main/packages/plugins/forms) | `@emdash-cms/plugin-forms` | Build forms, collect submissions, send notifications / 表单构建、提交收集与通知 |
| [webhook-notifier](https://github.com/emdash-cms/emdash/tree/main/packages/plugins/webhook-notifier) | `@emdash-cms/plugin-webhook-notifier` | Post webhooks to external URLs on content changes / 内容变更时向外部 URL 发送 Webhook |

### Test / Dev plugins / 测试插件

| Plugin | Package | Description / 说明 |
| --- | --- | --- |
| [api-test](https://github.com/emdash-cms/emdash/tree/main/packages/plugins/api-test) | `@emdash-cms/plugin-api-test` | Exercises all EmDash plugin APIs / 覆盖全部 EmDash 插件 API 的测试插件 |
| [marketplace-test](https://github.com/emdash-cms/emdash/tree/main/packages/plugins/marketplace-test) | `@emdash-cms/plugin-marketplace-test` | End-to-end registry publishing and audit workflow testing / 注册表发布与审核流程的端到端测试 |
| [sandboxed-test](https://github.com/emdash-cms/emdash/tree/main/packages/plugins/sandboxed-test) | `@emdash-cms/plugin-sandboxed-test` | Test plugin for the sandboxed plugin system / 沙箱插件系统的测试插件 |

## Community / 社区插件

### Analytics & SEO / 分析与 SEO

- [SerpDelta](https://github.com/SerpDelta/emdash-plugin) - Google Search Console tracking for ranking changes ([marketplace](https://emdashcms.org/plugins/serpdelta)) / Google Search Console 排名变化追踪 · ★1 · forks 0 · updated 2026-04-09
- [emdash-analytics-plugin](https://github.com/yourbright-jp/emdash-analytics-plugin) - Google Search Console + GA4 analytics with opportunity scoring / Search Console + GA4 分析与内容机会评分 · ★2 · forks 1 · updated 2026-10-25
- [em-content-insights](https://github.com/facuzarate04/em-content-insights) - Privacy-first post analytics (views, read rate, time on page, referrers) / 隐私优先的文章分析（浏览量、阅读率、停留时长、来源） · ★3 · forks 0 · updated 2026-04-05
- [em-analytics-hub](https://github.com/facuzarate04/em-analytics-hub) - Privacy-first analytics with dashboards, funnels, goals, and campaigns / 隐私优先分析（看板、漏斗、目标与营销活动） · ★3 · forks 0 · updated 2026-04-18
- [emdash-plugin-analytics](https://github.com/MosierData/emdash-plugin-analytics) - GTM, GA4, Search Console, UTM attribution, and call tracking / GTM、GA4、Search Console、UTM 归因与来电追踪 · ★11 · forks 0 · updated 2026-04-10
- [emdash-plugin-seo](https://github.com/jdevalk/emdash-plugin-seo) - SEO: meta tags, Open Graph, canonical URLs, robots, JSON-LD / SEO：meta、OG、canonical、robots、JSON-LD · ★25 · forks 5 · updated 2026-06-18
- [emdash-plugin-seo (DreamsEngine)](https://github.com/DreamsEngine/emdash-plugin-seo) - SEO analysis and optimization — free Yoast-style alternative with AI suggestions / SEO 分析与优化（类 Yoast，含 AI 建议） · ★4 · forks 0 · updated 2026-04-06
- [emdash-seo-core](https://github.com/masonjames/emdash-seo-core) - Subset-first SEO metadata plugin / 精简版 SEO 元数据插件 · ★2 · forks 0 · updated 2026-05-12
- [emdash-auto-meta](https://github.com/marcusbellamyshaw-cell/emdash-auto-meta) - AI-generated SEO metadata, image alt text, and taxonomy tagging / AI 生成 SEO 元数据、图片 alt 与分类标签 · ★3 · forks 0 · updated 2026-10-18
- [statistics-em](https://github.com/6arshid/statistics-em) - Real-time visit analytics with daily and historical breakdowns / 实时访问分析（按日/历史明细） · ★2 · forks 0 · updated 2026-04-23
- [emdash-plugin-analytics (artemcluster)](https://github.com/artemcluster/emdash-plugin-analytics) - Page view analytics plugin for EmDash CMS / 页面浏览量分析插件 · ★0 · forks 0 · updated 2026-04-08
- [enhancely-emdash](https://github.com/enhancely/enhancely-emdash) - JSON-LD schema plugin with AI-powered structured data / AI 驱动的 JSON-LD 结构化数据插件 · ★0 · forks 0 · updated 2026-06-21
- [pixelseo-emdash-plugin](https://github.com/codebiwan/pixelseo-emdash-plugin) - AI-generated SEO images via pixelseo.ai into the media library / 经 pixelseo.ai 生成 SEO 图片并写入媒体库 · ★0 · forks 0 · updated 2026-04-17
- [plugin-ai-discovery](https://github.com/awesomeem/plugin-ai-discovery) - llms.txt, AI manifest, and JSON-LD for AI discovery (WIP) / 面向 AI 发现：llms.txt、AI manifest、JSON-LD（开发中） · ★0 · forks 0 · updated 2026-04-14
- [emdash-human-sitemap](https://github.com/masonjames/emdash-human-sitemap) - Human-readable sitemap block and Astro component (not XML crawler sitemaps) / 面向读者的可读站点地图区块与 Astro 组件（非 XML） · ★0 · forks 0 · updated 2026-05-12
- [emdash-seo (airockstar)](https://github.com/airockstar/emdash-seo) - SEO toolkit: meta tags, OpenGraph, JSON-LD, sitemaps, and content analysis (`@ai-rockstar/emdash-seo` / `@emdash-seo/toolkit`) / SEO 工具包：meta、OG、JSON-LD、站点地图与内容分析 · ★1 · forks 0 · updated 2026-04-07
- [emdash-seo (bergerie)](https://github.com/LandCruiserWorld/emdash-seo) - Route-aware SEO: sitemap, robots, llms.txt, and editorial audits (`@bergerie/emdash-seo`) / 按真实路由的 SEO：sitemap、robots、llms.txt 与编辑审核 · ★0 · forks 0 · updated 2026-08-20
- [aeo-ultimate-emdash](https://github.com/tampawebtech/aeo-ultimate-emdash) - Answer-engine SEO + Schema.org graph (`@aeoultimate/emdash-aeo`) / AEO 与 Schema.org 实体图谱 · ★0 · forks 0 · updated 2026-10-04
- [sph-emdash-plugin-sitemap-rebuild](https://github.com/merrickma/sph-emdash-plugin-sitemap-rebuild) - Dispatch sitemap rebuild jobs on post/page publish (`@sph/emdash-plugin-sitemap-rebuild`) / 发布文章/页面时投递 sitemap 重建任务 · ★0 · forks 0 · updated 2026-09-30
- [emdash-tracking-scripts](https://github.com/ShaneMuir/emdash-tracking-scripts) - Native plugin: inject GTM, GA4/gtag, Lead Forensics, or raw snippets from admin (`@tribusdigital/emdash-tracking-scripts`) / 后台注入 GTM、GA4 或自定义追踪脚本 · ★0 · forks 0 · updated 2026-09-30
- [emdash-plugin-openanalytics](https://github.com/BlackSwampAI/emdash-plugin-openanalytics) - OpenAnalytics tracker + admin overview (native `page:fragments`) / OpenAnalytics 追踪与后台概览 · ★0 · forks 0 · updated 2026-09-30
- [emdash-analytics (incsub)](https://github.com/neelg12/emdash-analytics) - Drop-in GA4 Measurement ID in admin (`@incsub/emdash-analytics`, WPMU DEV) / 后台填写 GA4 ID 即可全站追踪 · ★0 · forks 0 · updated 2026-05-26
- [emdash-plugin-indexnow](https://github.com/jesseagleboy/emdash-plugin-indexnow) - Ping IndexNow when entries are published or unpublished / 发布或下线时向 IndexNow 推送 · ★0 · forks 0 · updated 2026-10-07
- [emdash-plugin-indexnow (tagperfect)](https://github.com/tagperfect/emdash-plugin-indexnow) - IndexNow on publish, update, unpublish and delete: per-locale URL rules, submission log, dashboard widget (`@tagperfect/emdash-plugin-indexnow`) / 发布、更新、下线与删除时推送 IndexNow：多语言 URL 规则、提交日志、仪表盘小组件 · ★0 · forks 0 · updated 2026-12-02
- [emdash-seo-suite-plugin](https://github.com/nookeshkarri7/emdash-seo-suite-plugin) - SEO coaching on top of built-in SEO: keyphrase, JSON-LD, redirects, health scan / 内置 SEO 之上的分析与辅导：关键词、JSON-LD、重定向、健康扫描 · ★0 · forks 1 · updated 2026-10-05
- [Citecue](https://github.com/citecue/emdash_plugin) - AI visibility: page scoring, schema, `llms.txt`, and pre-publish checks (`citecue`) / AI 可见度：页面评分、schema、llms.txt 与发布前检查 · ★0 · forks 0 · updated 2026-10-08
- [emdash-post-views](https://github.com/desidashlab/emdash-post-views) - Privacy-first view counter in admin (no cookies, no third-party analytics) / 隐私优先浏览量统计（无 cookie、无第三方分析） · ★0 · forks 0 · updated 2026-10-09
- [WebABC SEO Suite](https://github.com/alibakhtiari/emdash-seo) - Native SEO suite for Astro + EmDash (`emdash-seo-suite`) / WebABC SEO 套件（原生 Astro + EmDash） · ★0 · forks 0 · updated 2026-11-20
- [Schema Identity](https://github.com/monprez/emdash-schema-identity) - Connected schema.org graph: people, org, credentials, and authorship (`schema-identity`) / 结构化数据图谱：人物、组织、资质与作者 · ★0 · forks 0 · updated 2026-10-16
- [emdash-umami](https://github.com/tdhftw/emdash-umami) - Self-hosted Umami analytics in admin: dashboard page, widget, and guided setup (`@tdhftw/emdash-plugin-umami`) / 后台内嵌自托管 Umami：分析页、小组件与向导 · ★0 · forks 0 · updated 2026-10-28
- [HitKeep for EmDash](https://github.com/HitKeep/hitkeep-emdash) - Native settings + `EmDashHead` fragment for the HitKeep tracker (`@hitkeep/emdash`) / HitKeep 追踪器的原生设置与页面片段 · ★0 · forks 0 · updated 2026-12-17
- [emdash-plugin-myog](https://github.com/MyOG-social/emdash-plugin-myog) - Adds a MyOG.social `og:image` to published pages that have no image of their own; needs a paid MyOG plan or trial (`@myog.social/myog`, [registry](https://plugins.emdashcms.com/plugins/@myog.social/myog)) · ★0 · forks 0 · updated 2026-11-22
- [SEO & Schema Markup](https://github.com/moorage-dev/moorage/tree/main/packages/plugin-seo) - Linked JSON-LD graph per page, Google preview, noindex rules, pages-to-fix checks and a WordPress redirects import (`@moorage/plugin-seo`, [registry](https://plugins.emdashcms.com/plugins/@moorage.dev/seo)) · ★2 · forks 0 · updated 2026-12-16
- [Analytics & Cookies](https://github.com/moorage-dev/moorage/tree/main/packages/plugin-analytics) - GA4, GTM, Meta Pixel, Clarity, LinkedIn, TikTok, Plausible and Umami by ID, held back by a cookie banner (seven languages, Consent Mode v2) until the visitor agrees (`@moorage/plugin-analytics`) · ★2 · forks 0 · updated 2026-12-16
- [Site Health & Broken Links](https://github.com/moorage-dev/moorage/tree/main/packages/plugin-site-health) - Broken link checker for pages, menus and outbound links, with email alerts and a setup checklist (`@moorage/plugin-site-health`, [registry](https://plugins.emdashcms.com/plugins/@moorage.dev/site-health)) · ★2 · forks 0 · updated 2026-12-16
- [Cloudflare Web Analytics (Chiji1108)](https://github.com/Chiji1108/emdash-plugin-cloudflare-analytics) - Lightweight CF Web Analytics in admin, Workers Free (`@chiji1108/emdash-plugin-cloudflare-analytics`) / 后台内嵌 Cloudflare Web Analytics（Workers Free） · ★3 · forks 1 · updated 2026-12-09
- [Aranx](https://github.com/aranx-ai/emdash-plugin) - Import Aranx SEO articles as EmDash entries (`aranx`) / 把 Aranx SEO 文章导入为条目 · ★0 · forks 0 · updated 2026-12-17
- [Outrank](https://github.com/Outrank-SAS/emdash-plugin-outrank) - Publish Outrank SEO articles into EmDash via webhook (`outrank`) / 经 webhook 把 Outrank 文章导入 EmDash · ★0 · forks 0 · updated 2026-11-10
- [emdash-plugin-plausible](https://github.com/wallforfry/emdash-plugin-plausible) - Native plugin: Plausible Analytics script on the public site, set from the admin (domain, host, tracking options), Plausible Cloud or self-hosted CE (`emdash-plugin-plausible`) / 原生插件：后台配置 Plausible Analytics（域名、主机、追踪选项），支持 Plausible Cloud 与自托管 CE · ★0 · forks 0 · updated 2026-12-07
- [QQQ AI Visibility](https://github.com/meelis545/qqq-emdash-ai-visibility) - Check whether GPTBot and other AI crawlers can read the site (`ai-visibility`) / 检查 ChatGPT/Gemini 等爬虫能否抓取站点 · ★0 · forks 0 · updated 2026-11-01
- [MyOG](https://github.com/MyOG-social/emdash-plugin-myog) - MyOG.social og:image / twitter:image for pages without an image / 无图页面自动生成 OG 图 · ★0 · forks 0 · updated 2026-11-22
- [emdash-ai-helper](https://github.com/gvonbergen/emdash-ai-helper) - Write a meta description on publish when missing / 发布时补写缺失的 meta description · ★0 · forks 0 · updated 2026-11-30
- [Agent Ready](https://github.com/WorkPodsAgents/emdash-agent-ready) - Check entries for search engines, AI answers, and AI agents (`agent-ready`) / 检查条目是否适合搜索引擎与 AI · ★0 · forks 0 · updated 2026-11-23
- [SEOdash](https://github.com/stevenorechow/seodash) - SEO score, content analysis, structured data, and instant indexing (`seodash`) / SEO 评分、内容分析、结构化数据与即时收录 · ★2 · forks 0 · updated 2026-12-18
- [Cookieless Analytics](https://github.com/infinitnet/cookieless-analytics) - Self-hosted cookieless analytics plugin (`@infinitnet/cookieless-analytics`) / 自托管无 Cookie 分析插件 · ★9 · forks 2 · updated 2026-12-20
- [emdash-geo](https://github.com/noelserdna/emdash-geo) - GEO/SEO: Markdown content negotiation, `llms.txt`, and AI-agent readability (`emdash-geo`) / GEO/SEO：Markdown 内容协商、llms.txt 与 AI 可读性 · ★0 · forks 0 · updated 2026-12-02
- [SEO Toolkit](https://github.com/diverstage/emdash-plugin-seo-toolkit) - Sandboxed SEO scoring for EN/JA, no outbound network (`seo-toolkit`, [registry](https://plugins.emdashcms.com/plugins/@diverstage.bsky.social/seo-toolkit)) / 沙箱 SEO 评分（英/日，无外网） · ★0 · forks 0 · updated 2026-12-18
- [emdash-plugin-link-check](https://github.com/Hyphio/emdash-plugin-link-check) - Broken link and missing image checker with a Broken links page in the admin (`@cuongthach.com/link-check`, [registry](https://plugins.emdashcms.com/plugins/@cuongthach.com/link-check)) / 失效链接与缺失图片检查，在后台 Broken links 页面列出 · ★0 · forks 0 · updated 2026-12-15
- [ShareofAI Content Readiness](https://github.com/kprojectship/shareofai-integrations/tree/main/shareofai) - Local content-readiness checks for AI answers (`shareofai`) / 本地检查内容是否适合 AI 回答 · ★0 · forks 0 · updated 2026-11-03
- [LucideSEO](https://github.com/lucideseo/emdash-plugin) - Import LucideSEO-approved pages as drafts and report live URLs (`lucideseo-emdash-plugin`) / 把 LucideSEO 已审页面导入为草稿并回写线上地址 · ★0 · forks 0 · updated 2026-12-20
- [emdash-plugin-ga4 (zwebsites-ca)](https://github.com/zwebsites-ca/emdash-plugin-ga4) - GA4, GTM, Search Console, and Ads IDs on public pages (`emdash-plugin-ga4`) / 前台注入 GA4、GTM、Search Console 与 Ads · ★0 · forks 0 · updated 2026-12-15
- [SEO Autopilot](https://github.com/hieunc229/emdash-plugin-seo-autopilot) - Mini Ahrefs/SemRush: keywords, AI-answer citations, and next actions (`emdash-plugin-seo-autopilot`, [treg.to](https://treg.to)) / 迷你 Ahrefs：关键词、AI 引用与改进动作

### Email & Forms / 邮件与表单

- [form-mailer](https://github.com/coleprice/form-mailer) - Contact and lead-form email delivery with spam protection ([marketplace](https://emdashcms.org/plugins/form-mailer)) / 联系与线索表单邮件发送（含反垃圾保护） · ★0 · forks 0 · updated 2026-12-10
- [emdash-contact-forms](https://github.com/masonjames/emdash-contact-forms) - Production-ready contact forms / 生产级联系表单 · ★3 · forks 0 · updated 2026-06-11
- [emdash-plugin-lettermint](https://github.com/jdevalk/emdash-plugin-lettermint) - Lettermint email provider / Lettermint 邮件服务提供商 · ★5 · forks 1 · updated 2026-06-29
- [jetemail-emdash](https://github.com/jetemail/jetemail-emdash) - JetEmail email provider / JetEmail 邮件服务提供商 · ★1 · forks 0 · updated 2026-04-04
- [emdash-forms-builder](https://github.com/hassantafreshi/emdash-forms-builder) - Forms builder plugin / 表单构建插件 · ★5 · forks 0 · updated 2026-04-22
- [emdash-freeform](https://github.com/solspace/emdash-freeform) - Freeform form-building plugin for EmDash / Freeform 表单构建插件 · ★3 · forks 0 · updated 2026-12-07
- [emdash-cloudflare-form](https://github.com/tmyuu/emdash-cloudflare-form) - Contact form backend with Turnstile + Cloudflare Email Sending / 联系表单后端（Turnstile + Cloudflare Email） · ★1 · forks 0 · updated 2026-12-20
- [emdash-contact-inbox](https://github.com/MAV3Ndev/emdash-contact-inbox) - Contact form inbox plugin / 联系表单收件箱 · ★0 · forks 0 · updated 2026-07-06
- [emdash-inbox](https://github.com/proverbiallemon/emdash-inbox) - Inbox-style mailbox UI with Cloudflare Email Service transport / 类收件箱 UI + Cloudflare 邮件传输 · ★7 · forks 0 · updated 2026-11-05
- [emdash-plugin-resend](https://github.com/maikunari/emdash-plugin-resend) - Resend email provider / Resend 邮件提供商 · ★3 · forks 1 · updated 2026-04-15
- [emdash-resend](https://github.com/bison-digital/emdash-resend) - Resend email provider plugin / Resend 邮件提供商插件 · ★1 · forks 0 · updated 2026-07-11
- [emdash-plugin-postmark](https://github.com/drudge/emdash-plugin-postmark) - Postmark email delivery / Postmark 邮件投递 · ★2 · forks 0 · updated 2026-05-01
- [emdash-plugin-cloudflare-email](https://github.com/velvee-ai/emdash-plugin-cloudflare-email) - Cloudflare Email Sending Workers binding (no API token) / Cloudflare Email Sending Workers 绑定（无需 API token） · ★6 · forks 1 · updated 2026-04-27
- [emdash-cloudflare-email](https://github.com/tmyuu/emdash-cloudflare-email) - System email via Cloudflare Email Sending / 通过 Cloudflare Email Sending 发送系统邮件 · ★3 · forks 1 · updated 2026-12-20
- [emdash-cf-email-sending](https://github.com/cfreear/emdash-cf-email-sending) - Cloudflare Email Sending plugin / Cloudflare Email Sending 插件 · ★1 · forks 0 · updated 2026-06-26
- [emdash-plugin-brevo](https://github.com/marcusbellamyshaw-cell/emdash-plugin-brevo) - Brevo transactional email delivery / Brevo 事务性邮件投递 · ★1 · forks 0 · updated 2026-10-18
- [emdash-aws-ses](https://github.com/AB6162/emdash-aws-ses) - Amazon SES SMTP email transport / Amazon SES SMTP 邮件传输 · ★1 · forks 0 · updated 2026-11-07
- [emdash-plugin-emailit](https://github.com/dennisklappe/emdash-plugin-emailit) - Transactional email through Emailit / 通过 Emailit 发送事务性邮件 · ★0 · forks 0 · updated 2026-06-23
- [emdash-email](https://github.com/Dullaz/emdash-email) - Email transport with pluggable provider abstraction / 可插拔邮件传输层抽象 · ★0 · forks 0 · updated 2026-06-23
- [emdash-smtp](https://github.com/masonjames/emdash-smtp) - SMTP plugin family / SMTP 插件系列 · ★4 · forks 1 · updated 2026-09-30
- [emdash-larksuite-email](https://github.com/MAV3Ndev/emdash-larksuite-email) - LarkSuite Mail transport / 飞书 / Lark 邮件传输 · ★0 · forks 0 · updated 2026-07-06
- [emdash-plugin-cloudflare-email (Coastweb)](https://github.com/immber/emdash-plugin-cloudflare-email) - Cloudflare Email Service transport for EmDash / Cloudflare Email Service 邮件传输 · ★0 · forks 0 · updated 2026-11-13
- [email-provider](https://github.com/aekainal/email-provider) - EmDash CMS email-provider plugin / EmDash 邮件提供商插件 · ★0 · forks 0 · updated 2026-04-25
- [emdash-plugin-email (feronera)](https://github.com/feronera/emdash-plugin-email) - Email delivery over provider HTTP APIs (Resend default; Workers-friendly) / 通过提供商 HTTP API 发信（默认 Resend，适配 Workers） · ★0 · forks 0 · updated 2026-08-03
- [emdash-postal](https://github.com/undefined-charity/emdash-postal) - Postal self-hosted email provider (HTTP API; Node + Workers sandbox) / Postal 自托管邮件提供商（HTTP API，支持 Node 与 Workers 沙箱） · ★1 · forks 0 · updated 2026-09-09
- [emdash-mailing-list](https://github.com/WoofyIO/emdash-mailing-list) - Simple mailing list: double opt-in, Markdown blasts, Postal bounce webhooks / 简易邮件列表：二次确认、Markdown 群发、Postal 退信 Webhook · ★0 · forks 0 · updated 2026-12-05
- [emdash-plugin-compass-forms](https://github.com/ecropolis/emdash-plugin-compass-forms) - Editor Form block with stored submissions, email notify, and spam basics / 编辑器表单区块：存储提交、邮件通知与基础反垃圾 · ★0 · forks 0 · updated 2026-08-27
- [emdash-plugin-compass-mail](https://github.com/ecropolis/emdash-plugin-compass-mail) - Email transport via SendGrid or Resend (`email:deliver`) / 通过 SendGrid 或 Resend 发送（`email:deliver`） · ★0 · forks 0 · updated 2026-08-27
- [emdash-contact-form (incsub)](https://github.com/MJGit1974/emdash-contact-form) - Single shortcode contact form with admin submissions (`@incsub/emdash-contact-form`) / 单表单联系插件（shortcode + 后台提交） · ★0 · forks 0 · updated 2026-06-04
- [emdash-plugin-anymail](https://github.com/nexed-tech/emdash-plugin-anymail) - HTTP email:deliver via Resend, Maileroo, Mailgun, or Postmark (Workers-friendly) / HTTP 发信（Resend / Maileroo / Mailgun / Postmark，适配 Workers） · ★0 · forks 0 · updated 2026-10-24
- [emdash-forms (netdollar)](https://github.com/charl-kruger/emdash-forms) - Admin form builder + site renderer: multi-step forms, inbox, CSV, MCP (`@netdollar.dev/forms`) / 后台表单构建器 + 前台渲染（多步表单、收件箱、CSV、MCP） · ★0 · forks 0 · updated 2026-09-29
- [emdash-plugin-comment-notify](https://github.com/DavidPivert/emdash-plugin-comment-notify) - Email admins on every new comment, including the moderation queue / 新评论（含待审）邮件通知管理员 · ★0 · forks 0 · updated 2026-09-29
- [emdash-sendmail](https://github.com/wpmudev/emdash-sendmail) - sendmail transport for WPMU DEV Hosting (`@incsub/emdash-sendmail`) / 面向 WPMU DEV Hosting 的 sendmail 发信 · ★2 · forks 0 · updated 2026-06-01
- [emdash-emailit (gatilab)](https://github.com/gatilab/emdash-emailit) - Emailit transport for system and plugin mail (`@gatilab/emdash-emailit`) / Emailit 邮件传输（系统邮件与插件发信） · ★0 · forks 1 · updated 2026-11-07
- [emdash-lead-capture](https://github.com/gatilab/emdash-lead-capture) - Lead-magnet block: gated download, double opt-in, admin inbox (`@gatilab/emdash-lead-capture`) / 线索磁铁区块：门禁下载、二次确认、后台收件箱 · ★0 · forks 0 · updated 2026-11-07
- [emdash-mailerlite](https://github.com/ecommerceave/emdash-mailerlite) - Read-only MailerLite dashboard: subscribers, groups, campaigns, and signup forms / 只读 MailerLite 看板：订阅者、分组、活动与注册表单 · ★0 · forks 0 · updated 2026-10-13
- [emdash-resend-email (vcode-sh)](https://github.com/vcode-sh/emdash-resend-email) - Resend provider for magic links, invites, recovery, and plugin mail / Resend 邮件提供商：魔法链接、邀请、找回与插件发信 · ★1 · forks 0 · updated 2026-10-12
- [Core Forms](https://github.com/gatilab/core-forms-emdash) - HTML-first forms with spam protection and CAPTCHA providers (`@gatilab/emdash-core-forms`) / HTML 优先表单：反垃圾与验证码（Turnstile / reCAPTCHA / hCaptcha） · ★0 · forks 0 · updated 2026-12-01
- [emdash-light-smtp](https://github.com/apsulis/emdash-light-smtp) - Hardened SMTP provider for self-hosted Node EmDash (`@apsulis/emdash-light-smtp`) / 自托管 Node 版硬化 SMTP 发信 · ★0 · forks 0 · updated 2026-10-17
- [emdash-plugin-fastmail](https://github.com/govi218/emdash-plugin-fastmail) - Send EmDash mail through Fastmail JMAP (HTTPS, Workers-safe) / 经 Fastmail JMAP 发信（纯 HTTPS，适配 Workers） · ★0 · forks 1 · updated 2026-10-30
- [emdash-resend (creimer808)](https://github.com/creimer808/emdash-resend) - Resend provider configured from admin (magic links, invites, recovery, plugin mail) / Resend 邮件提供商：后台配置，魔法链接、邀请、找回与插件发信 · ★0 · forks 0 · updated 2026-10-29
- [Lead Delivery](https://github.com/moorage-dev/moorage/tree/main/packages/plugin-lead-delivery) - Sends official Forms enquiries to email, HubSpot, Slack, Discord or a signed webhook (Zapier, Make, n8n), with a delivery log, retries and failure alerts (`@moorage/plugin-lead-delivery`, [registry](https://plugins.emdashcms.com/plugins/@moorage.dev/lead-delivery)) · ★2 · forks 0 · updated 2026-12-16
- [MarleyFetch](https://github.com/marleyfetch/emdash-plugin) - Deliver site email through MarleyFetch SMTP (`marleyfetch-email`) / 经 MarleyFetch 用自有 SMTP 发信 · ★0 · forks 0 · updated 2026-11-02
- [Cooper Email](https://github.com/f-o-x11/emdash-plugin-cooper-email) - Send site email through a Cooper Email inbox (`cooper-email`) / 经 Cooper Email 收件箱发信 · ★0 · forks 0 · updated 2026-10-31
- [emdash-plugin-contact-form (murai-sketch)](https://github.com/murai-sketch/emdash-plugin-contact-form) - Sandboxed contact form: inbox, anti-spam, notify, confirm, retention / 沙箱联系表单：收件、反垃圾、通知、确认与留存 · ★0 · forks 0 · updated 2026-11-27
- [ChatEase Contact Form](https://github.com/bagooon/emdash-chatease-contact-form) - Contact form that posts to a ChatEase board (`@bagooon/chatease-emdash-form`) / 提交到 ChatEase 聊天板的联系表单 · ★0 · forks 0 · updated 2026-11-08
- [emdash-newsletter](https://github.com/ryanedick/emdash-newsletter) - beehiiv-style newsletters: list, campaigns, segments, A/B, SMTP/Resend/SES / 自托管 newsletter：订阅、活动、分段、A/B 与多发信渠道 · ★0 · forks 0 · updated 2026-11-11
- [emdash-resend-kit](https://github.com/theserverlessdev/emdash-resend-kit) - Resend provider plus delivery log, webhooks, and suppression list / Resend：发信、投递日志、webhook 与抑制名单 · ★0 · forks 0 · updated 2026-12-08
- [emdash-plugin-waitlist](https://github.com/wallforfry/emdash-plugin-waitlist) - Double opt-in waitlist: Astro integration, form block, and admin (`emdash-plugin-waitlist`) / 二次确认候补名单（Astro 集成、表单区块、后台） · ★1 · forks 0 · updated 2026-12-01
- [emdash-contact-mail](https://github.com/EndBearing/emdash-contact-mail) - Contact forms that email you and store nothing (Turnstile, honeypot) / 联系表单只发信、不落库（Turnstile、蜜罐） · ★0 · forks 0 · updated 2026-12-17
- [Formdash](https://github.com/vuenice/formdash) - Drag-and-drop form builder with conditional and multi-step forms (`@formdash/core`) / 拖拽表单构建（条件逻辑、多步表单） · ★0 · forks 0 · updated 2026-12-20
- [emforms](https://github.com/aaharidy/emforms) - Native forms, surveys, and conversational forms with an inbox (`emforms`) / 原生表单、问卷与对话式表单（自带收件箱） · ★0 · forks 0 · updated 2026-12-16
- [emdash-plugin-comail](https://github.com/Work-Right/emdash-plugin-comail) - comail.at transport for magic links, invites, and `ctx.email.send()` (`emdash-plugin-comail`) / 用 comail.at 发信（魔法链接、邀请与插件邮件） · ★0 · forks 0 · updated 2026-12-20
- [emdash-smtp (Seitzdominik)](https://github.com/Seitzdominik/emdash-smtp) - SMTP delivery on Workers with encrypted passwords and provider presets (`emdash-smtp`) / Workers 上 SMTP 发信（加密密码、常用服务商模板） · ★0 · forks 0 · updated 2026-12-21
- [emdash-forms (carnevalecloud)](https://github.com/carnevalecloud/emdash-forms) - Headless form builder: definitions, inbox, and site renderer (`@carnevalecloud/emdash-forms`) / 无头表单构建：定义、收件箱与前台渲染 · ★0 · forks 0 · updated 2026-12-17
- [emdash-cloudflare-form (livspect)](https://github.com/livspect/emdash-cloudflare-form) - Contact form with Turnstile and branded HTML via Cloudflare Email Sending (`@livspect/emdash-cloudflare-form`) / 联系表单（Turnstile + Cloudflare Email Sending）
- [emdash-cloudflare-email (livspect)](https://github.com/livspect/emdash-cloudflare-email) - System email (magic link, invite, reset) via Cloudflare Email Sending (`@livspect/emdash-cloudflare-email`) / 系统邮件走 Cloudflare Email Sending · ★0 · forks 0 · updated 2026-12-17

### Commerce / 电商

- [DashCommerce](https://github.com/emdashCommerce/dashcommerce) - WooCommerce-equivalent commerce plugin ([dashcommerce.dev](https://dashcommerce.dev)) / 对标 WooCommerce 的电商插件 · ★112 · forks 15 · updated 2026-12-19
- [emdash-commerce](https://github.com/Dullaz/emdash-commerce) - Products, inventory, orders, checkout, pluggable payments / 商品、库存、订单、结账与可插拔支付能力 · ★0 · forks 0 · updated 2026-06-23
- [emdash-plugin-store](https://github.com/marcusbellamyshaw-cell/emdash-plugin-store) - Printful print-on-demand storefront with Stripe checkout / Printful 按需印刷店面 + Stripe 结账 · ★1 · forks 0 · updated 2026-10-18
- [Carte](https://github.com/foreztgump/carte) - Restaurant plugin family: menus, reservations, Stripe ordering / 餐厅插件系列：菜单、预订、Stripe 点餐 · ★0 · forks 0 · updated 2026-06-24
- [inventory](https://github.com/dinkuskit/inventory) - Inventory ledger: locations, movements, reservations / 库存台账：仓位、出入库流水、预留 · ★3 · forks 1 · updated 2026-12-17
- [coupons](https://github.com/dinkuskit/coupons) - Advanced promotions for AICommerce (rules, BOGO, limits) / AICommerce 高级促销（规则、买赠 BOGO、限额） · ★2 · forks 1 · updated 2026-12-14
- [bundles](https://github.com/dinkuskit/bundles) - Mix-and-match product bundles for AICommerce / AICommerce 自由组合套装 · ★3 · forks 0 · updated 2026-12-14
- [emCommerce](https://github.com/cdurth/emCommerce) - eCommerce plugin for EmDash CMS / EmDash 电商插件 · ★10 · forks 4 · updated 2026-04-02
- [emdash-restrict-with-stripe](https://github.com/strangerstudios/emdash-restrict-with-stripe) - Restrict content and sell access with Stripe (membership) / 基于 Stripe 的内容访问限制与会员付费 · ★7 · forks 2 · updated 2026-10-16
- [emdash-shop (cristianmartinez)](https://github.com/cristianmartinez/emdash-shop) - Commerce plugin: products, cart, checkout, orders, payments / 电商插件：商品、购物车、结账、订单与支付 · ★0 · forks 0 · updated 2026-04-02
- [emdash-mika](https://github.com/bnomei/emdash-mika) - Agent-ready commerce primitives for content-led storefronts (cart, wishlist, checkout handoff) ([docs](https://mika.bnomei.com/)) / 面向内容驱动店面的 agent 就绪电商原语（购物车、心愿单、结账交接） · ★4 · forks 0 · updated 2026-10-09
- [emdash-commerce-core](https://github.com/gmsas95/emdash-commerce-core) - Provider-neutral commerce core and contracts (catalog, cart, checkout, orders) / 与支付提供商解耦的电商核心与合约（目录、购物车、结账、订单） · ★0 · forks 0 · updated 2026-08-29
- [chip-for-emdash](https://github.com/gmsas95/chip-for-emdash) - CHIP hosted checkout (FPX, e-wallet, card, DuitNow QR) for EmDash / CHIP 托管结账（FPX、电子钱包、卡、DuitNow QR） · ★1 · forks 0 · updated 2026-08-29
- [dinkuskit/commerce](https://github.com/dinkuskit/commerce) - Open-source commerce layer for EmDash (`@dinkuskit/commerce`; catalog draft-item pilot) / EmDash 开源电商层（目录草稿试点） · ★3 · forks 1 · updated 2026-12-19
- [emdash-stripe](https://github.com/tmyuu/emdash-stripe) - Stripe Checkout / Payment Intents / subscriptions from CMS entries / 按内容条目收款（Checkout、Payment Intents、订阅） · ★0 · forks 0 · updated 2026-12-20
- [emdash-kaspa-x402-adapter](https://github.com/KaspaScopio/emdash-kaspa-x402-adapter) - Community Kaspa x402 payment backend (`@kaspascopio/emdash-kaspa-x402`; experimental) / Kaspa x402 支付适配（实验性） · ★0 · forks 0 · updated 2026-10-03
- [EmDash-MoneroPay](https://github.com/dwightsabeast/EmDash-MoneroPay) - Sandboxed Monero (XMR) invoices and tips via a signed wallet-host bridge (`xmr-pay`; WIP) / 沙箱门罗币收款与打赏（独立钱包桥，开发中） · ★0 · forks 0 · updated 2026-11-20
- [emdash-stripe-checkout](https://github.com/ecommerceave/emdash-stripe-checkout) - Stripe Checkout integration for EmDash CMS / Stripe Checkout 结账集成 · ★1 · forks 0 · updated 2026-11-25
- [emdash-plugin-avdeb](https://github.com/Avdebcom/emdash-plugin-avdeb) - Embed AVDEB products with your affiliate/creator referral link / 嵌入 AVDEB 商品（带推广链接） · ★2 · forks 0 · updated 2026-10-03
- [emdash-plugin-medusa](https://github.com/BlackSwampAI/emdash-plugin-medusa) - Live Medusa v2 product references in Portable Text (no catalog copy) / Portable Text 中引用 Medusa v2 商品（不拷贝目录） · ★1 · forks 1 · updated 2026-09-30
- [WSCommerce](https://github.com/wsagency/wscommerce) - TypeScript commerce platform + Cloudflare storefront (Stripe, Solo, e-računi, Woo REST profile) / TypeScript 电商平台 + Cloudflare 店面 · ★0 · forks 0 · updated 2026-09-30
- [emdash-paid-access](https://github.com/masonjames/emdash-paid-access) - Stripe memberships and x402 paid reads (GPL, with Astro companion) / Stripe 会员与 x402 付费阅读 · ★0 · forks 0 · updated 2026-10-15
- [emdash-payments](https://github.com/HandyPlugins/emdash-payments) - Stripe one-time hosted payments without a full store (`@handyplugins.co/payments`) / 无完整商店的 Stripe 一次性托管收款 · ★0 · forks 0 · updated 2026-12-17
- [Sella](https://github.com/codelified/Sella) - Shopify-like native commerce: catalog, Stripe/PayPal, coupons, MCP tools / 类 Shopify 原生电商：目录、Stripe/PayPal、优惠券、MCP · ★0 · forks 0 · updated 2026-10-18
- [dashcommerce-mercadopago](https://github.com/Jorguitouy/dashcommerce-mercadopago) - Mercado Pago Checkout Pro provider for DashCommerce (LATAM) / DashCommerce 的 Mercado Pago 支付（拉美） · ★0 · forks 0 · updated 2026-10-15
- [emdash-crypto-payment-gateway](https://github.com/Coldtill/emdash-crypto-payment-gateway) - Coldtill self-hosted crypto checkout: USDT, USDC, BTC, ETH, SOL and 200+ coins (`@coldtill/emdash`) / Coldtill 自托管加密收款（USDT/USDC/BTC 等） · ★0 · forks 0 · updated 2026-10-25
- [dashcommerce-crypto-payment-gateway](https://github.com/Coldtill/dashcommerce-crypto-payment-gateway) - Coldtill crypto provider for DashCommerce (`@coldtill/dashcommerce`) / DashCommerce 的 Coldtill 加密支付 · ★0 · forks 0 · updated 2026-10-25
- [emdash-plugin-zarinpal](https://github.com/taleghanidev/emdash-plugin-zarinpal) - Zarinpal Rial/Toman payments on Workers and Node / Zarinpal 里亚尔/土曼支付（Workers 与 Node） · ★4 · forks 0 · updated 2026-10-19
- [emdash-plugin-shopify](https://github.com/LOSRC/emdash-plugin-shopify) - Worker-owned Shopify cart (no JS) plus product-sync admin (`@losrc/emdash-plugin-shopify`) / Shopify：Worker 购物车（无需 JS）与产品同步 · ★1 · forks 0 · updated 2026-11-10
- [emdash-stripe (welbinator)](https://github.com/welbinator/emdash-stripe) - Stripe-powered ecommerce plugin / Stripe 电商插件 · ★0 · forks 0 · updated 2026-11-16
- [RedeemID](https://github.com/webmultipliers/redeemid-emdash) - Shopify storefront, cart, checkout, accounts, and paywalls (`@redeemid/emdash`) / Shopify 店面、结账、会员与付费墙 · ★1 · forks 0 · updated 2026-12-15
- [emdash-memberships](https://github.com/ryanedick/emdash-membership) - Magic-link members, Stripe plans, trials, coupons, revenue reports / 会员：魔法链接、Stripe 套餐、试用、优惠券与收入报表 · ★0 · forks 0 · updated 2026-11-11
- [emdash-plugin-paystack](https://github.com/alexasomba/emdash-plugin-paystack) - Sandboxed Paystack checkout for DashCommerce Core (`emdash-plugin-paystack`) / DashCommerce 的 Paystack 沙箱结账 · ★1 · forks 0 · updated 2026-11-22
- [Niaga Commerce](https://github.com/baguskto/emdash-niaga-commerce) - Indonesia store: products, variants, stock, cart, checkout, orders (`emdash-niaga-commerce`) / 印尼电商：商品、规格、库存、购物车与结账 · ★0 · forks 0 · updated 2026-12-02
- [Niaga Payments Mayar](https://github.com/baguskto/emdash-niaga-payment-mayar) - Mayar QRIS, virtual accounts, and e-wallets for Niaga (`emdash-niaga-payment-mayar`) / Niaga 的 Mayar 支付（QRIS、VA、电子钱包） · ★0 · forks 0 · updated 2026-12-02
- [Niaga Shipping Biteship](https://github.com/baguskto/emdash-niaga-shipping-biteship) - Biteship live courier rates, booking, labels, and tracking (`emdash-niaga-shipping-biteship`) / Niaga 的 Biteship 物流（运费、下单、面单、轨迹） · ★0 · forks 0 · updated 2026-12-02
- [Niaga Autoprint](https://github.com/baguskto/emdash-niaga-autoprint) - Shipping labels, invoices, and packing slips on a thermal printer (`emdash-niaga-autoprint`) / 面单/发票/装箱单自动打印 · ★0 · forks 0 · updated 2026-12-02
- [Crossly](https://github.com/crossly-dev/crossly-emdash) - Embed live Crossly listings (`crossly-emdash`, [docs](https://crossly.net/docs/ref-embeds)) / 嵌入 Crossly 在售房源 · ★0 · forks 0 · updated 2026-11-30
- [emdash-plugin-plandalf](https://github.com/plandalf/emdash-plugin-plandalf) - Editor blocks for a Plandalf buy button, inline checkout or countdown timer ([guide](https://plandalf.com/docs/websites/emdash))
- [Signifyd (DinkusKit)](https://github.com/dinkuskit/signifyd) - Signifyd v3 fraud screening and chargeback guarantee for DinkusKit stores (`@dinkuskit/signifyd`) / DinkusKit 商店的 Signifyd 欺诈筛查与拒付保障
- [emdash-stripe (livspect)](https://github.com/livspect/emdash-stripe) - Stripe Checkout, Payment Intents, and subscriptions from CMS entries (`@livspect/emdash-stripe`) / 按内容条目收款（Checkout、Payment Intents、订阅）

### Engagement & Social / 互动与社交

- [emdash-rating](https://github.com/99points/emdash-rating) - Star ratings for posts and pages ([marketplace](https://emdashcms.org/plugins/emdash-rating)) / 文章与页面星级评分 · ★0 · forks 0 · updated 2026-04-09
- [emdash-social-sharing](https://github.com/masonjames/emdash-social-sharing) - Privacy-light social sharing controls / 轻量且注重隐私的社交分享 · ★0 · forks 0 · updated 2026-05-12
- [emdash-plugin-social-embed](https://github.com/marcusbellamyshaw-cell/emdash-plugin-social-embed) - Paste-URL social embeds via server-side oEmbed (10 platforms) / 粘贴 URL 即可嵌入社交内容（服务端 oEmbed，10 个平台） · ★4 · forks 0 · updated 2026-10-18
- [emdash-plugin-engagement](https://github.com/marcusbellamyshaw-cell/emdash-plugin-engagement) - Publish/reply digests + comment gamification (points, badges, leaderboard) / 发布/回复摘要 + 评论游戏化（积分、徽章、排行榜） · ★2 · forks 0 · updated 2026-10-18
- [emdash-plugin-shoebox](https://github.com/marcusbellamyshaw-cell/emdash-plugin-shoebox) - Community photo/story submissions with admin review queue / 社区照片/故事投稿 + 后台审核队列 · ★1 · forks 0 · updated 2026-10-18
- [emdash-to-buffer-plugin](https://github.com/devjusty/emdash-to-buffer-plugin) - Send blog posts to Buffer / 将博客文章发送到 Buffer · ★0 · forks 1 · updated 2026-12-15
- [emdash-plugin-social-share](https://github.com/drateberry/emdash-plugin-social-share) - Auto-share content to X, Bluesky, and Mastodon / 自动分享内容到 X、Bluesky、Mastodon · ★0 · forks 0 · updated 2026-10-08
- [bible-emdash-plugin](https://github.com/midvash/bible-emdash-plugin) - Auto-link Bible references with hover tooltips (EN/PT/ES) / 自动识别圣经经文链接，悬停显示提示（英/葡/西） · ★0 · forks 0 · updated 2026-12-03
- [emdash-author-box](https://github.com/masonjames/emdash-author-box) - Production-ready author box / 生产级作者信息框 · ★0 · forks 0 · updated 2026-06-11
- [action-pages](https://github.com/adpena/action-pages) - Campaign action pages: petitions, fundraising, GOTV, signups / 竞选/活动行动页：请愿、筹款、动员投票、报名 · ★3 · forks 0 · updated 2026-04-08
- [indieweb-astro](https://github.com/courtneyr-dev/indieweb-astro) - IndieWeb stack for Astro/EmDash: webmentions, IndieAuth, Micropub (`@opensourcetogether/emdash-indieweb`) / Astro/EmDash 的 IndieWeb 栈：webmentions、IndieAuth、Micropub · ★0 · forks 0 · updated 2026-12-10
- [emdash-plugin-social-embeds (siygle)](https://github.com/siygle/emdash-plugin-social-embeds) - Portable Text social embeds: X, Bluesky, YouTube, and more / Portable Text 社交嵌入：X、Bluesky、YouTube 等 · ★0 · forks 0 · updated 2026-09-30
- [emdash-plugin-bluesky-comments](https://github.com/siygle/emdash-plugin-bluesky-comments) - Native comments via Giscus + Bluesky / 基于 Giscus + Bluesky 的原生评论 · ★0 · forks 0 · updated 2026-09-30
- [emdash-plugin-social-comments](https://github.com/siygle/emdash-plugin-social-comments) - Tabbed Giscus + Bluesky comments (successor of emdash-plugin-bluesky-comments) / 分页签 Giscus + Bluesky 评论（接替 bluesky-comments） · ★0 · forks 0 · updated 2026-09-30
- [emdash-to-buffer-plus](https://github.com/shanelord01/emdash-to-buffer-plus) - Share entries to Buffer with per-network fitting, delivery tracking, and an engagement dashboard / 分享到 Buffer：按网络适配、投递追踪与互动看板 · ★0 · forks 0 · updated 2026-10-29
- [emdash-plugin-reactions](https://github.com/toya-mimura/emdash-plugin-reactions) - Per-post reaction buttons (one choice per reader, hashed IP, admin top 10) (`reactions`) / 文章反应按钮（每人一项、哈希 IP、后台 Top 10） · ★1 · forks 0 · updated 2026-10-21
- [emdash-whatsapp-chat](https://github.com/desidashlab/emdash-whatsapp-chat) - WhatsApp chat button with prefilled page context (`wa.me`, no API keys) / WhatsApp 聊天按钮（预填页面上下文，无需 API） · ★1 · forks 0 · updated 2026-10-09
- [emdash-share-buttons](https://github.com/desidashlab/emdash-share-buttons) - Post share buttons (X, LinkedIn, WhatsApp, Bluesky, copy, share sheet) / 文章分享按钮 · ★0 · forks 0 · updated 2026-10-15
- [emdash-announcement-bar](https://github.com/desidashlab/emdash-announcement-bar) - Scheduled site-wide announcement bar with dismiss and custom colors / 可定时全站公告栏（关闭记忆、自定义颜色） · ★0 · forks 0 · updated 2026-10-15
- [emdash-roadmap](https://github.com/wbcomdesigns/emdash-roadmap) - Public product roadmap: vote, suggest ideas, changelog (`@wbcomdesigns/emdash-roadmap`) / 公开产品路线图：投票、提议、更新日志 · ★2 · forks 0 · updated 2026-11-16
- [emdash-polls](https://github.com/wbcomdesigns/emdash-polls) - One-vote polls with live results (`@wbcomdesigns/emdash-polls`) / 每人一票的投票与实时结果 · ★0 · forks 0 · updated 2026-11-16
- [emdash-reviews](https://github.com/wbcomdesigns/emdash-reviews) - Star ratings and moderated reviews for posts, pages, or listings / 星级评分与审核评论 · ★0 · forks 0 · updated 2026-11-16
- [Bluesky Feed](https://github.com/RieTamura/Bluesky-To-EmDash) - Sync your Bluesky posts into an EmDash collection (`bluesky-feed`) / 把 Bluesky 帖子同步进 EmDash 集合 · ★0 · forks 0 · updated 2026-12-16
- [smarter-announcement-bar (patel-dishant)](https://github.com/patel-dishant/emdash-smarter-announcement-bar) - Sandboxed site-wide announcement bar / 沙箱全站公告栏 · ★0 · forks 1 · updated 2026-12-01
- [BulkPublish](https://github.com/azeemkafridi/emdash-bulkpublish) - Share posts to social accounts on publish (`emdash-plugin-bulkpublish`) / 发布时把文章同步到社交账号 · ★0 · forks 0 · updated 2026-11-23
- [Popups](https://github.com/moorage-dev/moorage/tree/main/packages/plugin-popups) - Top bars, slide-ins, popups and in-page boxes using an official Forms form, at most one per visit, waiting for the cookie banner (`@moorage/plugin-popups`) · ★2 · forks 0 · updated 2026-12-16
- [site-notice](https://github.com/raphaelApard/emdash-plugin-site-notice) - Scheduled Markdown announcement banner, admin + MCP (`emdash-plugin-site-notice`) / 可定时 Markdown 全站公告栏 · ★0 · forks 0 · updated 2026-10-31
- [EmDash To Bluesky](https://github.com/RieTamura/EmDash-To-Bluesky) - Share a post on Bluesky once when first published (`bluesky-share`) / 首次发布时同步到 Bluesky · ★0 · forks 1 · updated 2026-12-16
- [emdash-plugin-bluesky (david-macias)](https://github.com/david-macias/emdash-plugin-bluesky) - Embed a Bluesky feed or post (public API, cached) / 嵌入 Bluesky 动态或单帖（公开 API，带缓存） · ★0 · forks 0 · updated 2026-12-16
- [EmDash To Discord](https://github.com/RieTamura/EmDash-To-Discord) - Share a post card to Discord once when first published (`discord-share`) / 首次发布时把卡片发到 Discord · ★0 · forks 0 · updated 2026-12-16
- [Respectify](https://github.com/Respectify/respectify-emdash) - Comment coaching: tell writers what is wrong and let them revise (`@respectify/emdash`, [respectify.ai](https://respectify.ai)) / 评论辅导：指出问题并让作者改后再发 · ★0 · forks 0 · updated 2026-12-17

### Media & Galleries / 媒体与图库

- [emdash-plugin-gallery-images](https://github.com/marcusbellamyshaw-cell/emdash-plugin-gallery-images) - Multi-image photo galleries with media library picker / 多图相册，支持媒体库选择器 · ★4 · forks 0 · updated 2026-10-18
- [emdash-plugin-modern-images](https://github.com/adrianoamalfi/emdash-plugin-modern-images) - WebP/AVIF conversion, responsive srcset, caching, and LCP preload / WebP/AVIF 转换、响应式 srcset、缓存与 LCP 预加载 · ★6 · forks 0 · updated 2026-08-12
- [emdash-plugin-media-gallery](https://github.com/gg3orgiev/emdash-plugin-media-gallery) - Media gallery plugin / 媒体图库插件 · ★1 · forks 0 · updated 2026-08-09
- [emdash-syntax-highlighter](https://github.com/masonjames/emdash-syntax-highlighter) - Portable Text syntax highlighting / Portable Text 语法高亮 · ★3 · forks 0 · updated 2026-05-12
- [emdash-plugin-highlightjs](https://github.com/adrianoamalfi/emdash-plugin-highlightjs) - Highlight.js code blocks: themes, dark/light, copy button / Highlight.js 代码块（主题、深色/浅色、一键复制） · ★3 · forks 0 · updated 2026-08-12
- [emdash-plugin-code-block-pro](https://github.com/jimiryquai/emdash-plugin-code-block-pro) - Shiki code blocks: copy, line numbers, line highlight, themes / Shiki 代码块（复制、行号、行高亮、主题） · ★0 · forks 0 · updated 2026-11-13
- [emdash-plugin-stl-viewer](https://github.com/ebootheee/emdash-plugin-stl-viewer) - Interactive 3D STL/3MF previews in Portable Text / Portable Text 中的交互式 STL/3MF 三维预览 · ★2 · forks 0 · updated 2026-05-22
- [emdash-plugin-auto-cover](https://github.com/tableau-China/emdash-plugin-auto-cover) - Auto-generate post cover images via Tencent Hunyuan AI / 基于腾讯混元 AI 自动生成文章封面 · ★0 · forks 0 · empty
- [emdash-plugin-gallery-grid (feronera)](https://github.com/feronera/emdash-plugin-gallery-grid) - Drag-and-drop thumbnail grid field widget for image-array JSON fields / 图片数组 JSON 字段的拖拽缩略图网格组件 · ★0 · forks 0 · updated 2026-08-03
- [emdash-plugin-neodb](https://github.com/ann61c/emdash-plugin-neodb) - NeoDB cards and a books/movies/music shelf / NeoDB 书影音卡片与 shelf · ★0 · forks 0 · updated 2026-10-01
- [emdash-blog-imgbed](https://github.com/llovely45/emdash-blog-imgbed) - Upload-only image-bed media provider (`@llovely45/emdash-blog-imgbed`) / 图床媒体库（仅上传） · ★0 · forks 0 · updated 2026-09-11
- [emdash-base64img-plugin](https://github.com/KazukiMiyazato2021/emdash-base64img-plugin) - Store images as base64 WebP data URLs in D1/SQLite (no R2) / 图片存为 base64 WebP（D1/SQLite，无需对象存储） · ★0 · forks 0 · updated 2026-12-05
- [emdash-media-unsplash](https://github.com/danielnv18/emdash-media-unsplash) - Native Unsplash media provider for the EmDash picker / Unsplash 媒体库提供商 · ★0 · forks 0 · updated 2026-10-29
- [emdash-dynamic-qr](https://github.com/nookeshkarri7/emdash-dynamic-qr) - Dynamic QR codes with style presets, live preview, and scan analytics / 动态二维码：样式预设、实时预览与扫码统计 · ★1 · forks 0 · updated 2026-10-05
- [emdash-plugin-r2-variants](https://github.com/rjstech2020/emdash-plugin-r2-variants) - Resize images once, store variants in R2, serve `srcset` without per-request transforms / 图片一次缩放存 R2，用 srcset 提供变体 · ★4 · forks 0 · updated 2026-10-17
- [emdash-plugin-image-optimizer (Yarnadori)](https://github.com/Yarnadori/emdash-plugin-image-optimizer) - Convert uploads to WebP/AVIF while keeping originals / 上传图转 WebP/AVIF（保留原图） · ★0 · forks 0 · updated 2026-10-13
- [emdash-smallpics](https://github.com/SmallPics/emdash-smallpics) - Small Pics image CDN and transforms for EmDash / Small Pics 图床 CDN 与变换 · ★0 · forks 0 · updated 2026-10-19
- [Auto Thumbnail](https://github.com/RieTamura/Auto-Thumbnail) - Thumbnail design for posts without an image (drawn by Post To EmDash) (`auto-thumbnail`) / 无图文章的缩略图设计（需 Post To EmDash 绘制） · ★0 · forks 0 · updated 2026-12-16
- [emdash-popcase](https://github.com/harryxu/emdash-popcase) - Image/video lightbox with zoom, captions, EXIF, and YouTube ([demo](https://my-emdash-site.harryzhxu.workers.dev/posts/popcase-demo)) / 图片/视频灯箱：缩放、说明、EXIF、YouTube · ★1 · forks 0 · updated 2026-10-26
- [emdash-plugin-r2 (azydeco)](https://github.com/azydeco/emdash-plugin-r2) - Sandboxed access to images in a Cloudflare R2 bucket (`@azydeco/emdash_plugin_r2_asset_access`) / 沙箱读取 Cloudflare R2 图片 · ★0 · forks 0 · updated 2026-12-09
- [Revid](https://github.com/revid-ai/emdash-plugin-revid) - Turn posts into short videos for TikTok / Reels / Shorts (`revid`) / 把文章做成短视频 · ★0 · forks 0 · updated 2026-11-10
- [All SVG Icons](https://github.com/Amitind/emdash-allsvgicons) - Search 416k+ SVG icons and fetch SVG server-side (`emdash-plugin-allsvgicons`) / 搜索 41 万+ SVG 图标并服务端拉取 · ★0 · forks 0 · updated 2026-11-01
- [emdash-media-editor](https://github.com/joyce5438/emdash-media-editor) - Edit image alt text and captions from one admin page / 后台集中编辑图片 alt 与说明 · ★0 · forks 0 · updated 2026-11-04
- [emdash-images](https://github.com/NimitzUA/emdash-images) - Server-side image pipeline: Astro service, Picture/PT image/gallery, cache warm-up (`@nimitzua/emdash-images`) / 服务端图片管线（Astro、Picture、缓存预热） · ★0 · forks 0 · updated 2026-11-04
- [emdash-plugin-picture (NodeArt)](https://github.com/NodeArt/emdash-plugin-picture) - Responsive `<picture>` catalog with AVIF/PNG variants (`@nodeart/emdash-plugin-picture`) / 响应式 picture 图库（AVIF/PNG 变体） · ★0 · forks 0 · updated 2026-11-28
- [emdash-plugin-retouche](https://github.com/wallforfry/emdash-plugin-retouche) - Retouch phone photos of drawings: white paper, contrast, sensible size / 修整手绘手机照片（白底、对比度、尺寸） · ★0 · forks 0 · updated 2026-12-03
- [R2 Files (gatilab)](https://github.com/gatilab/emdash-r2-files) - R2 media provider for ZIP/DOCX/CSV and sanitized SVG (`@gatilab/emdash-r2-files`) / R2 文件库：ZIP/DOCX/CSV 与消毒 SVG · ★0 · forks 0 · updated 2026-12-01
- [emdash-plugin-media-rotation](https://github.com/azydeco/emdash-plugin-media-rotation) - Schedule media replacements by date range (`@azydeco/emdash-plugin-media-rotation`) / 按日期范围轮换媒体 · ★0 · forks 0 · updated 2026-12-09
- [three.ws 3D Embeds](https://github.com/nirholas/emdash-plugin-three-ws) - Embed three.ws 3D agents, GLB models, and Solana token scenes (`three-ws`) / 嵌入 three.ws 3D Agent、GLB 与 Solana 场景 · ★2 · forks 2 · updated 2026-12-21
- [ReelBoost](https://github.com/nesmachny/emdash-reelboost) - Corner video bubble that opens into a player (`emdash-reelboost`) / 角落视频气泡，点开成播放器 · ★0 · forks 0 · updated 2026-12-13
- [emdash-mapbox](https://github.com/bytecore-dev/emdash-mapbox-plugin) - Sandboxed Mapbox GL JS map on a page (`@bytecore-dev/emdash-mapbox`) / 沙箱 Mapbox 地图 · ★0 · forks 0 · updated 2026-12-20
- [emdash-plugin-image-upscale](https://github.com/diogoascarneiro/emdash-plugin-image-upscale) - AI-upscale small media-library images and swap them into posts / 用 AI 放大媒体库小图并替换进文章 · ★0 · forks 0 · updated 2026-12-18
- [emdash-plugin-lightbox (Emrekt-Dev)](https://github.com/Emrekt-Dev/emdash-plugin-lightbox) - Open images in a lightbox with gallery navigation (`emdash-plugin-lightbox`) / 图片灯箱（相册导航）
- [Image Studio](https://github.com/Emrekt-Dev/emdash-plugin-mesh-gradient) - Featured-image designer: gradients, photos, line and dot overlays (`emdash-plugin-mesh-gradient`) / 特色图设计：渐变、照片与线条点阵
- [emdash-storage-manager](https://github.com/adinata-id/emdash-storage-manager) - Move media between local disk and S3-compatible storage from admin (`emdash-storage-manager`) / 后台在本地磁盘与 S3 兼容存储间搬迁媒体

### Content, Fields & Editor / 内容、字段与编辑器

- [emdash-fields](https://github.com/bnomei/emdash-fields) - Structured JSON fields: object, structure, link, choices / 结构化 JSON 字段（对象、结构体、链接、选项） · ★9 · forks 0 · updated 2026-10-09
- [emdash-blocks](https://github.com/bnomei/emdash-blocks) - JSON block-list field widget with visibility state / JSON 区块列表字段（含可见性状态） · ★6 · forks 0 · updated 2026-10-09
- [emdash-bento](https://github.com/bnomei/emdash-bento) - Bento grid field widget using nested blocks / Bento 网格字段（嵌套区块） · ★4 · forks 0 · updated 2026-10-09
- [emdash-actions](https://github.com/bnomei/emdash-actions) - Action buttons for fields and dashboards / 字段与仪表盘操作按钮 · ★2 · forks 0 · updated 2026-10-09
- [emdash-plugin-blocks](https://github.com/dennisklappe/emdash-plugin-blocks) - Key/value copy fields with hidden lookup keys / 键值文案字段（含隐藏查找键） · ★0 · forks 0 · updated 2026-06-23
- [emdash-plugin-stars](https://github.com/dennisklappe/emdash-plugin-stars) - Star rating field widget for integer fields / 整型字段星级评分组件 · ★0 · forks 0 · updated 2026-06-23
- [blocks](https://github.com/dinkuskit/blocks) - Section-block library for composing whole pages in admin / 后台整页拼装用的区块组件库 · ★0 · forks 0 · updated 2026-10-25
- [emdash-table-of-contents](https://github.com/masonjames/emdash-table-of-contents) - TOC for Portable Text with Astro components / Portable Text 目录（含 Astro 组件） · ★0 · forks 0 · updated 2026-05-12
- [emdash-plugin-related-content](https://github.com/markuskiller/emdash-plugin-related-content) - Dynamic related content on public detail pages / 公开详情页的动态相关内容 · ★0 · forks 0 · updated 2026-08-12
- [emdash-plugin-reading-time](https://github.com/nozo-moto/emdash-plugin-reading-time) - Reading time plugin / 阅读时长插件 · ★0 · forks 0 · updated 2026-04-08
- [spark-emdash](https://github.com/dimitrisurber/spark-emdash) - Admin UX upgrades: wider modals, multi-column fields, illustration previews / 后台体验增强（更宽弹窗、多列字段、插图预览） · ★2 · forks 0 · updated 2026-05-24
- [empixel-builder](https://github.com/tiberiugabriel/empixel-builder) - Visual page builder for EmDash and Astro (WIP) / EmDash / Astro 可视化页面构建器（开发中） · ★2 · forks 0 · updated 2026-05-25
- [EmCanvas](https://github.com/emcanvas/emcanvas) - Visual page builder for EmDash CMS / EmDash 可视化页面构建器 · ★1 · forks 0 · updated 2026-04-23
- [Galley](https://github.com/raybasedev/galley) - Runtime-authored Liquid block templates for EmDash / Astro / 支持运行时编写的 Liquid 区块模板 · ★0 · forks 0 · updated 2026-06-27
- [plugin-rotating-tagline](https://github.com/jms42/plugin-rotating-tagline) - Rotates the site tagline from a configurable list / 按配置列表轮换站点标语 · ★0 · forks 0 · updated 2026-11-25
- [emdash-page-list](https://github.com/masonjames/emdash-page-list) - Collection- and menu-backed page lists (Portable Text block + Astro component) / 基于集合与菜单的页面列表（Portable Text 区块 + Astro 组件） · ★1 · forks 0 · updated 2026-06-11
- [emdash-reading-time (MasonJames)](https://github.com/masonjames/emdash-reading-time) - Reading-time badge: Portable Text block, Astro component, and sitewide defaults / 阅读时长徽章：Portable Text 区块、Astro 组件与全站默认值 · ★0 · forks 0 · updated 2026-06-11
- [emdash-simple-history](https://github.com/masonjames/emdash-simple-history) - Lightweight content activity history (admin page + dashboard widget) / 轻量内容变更历史（后台页 + 仪表盘小组件） · ★1 · forks 0 · updated 2026-09-30
- [hello-dolly-emdash](https://github.com/hetfirma/hello-dolly-emdash) - Hello Dolly-style demo plugin: dashboard widget and settings page / Hello Dolly 风格示例插件：仪表盘小组件与设置页 · ★0 · forks 0 · updated 2026-04-02
- [emdash-plugin-tabler-icons](https://github.com/wenke-studio/emdash-plugin-tabler-icons) - Tabler Icons Portable Text block with searchable picker (native Astro SVG) / Tabler Icons Portable Text 区块（可搜索选择器，原生 Astro SVG） · ★0 · forks 0 · updated 2026-08-08
- [emdash-plugin-bulk-upload](https://github.com/afonsojramos/emdash-plugin-bulk-upload) - Admin drag-and-drop bulk upload: draft entries, optional translations, month-year widget / 后台拖拽批量上传：草稿条目、可选翻译、年月字段组件 · ★0 · forks 0 · updated 2026-10-04
- [emdash-plugin-puck](https://github.com/markoinla/emdash-plugin-puck) - Puck visual editor as a json field widget with public rendering / Puck 可视化编辑器（json 字段组件 + 前台渲染） · ★3 · forks 0 · updated 2026-10-09
- [emdash-plugin-katex](https://github.com/ibnutoriq/emdash-plugin-katex) - Server-rendered KaTeX math blocks for Portable Text / Portable Text 服务端 KaTeX 公式块 · ★1 · forks 0 · updated 2026-09-27
- [emdash-page-builder](https://github.com/undefined-charity/emdash-page-builder) - On-page word-processor editing in the live site's own styles / 前台所见即所得：按站点样式就地编辑 · ★0 · forks 0 · updated 2026-10-01
- [origin-emdash-tabs](https://github.com/stephanedemotte/origin-emdash-tabs) - Native editor tabs: group a collection's fields (nothing stored) / 后台编辑器字段分页签（不落库） · ★0 · forks 0 · updated 2026-12-16
- [origin-emdash-cards](https://github.com/stephanedemotte/origin-emdash-cards) - Craft-style repeater cards with slide-out editing / Craft 风格卡片式 repeater（侧滑编辑） · ★0 · forks 0 · updated 2026-10-06
- [origin-emdash-uniq](https://github.com/stephanedemotte/origin-emdash-uniq) - Singleton collections: one entry per locale for Home/About-style pages / 单例集合：每个语言一条（首页/关于页） · ★0 · forks 0 · updated 2026-09-28
- [emdash-cms-sheet-to-table](https://github.com/alamriku/emdash-cms-sheet-to-table) - Live searchable/sortable tables from Google Sheets (`emdash-plugin-sheet-table`) / 把 Google 表格变成可搜索可排序表格 · ★0 · forks 0 · updated 2026-10-11
- [emdash-document-revisions](https://github.com/benbalter/emdash-document-revisions) - Versioned private files in R2 with permission-checked permalinks (WP Document Revisions port) / R2 私有文档版本管理（WP Document Revisions 移植） · ★0 · forks 0 · updated 2026-12-21
- [emdash-content-blocks](https://github.com/gatilab/emdash-content-blocks) - Editorial Portable Text blocks: FAQ, callout, review, comparison (`@gatilab/emdash-content-blocks`) / 编辑向 Portable Text 区块：FAQ、callout、评测、对比 · ★0 · forks 0 · updated 2026-11-07
- [emdash-dynamic-dates](https://github.com/gatilab/emdash-dynamic-dates) - Render-time date shortcodes (`[year]`, `[age]`, countdowns) (`@gatilab/emdash-dynamic-dates`) / 渲染时日期短代码（年份、年龄、倒计时） · ★0 · forks 0 · updated 2026-11-07
- [emdash-plugin-custom-404](https://github.com/azydeco/emdash-plugin-404) - Editors configure the public 404 page from admin (`@azydeco/emdash-plugin-custom-404`) / 后台配置站点 404 页面 · ★0 · forks 0 · updated 2026-12-09
- [EmVB](https://github.com/PerkyZZ999/EmVB) - Visual page builder for EmDash admin (`@perkyzz/emvb`) / EmDash 可视化页面构建器 · ★54 · forks 6 · updated 2026-12-18
- [emdash-plugin-math](https://github.com/AK-103U/emdash-plugin-math) - Server-rendered KaTeX LaTeX in native Astro (`@ak-103u/emdash-plugin-math`) / 服务端 KaTeX 公式渲染（原生 Astro） · ★0 · forks 0 · updated 2026-10-08
- [emdash-typographer](https://github.com/ravalkrushna1/emdash-typographer) - Preview-before-apply typography fixes (quotes, dashes, ellipses, spacing) / 预览后应用的排版修正（引号、破折号、省略号、空格） · ★0 · forks 0 · updated 2026-10-09
- [emdashcms-visual-builder](https://github.com/HaroonChelsea/emdashcms-visual-builder) - GrapesJS visual page/header/footer builder (`@mhar00n/emdashcms-visual-builder`) / GrapesJS 可视化页面与页眉页脚构建器 · ★2 · forks 1 · updated 2026-10-08
- [Builderdash](https://github.com/lickybuay/builderdash) - Elementor-style visual page builder (alpha) (`@lickybuay/builderdash`) / Elementor 风格可视化页面构建器（alpha） · ★1 · forks 0 · updated 2026-10-09
- [emdash-visual-editor](https://github.com/DavesAgenda/emdash-visual-editor) - Side-by-side visual page editor: click a section, edit settings live / 左右分栏可视化页面编辑器 · ★1 · forks 0 · updated 2026-10-16
- [emdash-table-of-contents (desidashlab)](https://github.com/desidashlab/emdash-table-of-contents) - Auto TOC from H2–H4 with jump links and current-section highlight / 从标题自动生成目录（跳转与当前章节高亮） · ★0 · forks 0 · updated 2026-10-15
- [Kerna](https://github.com/kodlabstdio/kerna) - Agent-first page builder: compose pages from a design system, reviewer approves (early) / Agent 优先页面构建器（设计系统 + 审核，早期）
- [EmDash Featured Post](https://github.com/joyce5438/emdash-Featured-Post) - Pick homepage featured posts from the post editor (`emdash-featured-post`) / 在文章编辑器中选择首页精选文章 · ★1 · forks 0 · updated 2026-11-04
- [emdash-plugin-site-blocks](https://github.com/Ariadne-Ops/emdash-plugin-site-blocks) - Drupal-style region blocks with show/hide path rules / Drupal 风格区域区块（路径显示/隐藏规则） · ★0 · forks 0 · updated 2026-11-01
- [emdash-plugin-page-builder (jimiryquai)](https://github.com/jimiryquai/emdash-plugin-page-builder) - Versioned block types and Astro components on EmDash fields / 版本化区块类型与 Astro 组件 · ★0 · forks 0 · updated 2026-11-13
- [Folio](https://github.com/couponzania/emdash-folio) - 13 editor blocks and 13 chart types as accessible HTML (`emdash-folio`) / 13 种文章区块与图表（服务端 HTML） · ★1 · forks 0 · updated 2026-11-05
- [emdash-product-box](https://github.com/gatilab/emdash-product-box) - Affiliate product box + Product JSON-LD, optional Amazon pricing (`@gatilab/emdash-product-box`) / 联盟商品框与 JSON-LD（可选 Amazon 价格） · ★0 · forks 0 · updated 2026-11-07
- [emdash-footnotes](https://github.com/gatilab/emdash-footnotes) - Portable Text / `[fn]` footnotes with hover previews (`@gatilab/emdash-footnotes`) / 脚注：上标、悬停预览与文末列表 · ★0 · forks 0 · updated 2026-11-07
- [emdash-randomizer](https://github.com/alexlmiller/emdash-randomizer) - Uncached `/random` redirects to a published post (`emdash-plugin-randomizer`) / 随机跳转到已发布文章 · ★0 · forks 0 · updated 2026-12-19
- [Narkis headshot photographers](https://github.com/SignedAdam/emdash-plugin-narkis) - Insert local headshot photographers from the Narkis directory (`headshot-photographers`) / 从 Narkis 目录插入本地头像摄影师 · ★0 · forks 0 · updated 2026-11-02
- [Motoyomi](https://github.com/LLL-development/motoyomi) - Local Japanese internal-link suggestions in the editor (WP + EmDash) / 日语内部链接候选（本地，不外发正文） · ★0 · forks 0 · updated 2026-11-16
- [emdash-revision](https://github.com/noelserdna/emdash-revision) - Editorial review: anchored comments, AI fixes, second pass, then publish / 编辑审校：锚定批注、AI 修改、二审后发布 · ★0 · forks 0 · updated 2026-11-23
- [Content Approval](https://github.com/moorage-dev/moorage/tree/main/packages/plugin-approvals) - Publish becomes a request a second person approves or sends back with a note, including changes made over MCP (`@moorage/plugin-approvals`, [registry](https://plugins.emdashcms.com/plugins/@moorage.dev/approvals)) · ★2 · forks 0 · updated 2026-12-16
- [Layervale](https://github.com/Layervale-page-builder/layervale) - Native drag-and-drop visual page builder for EmDash admin (`layervale`) / 原生可视化拖拽页面构建器 · ★0 · forks 0 · updated 2026-11-24
- [Training CTA Card](https://github.com/mandeeps207/elec-training-training-cta-card) - Training-resource and call-to-action card block (`training-cta-card`) / 培训资源与 CTA 卡片区块 · ★0 · forks 0 · updated 2026-11-21
- [emdash-plugin-reading-progress-bar](https://github.com/david-macias/emdash-plugin-reading-progress-bar) - Tiny floating article progress bar, no tracking / 文章阅读进度条（无追踪） · ★0 · forks 0 · updated 2026-12-16
- [Duplicate Entry](https://github.com/haradacreate-cloud/emdash-duplicate-entry) - Duplicate an entry as a draft, including fields, taxonomy, and media (`duplicate-entry`) / 一键复制条目为草稿（字段、分类、媒体） · ★0 · forks 0 · updated 2026-12-02
- [EmDash Builder](https://github.com/aburtocampos/emdash-builder) - Lightweight visual page builder in admin (`@aburto/emdash-builder`, MVP) / 轻量可视化页面构建器（MVP） · ★0 · forks 0 · updated 2026-11-29
- [emdash-firmendaten](https://github.com/Seitzdominik/emdash-firmendaten) - Company legal data, hours, FAQ, and JSON-LD with `{undt.*}` placeholders (`emdash-firmendaten`) / 企业必填信息、营业时间、FAQ 与 JSON-LD 占位符 · ★0 · forks 0 · updated 2026-12-20
- [emdash-plugin-footnotes](https://github.com/stijn/emdash-plugin-footnotes) - Editor footnote button, auto-numbering, and notes beside the text (`emdash-plugin-footnotes`) / 编辑器脚注按钮、自动编号与文旁注释 · ★0 · forks 0 · updated 2026-12-14
- [EmDash Personalization](https://github.com/ianchouinard/emdash-personalization) - Rule-based audience rules, block variations, and previews (`@ianchouinard/emdash-personalization`) / 按受众规则切换区块并预览

### Accessibility, Privacy & Security / 无障碍、隐私与安全

- [emdash-plugin-cookie-consent](https://github.com/adrianoamalfi/emdash-plugin-cookie-consent) - Cookie consent banner with category opt-in and admin settings / Cookie 同意横幅（分类授权 + 后台配置） · ★4 · forks 0 · updated 2026-08-12
- [emdash-plugin-a11y](https://github.com/Full-Stack-Tech/emdash-plugin-a11y) - WCAG 2.2 AA accessibility linting and author-time scorecard / WCAG 2.2 AA 无障碍检查与编辑时评分卡 · ★1 · forks 0 · updated 2026-07-13
- [EmPrivacy](https://github.com/EmPlugins/EmPrivacy) - Privacy plugin for EmDash / EmDash 隐私插件 · ★0 · forks 0 · updated 2026-11-14
- [emdash-captcha](https://github.com/Dullaz/emdash-captcha) - CAPTCHA / bot protection with pluggable providers (Turnstile first) / 验证码 / 反机器人（可插拔提供商，优先 Turnstile） · ★0 · forks 0 · updated 2026-06-23
- [emdash-plugin-ai-comment-moderation](https://github.com/jimiryquai/emdash-plugin-ai-comment-moderation) - AI comment moderation via Cloudflare Workers AI / 基于 Workers AI 的评论审核 · ★1 · forks 0 · updated 2026-11-13
- [rankshield-emdash](https://github.com/jamie888-Elite/rankshield-emdash) - RankShield security: behavioral fingerprinting, bot detection, CTR protection / RankShield 安全防护：行为指纹、机器人检测、CTR 防护 · ★0 · forks 0 · updated 2026-04-05
- [plugin-emdash-sensitive-data-leak](https://github.com/sunak-tech/plugin-emdash-sensitive-data-leak) - Blocks save when sensitive patterns (API keys, tokens, emails, etc.) are detected / 检测到敏感信息（API key、token、邮箱等）时阻止保存 · ★0 · forks 0 · updated 2026-09-22
- [emdash-preflight](https://github.com/jammaru/emdash-preflight) - Deterministic publish gate: observe or block before content goes live (`@jammaru.com/preflight`) / 发布前门禁：观察或拦截（确定性规则，无 AI） · ★2 · forks 0 · updated 2026-09-30
- [ChangeWard](https://github.com/mirza-rizvi/ChangeWard) - Log content changes, watch protected pages, and block risky publishes (including MCP) / 记录内容变更、监控受保护页面、拦截高风险发布 · ★0 · forks 0 · updated 2026-10-20
- [emdash-plugin-ai-alt-text](https://github.com/DavidPivert/emdash-plugin-ai-alt-text) - Claude-written image alt text in each entry's language (WCAG 1.1.1) / 按条目语言用 Claude 生成图片 alt · ★0 · forks 1 · updated 2026-10-17
- [emdash-cookie-consent (desidashlab)](https://github.com/desidashlab/emdash-cookie-consent) - Cookie banner with category blocking, Consent Mode v2, and consent records / Cookie 横幅：分类拦截、Consent Mode v2 与同意记录 · ★0 · forks 0 · updated 2026-10-09
- [emdash-crowdsec](https://github.com/shanelord01/emdash-crowdsec) - CrowdSec LAPI alerts, bans, and top threats in EmDash admin / 后台展示 CrowdSec LAPI 告警、封禁与高威胁 · ★0 · forks 0 · updated 2026-10-16
- [Accessibility Toolkit](https://github.com/susheel250/accessibility-toolkit) - WCAG 2.2 AA / ADA visitor widget: contrast, text size, motion, profiles / 访客无障碍工具条（对比度、字号、动效、预设） · ★0 · forks 0 · updated 2026-11-02
- [emdash-nospam](https://github.com/apsulis/emdash-nospam) - CAPTCHA-free form anti-spam: timing token, honeypot, per-IP rate limit (`@apsulis/emdash-nospam`) / 无验证码表单反垃圾（时序令牌、蜜罐、按 IP 限流） · ★0 · forks 0 · updated 2026-10-20
- [site-gate](https://github.com/molyinc/emdash-plugin-site-gate) - Site-wide password lock or server-side 503 maintenance gate / 全站密码锁或服务端 503 维护门禁 · ★0 · forks 0 · updated 2026-11-06
- [Privacy Choices (tagperfect)](https://github.com/tagperfect/emdash-plugin-consent) - Cookie banner, Consent Mode v2, and consent-gated GTM/GA4/Meta (`@tagperfect/emdash-plugin-consent`) / Cookie 横幅、Consent Mode v2 与按同意加载标签 · ★0 · forks 0 · updated 2026-12-02
- [emdash-privacy](https://github.com/theweekendprojects/emdash-privacy) - Per-site GDPR/TDDDG cookie consent with c15t, Consent Mode v2, proof in D1 / 站点 Cookie 同意：c15t、Consent Mode v2、证据存 D1 · ★0 · forks 0 · updated 2026-11-26
- [Edge Watch](https://github.com/ilicfilip/edge-watch) - Unofficial Cloudflare WAF blocked-request viewer in admin (`emdash-plugin-edge-watch`) / 非官方：在后台查看 Cloudflare 拦截了什么及原因 · ★0 · forks 0 · updated 2026-12-08
- [Accessibility+ (directory)](https://github.com/rankplusai/emdash-accessibility-directory) - Rank+ visitor accessibility toolbar for the plugin directory (`emdash-accessibility-directory`, [rankplus.io](https://www.rankplus.io/)) / Rank+ 访客无障碍工具条（插件目录版）
- [Accessibility+ (npm)](https://github.com/rankplusai/emdash-accessibility-npm) - Rank+ visitor accessibility toolbar as a native npm plugin (`@rankplus/emdash-accessibility`) / Rank+ 访客无障碍工具条（npm 原生插件）

### Internationalization / 国际化

- [emdash-i18n](https://github.com/alfgago/emdash-i18n) - Internationalization with REST API, admin UI, and coverage tracking / 国际化（REST API、后台管理与覆盖率追踪） · ★0 · forks 0 · updated 2026-04-06
- [emdash-plugin-i18n-manager-Multilingual](https://github.com/artemcluster/emdash-plugin-i18n-manager-Multilingual) - Multilingual management plugin / 多语言管理插件 · ★5 · forks 0 · updated 2026-04-20
- [Translate-em](https://github.com/6arshid/Translate-em) - Multilingual translation plugin / 多语言翻译插件 · ★0 · forks 0 · updated 2026-04-24
- [emdash-plugin-admin-ja](https://github.com/mammosu/emdash-plugin-admin-ja) - Japanese localization for EmDash admin UI / EmDash 管理后台日语化 · ★0 · forks 0 · updated 2026-04-13
- [emdash-japanese-plugin](https://github.com/Azunyan1111/emdash-japanese-plugin) - Japanese localization for EmDash admin UI (menus, labels, buttons) / EmDash 管理后台日语化（菜单、标签、按钮） · ★0 · forks 0 · updated 2026-04-03
- [LinguaDash](https://github.com/swissky/emdash-plugin-linguadash) - Translation coverage, review, and MT drafts (DeepL / Google / Azure / OpenAI / Workers AI) / 翻译覆盖、审校与机器翻译草稿 · ★1 · forks 1 · updated 2026-11-02
- [spark-emdash-multilingual](https://github.com/dimitrisurber/spark-emdash-multilingual) - Companion to spark-emdash: locale switch, translation status, side-by-side editing / spark-emdash 配套：语言切换、翻译状态、对照编辑 · ★0 · forks 0 · updated 2026-05-24
- [EmDash-PT-BR](https://github.com/GabrielChaves-Dev/EmDash-PT-BR) - Brazilian Portuguese translation overlay for the EmDash admin UI / EmDash 后台界面葡语（巴西）翻译 · ★0 · forks 0 · updated 2026-04-12
- [emdash-schema-i18n](https://github.com/NimitzUA/emdash-schema-i18n) - Localize collection/field/block labels in the EmDash admin UI / 后台本地化集合、字段与区块标签 · ★0 · forks 0 · updated 2026-10-18
- [LangRelay](https://github.com/langrelay/emdash) - Push live-page changes to LangRelay for translation (`@langrelay/emdash-plugin`) / 把已发布页变更推到 LangRelay 做翻译 · ★0 · forks 0 · updated 2026-11-07
- [Eventual RSVP Locales](https://github.com/Vermeulen-Solutions/eventual-rsvp-locales) - Translation packs and message runtime for Eventual RSVP plugins (`@vermeulen.solutions/eventual-locales`) / Eventual RSVP 插件的翻译包与消息运行时 · ★0 · forks 0 · updated 2026-12-09
- [plugin-emdash-translator](https://github.com/mohamedelbachir/plugin-emdash-translator) - Field-by-field DeepL translation into other locales / 按字段用 DeepL 翻译到其他语言 · ★0 · forks 0 · updated 2026-12-04
- [emdash-ko](https://github.com/robfold/emdash-ko) - Unofficial Korean admin translation catalog and review (`emdash-ko`) / 非官方后台韩语翻译与校对 · ★0 · forks 0 · updated 2026-12-18

### Integrations & Notifications / 集成与通知

- [emdash-plugin-github-backup](https://github.com/dennisklappe/emdash-plugin-github-backup) - Backup content to a GitHub repo folder on every edit / 每次编辑时备份内容到 GitHub 仓库目录 · ★1 · forks 0 · updated 2026-06-28
- [emdash-plugin-slack](https://github.com/lsngmin/emdash-plugin-slack) - Slack notifications when content is published / 内容发布时发送 Slack 通知 · ★1 · forks 0 · updated 2026-04-21
- [emdash-plugin-twilio-sms](https://github.com/Full-Stack-Tech/emdash-plugin-twilio-sms) - Twilio SMS: broadcasts, opt-out, delivery webhooks, form bridge / Twilio 短信（群发、退订、投递 Webhook、表单桥接） · ★1 · forks 0 · updated 2026-07-13
- [emdash-rss-aggregator](https://github.com/EngDawood/emdash-rss-aggregator) - RSS/Atom aggregator: import and display feeds as content / RSS/Atom 聚合：将订阅源导入并展示为内容 · ★2 · forks 0 · updated 2026-10-31
- [emdash-action-maintenance](https://github.com/bnomei/emdash-action-maintenance) - Maintenance mode for EmDash sites / EmDash 站点维护模式 · ★1 · forks 0 · updated 2026-10-09
- [plugin-troubleshooting](https://github.com/emdash-cms/plugin-troubleshooting) - First-party troubleshooting plugin (object cache and runtime issues) / 官方故障排查插件（对象缓存与运行时问题） · ★0 · forks 0 · updated 2026-07-30
- [emdash-insert-scripts](https://github.com/danielstanica/emdash-insert-scripts) - Inject custom scripts, styles, and HTML into head/body from the admin (native plugin) / 从后台向 head/body 注入脚本、样式与 HTML（原生插件） · ★0 · forks 0 · updated 2026-08-05
- [relink](https://github.com/giffeler/relink) - External link inventory, link checks, and verified Wayback archives (`emdash-plugin-relink`) / 外链盘点、存活检测与 Wayback 归档 · ★1 · forks 0 · updated 2026-12-19
- [EmDash-Github-Content](https://github.com/tas0dev/EmDash-Github-Content) - Import GitHub Markdown into EmDash Portable Text / 从 GitHub Markdown 导入 Portable Text · ★0 · forks 0 · updated 2026-09-25
- [tidysites-platform](https://github.com/4sons/tidysites-platform) - Tidysites `/_tidy/*` routes and publish hooks (`@tideworthy/tidysites-platform`) / Tidysites 平台路由与发布钩子 · ★1 · forks 0 · updated 2026-11-01
- [emdash-discord-notifier](https://github.com/raghuchinnannan/emdash-discord-notifier) - Discord webhooks for publishes, comments, media, and forms ([a2plugins.com](https://a2plugins.com/discord-notifier/)) / Discord 通知：发布、评论、媒体与表单 · ★0 · forks 0 · updated 2026-09-29
- [emdash-plugin-content-link-check](https://github.com/eisbachcode/emdash-plugin-content-link-check) - Scheduled link audit: broken links, dead domains, redirects / 定时链接巡检：死链、失效域名、重定向 · ★0 · forks 0 · updated 2026-09-29
- [emdash-plugin-content-freshness](https://github.com/eisbachcode/emdash-plugin-content-freshness) - Scheduled freshness audit: stale entries, weak SEO, missed schedules / 定时内容保鲜审核：过期条目、弱 SEO、错过的定时发布 · ★0 · forks 0 · updated 2026-09-29
- [Coywolf Pack](https://github.com/coywolf-llc/coywolf-pack) - Cloudflare pack: backups/restore, extra redirects, TOC, downloads, IndexNow (`@coywolf/emdash`) / Cloudflare 功能包：备份恢复、扩展重定向、目录、下载、IndexNow · ★17 · forks 2 · updated 2026-12-21
- [emdash-maintenance-mode](https://github.com/bempensato/emdash-maintenance-mode) - Maintenance / coming-soon page with editor bypass and secret guest links / 维护/即将上线页（编辑可绕过、访客密钥链接） · ★0 · forks 0 · updated 2026-10-06
- [emdash-header-footer-code](https://github.com/jithinsk/emdash-header-footer-code) - Inject analytics, verification tags, chat widgets, CSS/JS into head or body / 向 head/body 注入分析、验证标签、聊天组件与 CSS/JS · ★0 · forks 0 · updated 2026-10-09
- [emdash-plugin-deploy-trigger](https://github.com/leCielEtoile/emdash-plugin-deploy-trigger) - Cron-scheduled deploy hook (e.g. Cloudflare Pages rebuild) / 定时调用部署钩子（如 Cloudflare Pages 重建） · ★0 · forks 0 · updated 2026-12-20
- [emdash-automations](https://github.com/HandyPlugins/emdash-automations) - Trigger/action automations: publish/save webhooks and email (`@handyplugins.co/automations`) / 触发器自动化：发布/保存时 webhook 与邮件 · ★0 · forks 0 · updated 2026-12-01
- [emdash-import](https://github.com/HandyPlugins/emdash-import) - CSV/JSON import into collections as drafts (`@handyplugins.co/import`) / 将 CSV/JSON 导入集合为草稿 · ★1 · forks 0 · updated 2026-12-17
- [edgeever-sync](https://github.com/otscup/edgeever-sync) - Sync EdgeEver memos into EmDash blog posts as drafts / 把 EdgeEver 笔记同步为 EmDash 草稿 · ★0 · forks 0 · updated 2026-10-11
- [SiteGraph](https://github.com/ravalkrushna1/sitegraph) - Living map of pages, internal links, and change-impact (`emdash-plugin-sitegraph`) / 页面与内链依赖图，变更影响预览 · ★0 · forks 0 · updated 2026-10-09
- [emdash-header-footer-code (desidashlab)](https://github.com/desidashlab/emdash-header-footer-code) - Inject GA/GTM/pixels or custom head/body code from admin / 从后台向 head/body 注入 GA、GTM、像素或自定义代码 · ★0 · forks 0 · updated 2026-10-15
- [RSS Feed](https://github.com/RieTamura/RSSFeed-To-EmDash) - Copy RSS/Atom items (YouTube, note, Zenn, Hatena) into a collection (`rss-feed`) / 把 RSS/Atom（YouTube、note、Zenn、Hatena）同步进集合 · ★0 · forks 0 · updated 2026-12-16
- [Simple Code Snippets (epictum)](https://github.com/epictum/emdash-plugin-simple-code-snippets) - One JS/CSS/HTML snippet in `<head>` or before `</body>` from admin / 后台向 head/body 注入一段 JS/CSS/HTML · ★0 · forks 0 · updated 2026-12-08
- [publish-notify](https://github.com/okinako-chan/emdash-plugin-publish-notify) - Discord webhook on publish, update, or unpublish / 发布/更新/取消发布时发 Discord · ★0 · forks 0 · updated 2026-11-03
- [Loggie](https://github.com/unblocklabs-ai/loggie-emdash-plugin) - Read-only Loggie connections and GitHub release notes in admin / 后台只读查看 Loggie 连接与 GitHub Release · ★0 · forks 0 · updated 2026-10-31
- [emdash-link-manager](https://github.com/gatilab/emdash-link-manager) - Branded `/go/` short links, geo targets, click stats (`@gatilab/emdash-link-manager`) / 品牌短链：跳转、分国家、点击统计 · ★0 · forks 0 · updated 2026-11-07
- [emdash-scripts-manager](https://github.com/gatilab/emdash-scripts-manager) - Per-entry and site-wide CSS/JS/head/footer, admins only (`@gatilab/emdash-scripts-manager`) / 按条目与全站注入 CSS/JS/HTML（仅管理员） · ★0 · forks 0 · updated 2026-11-07
- [Notion To EmDash](https://github.com/RieTamura/Notion-To-EmDash) - Publish Notion database pages as posts (`notion-to-emdash`) / 把 Notion 数据库页面发成文章 · ★0 · forks 0 · updated 2026-12-16
- [deed.page](https://github.com/f-o-x11/emdash-plugin-deed-page) - Publish any post or page to a permanent `*.deed.page` URL / 把条目发布到永久 deed.page 地址 · ★0 · forks 0 · updated 2026-10-31
- [modo-liga](https://github.com/noelserdna/emdash-modo-liga) - Fail over Cloudflare sites in Spain during LaLiga blocks (`emdash-modo-liga`) / 西甲封锁期间把站点切到 Netlify 镜像 · ★0 · forks 0 · updated 2026-12-03
- [LeadConnector](https://github.com/hansakoch/emdash-leadconnector) - Share entries to GoHighLevel Social Planner from the editor (`leadconnector`) / 从编辑器把条目发到 GoHighLevel Social Planner · ★0 · forks 0 · updated 2026-11-15
- [Flux Importer](https://github.com/FluxImporter/emdash) - Import CSV, JSON, XML, Excel, and URL feeds with mapping, dry-run, and rollback (`@fluximporter/emdash`) / 导入 CSV/JSON/XML/Excel 与 URL 订阅（映射、试运行、回滚） · ★1 · forks 0 · updated 2026-12-21
- [Kitful](https://github.com/Kitful/emdash-plugin-kitful) - Publish Kitful SEO articles as posts (`kitful`, [docs](https://kitful.ai/docs/integrations/emdash)) / 把 Kitful SEO 文章发成帖子 · ★0 · forks 0 · updated 2026-12-05
- [Agent Gift](https://github.com/MakikoOhashi/emdash-agent-gift) - JSON-LD signpost that hides a gift for visiting AI agents (`agent-gift`, [registry](https://plugins.emdashcms.com/plugins/@makikoohashi.bsky.social/agent-gift)) / 给来访 AI Agent 的 JSON-LD 礼物路标 · ★0 · forks 0 · updated 2026-12-04
- [emdash-markdown-import](https://github.com/BennyThink/emdash-markdown-import) - Import Markdown as editable drafts (`emdash-markdown-import`) / 把 Markdown 导入为可编辑草稿 · ★0 · forks 0 · updated 2026-12-01
- [emdash-plugin-workers-builds](https://github.com/ts-76/emdash-plugin-workers-builds) - Trigger Cloudflare Workers Builds from publication hooks (`emdash-plugin-workers-builds`) / 发布时触发 Cloudflare Workers Builds · ★0 · forks 0 · updated 2026-12-13
- [emdash-plugin-google-calendar](https://github.com/LOSRC/emdash-plugin-google-calendar) - Read a Google Calendar via service account and expose upcoming events (`@losrc/emdash-plugin-google-calendar`) / 用服务账号读取 Google 日历并展示近期活动 · ★0 · forks 0 · updated 2026-12-14
- [emdash-bridge](https://github.com/AnchorGenius/emdash-bridge) - Sandboxed AnchorGenius Bridge Protocol v2 for EmDash (`@anchorgenius/emdash-bridge`) / AnchorGenius Bridge Protocol v2 沙箱插件 · ★0 · forks 0 · updated 2026-12-17
- [EmDash Publisher](https://github.com/Orlinkzz/emdash-publisher) - Publish into EmDash with scoped, revocable tokens (`emdash-publisher`) / 用可撤销的作用域令牌向 EmDash 发稿 · ★0 · forks 0 · updated 2026-12-19
- [emdash-plugin-content-sync](https://github.com/Emrekt-Dev/emdash-plugin-content-sync) - Pull another EmDash site over local, with a backup first (`emdash-plugin-content-sync`) / 拉取另一站点覆盖本地（先备份）
- [emdash-plugin-maintenance-mode (Emrekt-Dev)](https://github.com/Emrekt-Dev/emdash-plugin-maintenance-mode) - Maintenance notice (503) for visitors who are not logged in (`emdash-plugin-maintenance-mode`) / 未登录访客显示维护页（503）

### Learning & Verticals / 学习与垂直领域

- [emdashlearn](https://github.com/emdash-learn/emdashlearn) - Open-source LMS: courses, progress, edge learning / 开源 LMS：课程、学习进度、边缘端学习 · ★7 · forks 0 · updated 2026-07-27
- [dateline-events-plugin](https://github.com/foreztgump/dateline-events-plugin) - Events plugin (research + implementation for EmDash) / 活动 / 事件插件 · ★1 · forks 0 · updated 2026-06-14
- [tcg-emdash-plugins](https://github.com/KURTEcl/tcg-emdash-plugins) - TCG publishing and HUB connectivity plugins / TCG 内容发布与 HUB 连接插件 · ★0 · forks 0 · updated 2026-09-30
- [emdash-plugin-paibao-operator](https://github.com/iPythoning/emdash-plugin-paibao-operator) - Embed Paibao AI Operator (GEO content) console / 嵌入拍宝 AI Operator（GEO 内容）控制台 · ★0 · forks 0 · updated 2026-08-20
- [emdash-injectai](https://github.com/muzammildafedar/emdash-injectai) - RAG support across files / 跨文件 RAG 支持 · ★1 · forks 0 · updated 2026-08-15
- [emdash-learn](https://github.com/emdash-learn/emdash-learn) - Open-source LMS plugin for EmDash CMS (courses, progress) / 开源 LMS 插件（课程与学习进度） · ★2 · forks 0 · updated 2026-11-14
- [emdash-reservations](https://github.com/Lenny606/emdash-reservations) - Reservations plugin monorepo + starter for EmDash / 预订插件 monorepo 与起步模板 · ★0 · forks 0 · updated 2026-07-19
- [eventual](https://github.com/Vermeulen-Solutions/eventual-emdash-sandbox) - Sandboxed events plugin: venues, recurrence, JSON/iCalendar feeds / 沙箱活动插件：场地、重复日程、JSON/iCal 订阅 · ★5 · forks 0 · updated 2026-12-15
- [emdash-lms](https://github.com/tohaitrieu/emdash-lms) - LMS: courses, memberships, quizzes, certificates (`emdash-lms` on npm) / LMS：课程、会员、测验、证书 · ★7 · forks 0 · updated 2026-04-06
- [Listora](https://github.com/wbcomdesigns/emdash-listora) - Directory / listings engine with Block Kit admin (`@wbcomdesigns/listora`) / 目录/列表引擎（Block Kit 后台） · ★2 · forks 0 · updated 2026-11-16
- [KnowX](https://github.com/wbcomdesigns/emdash-knowx) - Searchable knowledge base with article feedback and search reports (`@wbcomdesigns/emdash-knowx`) / 可搜索知识库：文章反馈与检索报表 · ★0 · forks 0 · updated 2026-11-16
- [Readable Resume](https://github.com/supertj/emdash-readable-resume) - Publish a Markdown resume as a Pages collection entry (`readable-resume`) / 把 Markdown 简历发布为页面集合条目 · ★2 · forks 0 · updated 2026-11-15
- [API Indonesia](https://github.com/khmuhtadin/emdash-plugin-api-indonesia) - Indonesian holidays and prayer times (`api-indonesia`) / 印尼节假日与祷告时间 · ★1 · forks 0 · updated 2026-11-08
- [Keyboard Sizes](https://github.com/hlplanet/emdash-keyboard-sizes) - Compare keyboard sizes and desk fit (`keyboard-sizes`) / 键盘尺寸对比与桌面适配 · ★0 · forks 0 · updated 2026-11-02
- [HSA Limits](https://github.com/mavericksolutions7/emdash-hsa-limits) - IRS HSA/HDHP contribution limits widget (`hsa-limits`) / IRS HSA/HDHP 限额小组件 · ★0 · forks 0 · updated 2026-11-01
- [Shift Checklists](https://github.com/TenorOps/emdash-shift-checklists) - Restaurant opening/closing checklists per location (`tenorops-emdash-shift-checklists`) / 餐厅开/闭店检查表 · ★0 · forks 0 · updated 2026-11-01
- [Learnomy](https://github.com/wbcomdesigns/emdash-learnomy) - Free courses, lessons, enrollment, progress, and quizzes (`@wbcomdesigns/learnomy`) / 免费课程：课时、报名、进度与测验 · ★1 · forks 0 · updated 2026-11-16
- [Eventual RSVP Core](https://github.com/Vermeulen-Solutions/eventual-rsvp-core) - Native events: rich text, recurrence, feeds (`@vermeulen.solutions/eventual`) / 原生活动：富文本、重复日程与订阅 · ★5 · forks 0 · updated 2026-12-15
- [Eventual RSVP Registrations](https://github.com/Vermeulen-Solutions/eventual-rsvp-registrations) - Event signup, waitlist, reminders, and door list (`@vermeulen.solutions/eventual-attendance`) / 活动报名：候补、提醒与签到名单 · ★0 · forks 0 · updated 2026-12-15
- [Japan Business Calendar](https://github.com/haradacreate-cloud/emdash-japan-business-calendar) - Japan holidays and shop hours, with `openingHours` JSON-LD (`japan-business-calendar`) / 日本祝日与营业时间（含 openingHours JSON-LD） · ★0 · forks 0 · updated 2026-12-02
- [movies-tv-manager](https://github.com/aflamrip/emdash/tree/main/plugins/movies-tv-manager) - Movies/TV JSON-LD, ElCinema import, and series manager (`@ma3ak/movies-tv-manager`) / 影视 JSON-LD、ElCinema 导入与剧集管理 · ★0 · forks 0 · updated 2026-12-11
- [emdash-plugin-gathering](https://github.com/Work-Right/emdash-plugin-gathering) - Invite-only gatherings: atproto login, waitlist, RSVP form, and broadcasts (`emdash-plugin-gathering`) / 邀请制活动：atproto 登录、候补、报名表与广播 · ★0 · forks 0 · updated 2026-12-20
- [lukurauha shelf](https://github.com/Yusaku01/lukurauha-shelf) - Paged reading shelf for long Markdown (`@lukurauha/shelf`, [docs](https://shelf.lukurauha.me)) / 长文分页阅读架 · ★1 · forks 1 · updated 2026-12-21
- [emdash-events (carnevalecloud)](https://github.com/carnevalecloud/emdash-events) - Headless event management for community sites (`@carnevalecloud/emdash-events`) / 面向社区站点的无头活动管理 · ★0 · forks 0 · updated 2026-12-17
- [Lower League Manager](https://github.com/sbolen/emdash-plugin-lower-league-manager) - Amateur football league data and public display (`emdash-plugin-lower-league-manager`) / 业余足球联赛数据与前台展示 · ★0 · forks 0 · updated 2026-12-20
- [Opening Hours & Closures](https://github.com/Tortoiz-Themes/emdash-opening-hours) - Weekly hours, holidays, open-now status, and Google opening-hours markup (`opening-hours`) / 营业时间、假日、是否营业中与 Google 标记

### Auth & Identity / 认证与身份

- [emdash-auth-provider-password](https://github.com/kalaspuffar/emdash-auth-provider-password) - Email/password authentication provider for EmDash CMS / EmDash 邮箱密码登录提供商 · ★0 · forks 0 · updated 2026-05-12
- [emdash-plugin-password-auth (feronera)](https://github.com/feronera/emdash-plugin-password-auth) - Full email/password admin auth: login, first-admin setup, change, and recovery / 完整邮箱密码后台认证：登录、首个管理员、改密与找回 · ★2 · forks 0 · updated 2026-08-03
- [emdash-better-auth](https://github.com/theweekendprojects/emdash-better-auth) - Email/password + Google/GitHub auth via Better Auth / Better Auth 邮箱密码与社交登录 · ★11 · forks 2 · updated 2026-12-16
- [@hellocoop/emdash](https://github.com/hellocoop/emdash) - Hellō login + OpenID Provider Commands for account lifecycle / Hellō 登录与账号生命周期（OIDC Provider Commands） · ★0 · forks 0 · updated 2026-09-07
- [emdash-auth-discord](https://github.com/leCielEtoile/emdash-auth-discord) - Discord OAuth login gated to a guild, with role sync / Discord OAuth 登录（限定服务器成员并同步角色） · ★2 · forks 0 · updated 2026-12-19
- [emdash-admin-login-classic](https://github.com/marks-zyz/emdash-admin-login-classic) - WordPress-style email/password admin sign-in (passkeys still work) / WordPress 风格后台邮箱密码登录（Passkey 仍可用） · ★1 · forks 0 · updated 2026-12-15
- [auth-atproto-subscriber](https://github.com/publicdomainrelay/auth-atproto-subscriber) - Identity-only Atmosphere/atproto login for Subscribers (`@publicdomainrelay/auth-atproto-subscriber`) / Atmosphere 仅身份登录（Subscriber） · ★0 · forks 0 · updated 2026-11-07
- [emdash-auth-oidc](https://github.com/hogsim/emdash-auth-oidc) - Generic OpenID Connect login (PKCE, JWKS, groups to roles) / 通用 OIDC 登录（PKCE、JWKS、组映射角色） · ★0 · forks 0 · updated 2026-12-05
- [emdash-plugin-password-auth (VUXXE)](https://github.com/VUXXE/emdash-plugin-password-auth) - Two-stage PBKDF2 email/password auth for Workers Free (`emdash-plugin-password-auth`) / 两段 PBKDF2 邮箱密码登录（适配 Workers 免费套餐 CPU） · ★0 · forks 0 · updated 2026-12-10

### Admin UI / 后台界面

- [emdash-admin-theme-classic](https://github.com/marks-zyz/emdash-admin-theme-classic) - wp-admin look for the EmDash admin panel (CSS tokens, no core patch) / 后台 wp-admin 风格主题（纯 CSS，不改核心） · ★0 · forks 0 · updated 2026-12-15
- [emdash-admin-tools](https://github.com/vcode-sh/emdash-admin-tools) - Modular native admin tools, starting with Empty Trash / 模块化原生后台工具（先提供清空回收站） · ★0 · forks 0 · updated 2026-10-20
- [emdash-updater](https://github.com/swissky/emdash-updater) - One-click EmDash update from admin, with undo / 后台一键更新 EmDash（可撤销） · ★47 · forks 1 · updated 2026-12-17
- [pi-durable](https://github.com/dinkuskit/pi-durable) - Serverless Pi Durable agent beside the EmDash site (`@dinkuskit/pi-durable`) / 在站点旁跑 Pi Durable Agent · ★0 · forks 0 · updated 2026-11-30
- [openclaw](https://github.com/dinkuskit/openclaw) - Connect OpenClaw agents to admin with Block Kit approvals (`@dinkuskit/openclaw`) / 把 OpenClaw Agent 接到后台（Block Kit 审批） · ★1 · forks 0 · updated 2026-11-11
- [emdash-assistant](https://github.com/danielbodnar/emdash-assistant) - In-admin AI chat that drafts, publishes, and uses MCP/tools (`emdash-assistant`) / 后台 AI 对话：起草、发布与 MCP/工具 · ★1 · forks 0 · updated 2026-12-07
- [emdash-plugin-appearance](https://github.com/LOSRC/emdash-plugin-appearance) - Admin Appearance page: colours, Google Fonts, and CSS variables (`@losrc/emdash-plugin-appearance`) / 后台外观页：颜色、Google Fonts 与 CSS 变量 · ★1 · forks 0 · updated 2026-12-14
- [emdash-design-system](https://github.com/Seitzdominik/emdash-design-system) - Visual design tokens: colours, type scale, and logo variants (`emdash-design-system`) / 可视化设计 token：颜色、字号阶梯与 Logo 变体 · ★0 · forks 0 · updated 2026-12-20

### Search / 搜索

- [emdash-ai-search](https://github.com/theweekendprojects/emdash-ai-search) - Drop-in AI search + chat via Cloudflare AI Search / Cloudflare AI Search 搜索与对话 · ★0 · forks 0 · updated 2026-10-01
- [emdash-rag](https://github.com/theweekendprojects/emdash-rag) - Semantic search + RAG chat (Workers AI / Vectorize or sandboxed REST) / 语义搜索与 RAG 对话 · ★0 · forks 0 · updated 2026-09-17
- [jp-search](https://github.com/Ghost3nexus/emdash-jp-search) - Japanese bigram site search for the Node platform (no SQLite FTS5) / Node 平台日语站点搜索（自建 bigram 索引） · ★0 · forks 0 · updated 2026-10-26
- [emdash-algolia](https://github.com/emilpriver/emdash-algolia) - Index published entries in Algolia and search them from server code / 把已发布条目同步到 Algolia 并从服务端检索 · ★0 · forks 0 · updated 2026-12-06

### Plugin Suites / 插件合集

- [PlugDash](https://github.com/plugdash/plugdash) - Community plugin catalog (`@plugdash/*` on npm) / 社区插件目录（npm `@plugdash/*`） · ★3 · forks 1 · updated 2026-10-02
  - [readtime](https://github.com/plugdash/plugdash/tree/main/packages/readtime) - Word count and reading time / 字数统计与阅读时长
  - [callout](https://github.com/plugdash/plugdash/tree/main/packages/callout) - Info / warning / tip / danger callout blocks / 提示 / 警告 / 技巧 / 危险 callout 区块
  - [tocgen](https://github.com/plugdash/plugdash/tree/main/packages/tocgen) - Nested TOC from Portable Text headings / 根据 Portable Text 标题生成嵌套目录
  - [shortlink](https://github.com/plugdash/plugdash/tree/main/packages/shortlink) - Short URLs for posts / 文章短链接
  - [sharepost](https://github.com/plugdash/plugdash/tree/main/packages/sharepost) - Social share button URLs / 社交分享按钮链接
  - [heartpost](https://github.com/plugdash/plugdash/tree/main/packages/heartpost) - Heart / like counter / 点赞 / 爱心计数
  - [engage](https://github.com/plugdash/plugdash/tree/main/packages/engage) - Heart + share + copy-link combo / 点赞 + 分享 + 复制链接组合组件
  - [autobuild](https://github.com/plugdash/plugdash/tree/main/packages/autobuild) - Trigger Pages / Netlify / Vercel builds on publish / 发布时触发 Pages / Netlify / Vercel 构建
- [devondragon/emdash-plugins](https://github.com/devondragon/emdash-plugins) - Open-source EmDash CMS plugins by Devon Hillard / Devon Hillard 的开源 EmDash 插件集 · ★1 · forks 0 · updated 2026-11-03
- [lathekit](https://github.com/lathekit/lathekit) - Open-source EmDash plugins (AGPL-3.0) / 开源 EmDash 插件集（AGPL-3.0） · ★0 · forks 0 · updated 2026-04-20
- [timhodge/emdash-plugins](https://github.com/timhodge/emdash-plugins) - Email providers, integrations, and utilities / 邮件提供商、集成与实用工具 · ★0 · forks 0 · empty
- [piiiico/emdash-plugins](https://github.com/piiiico/emdash-plugins) - Commitment Relay and Publisher Trust Profile / Commitment Relay 与发布者信任画像 · ★0 · forks 0 · updated 2026-04-10
- [emdash-star-plugins](https://github.com/ynaoak/emdash-star-plugins) - EmDash Star suite: analytics injection, broken-link checker, Resend email, spam guard / EmDash Star 合集：分析注入、死链检查、Resend 邮件、垃圾评论防护 · ★0 · forks 0 · updated 2026-05-31
  - [analytics-injector](https://github.com/ynaoak/emdash-star-plugins/tree/main/analytics-injector) - GA4 / GTM and custom head/body code injection / GA4 / GTM 与自定义 head/body 代码注入
  - [broken-link-checker](https://github.com/ynaoak/emdash-star-plugins/tree/main/broken-link-checker) - Crawl content for broken links on a schedule / 定时巡检内容中的死链
  - [email-resend](https://github.com/ynaoak/emdash-star-plugins/tree/main/email-resend) - Resend transport for the `email:deliver` hook / Resend 邮件传输（`email:deliver`）
  - [spam-guard](https://github.com/ynaoak/emdash-star-plugins/tree/main/spam-guard) - Heuristic + LLM comment spam protection / 启发式 + LLM 评论反垃圾
- [fastcurveservices/emdash-plugins](https://github.com/fastcurveservices/emdash-plugins) - FastCurve marketplace plugins: form email, audit log, visitor tracker / FastCurve 市场插件：表单邮件、审计日志、访客追踪 · ★1 · forks 0 · updated 2026-08-09
  - [fastcurve-form-email](https://github.com/fastcurveservices/emdash-plugins/tree/main/fastcurve-form-email) - Contact form submission emails via site email pipeline / 通过站点邮件管道发送联系表单通知
  - [fastcurve-audit-log](https://github.com/fastcurveservices/emdash-plugins/tree/main/fastcurve-audit-log) - Audit log for content, media, comments, email, and plugin lifecycle / 内容/媒体/评论/邮件与插件生命周期审计日志
  - [fastcurve-visitor-tracker](https://github.com/fastcurveservices/emdash-plugins/tree/main/fastcurve-visitor-tracker) - Visitor and hit tracking with admin UI / 访客与访问命中追踪（含后台）
- [emdash-notion](https://github.com/kjfsm/emdash-notion) - Notion → EmDash sync monorepo (`@emdash-notion/sync` + `@emdash-notion/blocks`) / Notion → EmDash 同步 monorepo · ★1 · forks 0 · updated 2026-10-05
  - [sync](https://github.com/kjfsm/emdash-notion/tree/main/packages/sync) - Webhook sync: Notion pages to Portable Text content / Webhook 同步：Notion 页面转 Portable Text
  - [blocks](https://github.com/kjfsm/emdash-notion/tree/main/packages/blocks) - Native Notion-style blocks (callout, toggle, to-do, etc.) / 原生 Notion 风格区块（callout、toggle、to-do 等）
- [numoteq/emdash-plugins](https://github.com/numoteq/emdash-plugins) - NUMOTEQ EmDash plugins monorepo (`@numoteq/emdash-plugin-*`) / NUMOTEQ EmDash 插件 monorepo · ★0 · forks 0 · updated 2026-12-21
  - [forward-email](https://github.com/numoteq/emdash-plugins/tree/main/packages/forward-email) - Forward Email transport provider (sandbox-compatible) / Forward Email 邮件传输提供商（兼容沙箱）
- [eisbachcode/emdash-plugins](https://github.com/eisbachcode/emdash-plugins) - Eisbachcode EmDash plugins (`@eisbachcode/emdash-plugin-*`) / Eisbachcode EmDash 插件合集 · ★2 · forks 1 · updated 2026-11-24
  - [analytics](https://github.com/eisbachcode/emdash-plugins/tree/main/packages/analytics) - Cloudflare Web Analytics on the dashboard and per entry / Cloudflare Web Analytics（看板 + 按条目）
- [verco-plugins](https://github.com/vercoapp/verco-plugins) - Verco EmDash plugins (`@verco.app/*`) / Verco EmDash 插件合集 · ★0 · forks 0 · updated 2026-12-01
  - [image-optimizer](https://github.com/vercoapp/verco-plugins/tree/main/packages/image-optimizer) - Read-only report of media-library images that could be smaller / 只读报告：媒体库中可压缩的图片
  - [media-host-adapter](https://github.com/vercoapp/verco-plugins/tree/main/packages/media-host-adapter) - Guard for safe image-optimizer host operations / 图片优化的宿主安全操作守卫
- [smrht/emdash-plugins](https://github.com/smrht/emdash-plugins) - Free sandboxed plugins by [emdashplugins.nl](https://emdashplugins.nl) (MIT) / emdashplugins.nl 免费沙箱插件 · ★0 · forks 0 · updated 2026-11-01
  - [publish-check](https://github.com/smrht/emdash-plugins/tree/main/packages/publish-check) - Block publish when title, meta, headings, alt, or links are broken / 标题/meta/标题层级/alt/链接有问题时拦截发布
- [Eclipse-Digital-Inc/emdash-plugins](https://github.com/Eclipse-Digital-Inc/emdash-plugins) - Sandboxed plugins by Eclipse Digital (`eclipsedigi.bsky.social`) / Eclipse Digital 沙箱插件合集 · ★0 · forks 0 · updated 2026-09-29
  - [seo-guard](https://github.com/Eclipse-Digital-Inc/emdash-plugins/tree/main/seo-guard) - Block publishing posts that fail SEO basics (title, description, image, slug) / 未过 SEO 基础检查时拦截发布
- [leostera/emdash-plugins](https://github.com/leostera/emdash-plugins) - Bun workspace of EmDash plugins / EmDash 插件 Bun workspace · ★1 · forks 0 · updated 2026-09-29
  - [emdash-substack-importer](https://github.com/leostera/emdash-plugins/tree/main/packages/emdash-substack-importer) - Native ZIP-import admin page for Substack exports / Substack ZIP 导入后台页
- [Moorage](https://github.com/moorage-dev/moorage) - Free no-account EmDash plugins ([moorage.dev](https://moorage.dev)) / 免费免账号 EmDash 插件合集 · ★2 · forks 0 · updated 2026-12-16
- [emdash-8am](https://github.com/8amscott/emdash-8am) - 8AM Creative toolkit: admin plugin, Astro integration, components, and cache tools / 8AM 工具包：后台插件、Astro 集成、组件与缓存 · ★0 · forks 0 · updated 2026-12-16
- [builtnorth/emdash-plugins](https://github.com/builtnorth/emdash-plugins) - Small plugins published as `@kitaris/*` / `@kitaris` 小插件合集 · ★0 · forks 0 · updated 2026-10-25
  - [environment-indicator](https://github.com/builtnorth/emdash-plugins/tree/main/packages/environment-indicator) - Dashboard badge for development / staging / production / 仪表盘环境标识
- [Open EmDash Home](https://github.com/interactive-inc/open-emdash-home) - Native json-render site builder (chat-operated) plus example app / 聊天驱动的 json-render 站点构建器原生插件 · ★0 · forks 0 · updated 2026-12-17
  - [site-builder](https://github.com/interactive-inc/open-emdash-home/tree/main/packages/site-builder) - Plugin, MCP, preview, and CSS (`@open-emdash/site-builder`) / 插件、MCP、预览与 CSS
- [DrDustinEdwards/astro](https://github.com/DrDustinEdwards/astro) - Astro + EmDash packages including Enarratio charts / Astro + EmDash 包（含 Enarratio 图表） · ★0 · forks 0 · updated 2026-12-21
  - [enarratio-emdash](https://github.com/DrDustinEdwards/astro/tree/main/packages/enarratio-emdash) - Accessible Chart block in the EmDash editor / EmDash 编辑器无障碍图表区块
- [semics-uk/emdash-plugins](https://github.com/semics-uk/emdash-plugins) - Events bookings and E-sign plugins (`@semics-tech/*`, MIT) / 活动预订与电子签名插件合集 · ★1 · forks 0 · updated 2026-12-21
  - [events](https://github.com/semics-uk/emdash-plugins/tree/main/packages/events) - Tickets, capacity, waitlist, recurring slots, check-in (`@semics-tech/emdash-events`) / 活动订票：容量、候补、时段、签到
  - [esign](https://github.com/semics-uk/emdash-plugins/tree/main/packages/esign) - One-signer envelopes, hashed audit trail, signed PDF + `/verify` (`@semics-tech/emdash-esign`) / 电子签名：单人签署、审计链、PDF 核验
  - [events-suite](https://github.com/semics-uk/emdash-plugins/tree/main/packages/events-suite) - Booking form with inline waiver signing (`@semics-tech/emdash-events-suite`) / 预订表单内嵌弃权书签署
- [mosugi/emdash-plugins](https://github.com/mosugi/emdash-plugins) - External media import and default OG image (`@mosugi/*`) / 外链导入媒体与默认 OG 图 · ★0 · forks 0 · updated 2026-12-21
  - [external-media](https://github.com/mosugi/emdash-plugins/tree/main/packages/external-media) - Import images from allowed URLs (Canva) as MCP tools (`@mosugi/emdash-plugin-external-media`) / 从白名单 URL 导入图片（MCP）
  - [og-image](https://github.com/mosugi/emdash-plugins/tree/main/packages/og-image) - Default Open Graph image on Workers (`@mosugi/emdash-plugin-og-image`) / Workers 上生成默认 OG 图
- [emdash-commerce (zawoj)](https://github.com/zawoj/emdash-commerce) - Stripe catalog, image hotspots, design system, and demo storefront / Stripe 店面合集：商品、热区字段与演示店 · ★0 · forks 0 · updated 2026-12-15
- [BorislavHr/emdash-plugins](https://github.com/BorislavHr/emdash-plugins) - Trusted review-link, Discord, and IndexNow plugins (`@borislavhr/*`) / 审阅链接、Discord 通知与 IndexNow 插件合集 · ★0 · forks 0 · updated 2026-11-22
  - [review-link](https://github.com/BorislavHr/emdash-plugins/tree/main/packages/review-link) - Long-lived private draft link for reviewers without admin (`@borislavhr/emdash-plugin-review-link`) / 给无后台账号审阅者的长期草稿链接
  - [discord](https://github.com/BorislavHr/emdash-plugins/tree/main/packages/discord) - Discord post on first publish, with retries and an hourly cap (`@borislavhr/emdash-plugin-discord`) / 首次发布时发 Discord（重试与每小时上限）
  - [indexnow](https://github.com/BorislavHr/emdash-plugins/tree/main/packages/indexnow) - IndexNow on publish, unpublish, and delete from the live site (`@borislavhr/emdash-plugin-indexnow`) / 线上站发布/下线/删除时推送 IndexNow
- [cherwell-studio/emdash-plugins](https://github.com/cherwell-studio/emdash-plugins) - Affiliate, CRM, memberships, newsletter, short links, and Plausible (`@cherwell/*`) / 联盟、CRM、会员、newsletter、短链与 Plausible 插件合集 · ★0 · forks 0 · updated 2026-12-08
  - [affiliates](https://github.com/cherwell-studio/emdash-plugins/tree/main/plugins/affiliates) - Awin, CJ, Impact and travel-network affiliate links (`@cherwell/emdash-affiliates`) / 联盟链接（Awin、CJ、Impact 等）
  - [crm](https://github.com/cherwell-studio/emdash-plugins/tree/main/plugins/crm) - Organisations, people, and roles (`@cherwell/emdash-crm`) / 组织、联系人与角色
  - [memberships](https://github.com/cherwell-studio/emdash-plugins/tree/main/plugins/memberships) - Membership terms, renewals, and lapses on Cherwell CRM (`@cherwell/emdash-memberships`) / 会员期限、续费与失效
  - [newsletter](https://github.com/cherwell-studio/emdash-plugins/tree/main/plugins/newsletter) - Consent-first newsletter: double opt-in, topics, batched campaigns (`@cherwell/emdash-newsletter`) / 同意优先 newsletter（二次确认、主题、批量活动）
  - [plausible](https://github.com/cherwell-studio/emdash-plugins/tree/main/plugins/plausible) - First-party Plausible script and admin reports (`@cherwell/emdash-plausible`) / 自有域名 Plausible 脚本与后台报表
  - [shortlinks](https://github.com/cherwell-studio/emdash-plugins/tree/main/plugins/shortlinks) - Short links and QR codes without tracking cookies (`@cherwell/emdash-shortlinks`) / 短链与二维码（无追踪 Cookie）
- [matterandmotion/emdash-plugins](https://github.com/matterandmotion/emdash-plugins) - Payments, readers, series, feeds, notify, likes, bookmarks, and releases (`@matterandmotion/emdash-*`) / 支付、读者账号、系列、订阅、通知与互动插件合集 · ★0 · forks 0 · updated 2026-12-19
  - [payments](https://github.com/matterandmotion/emdash-plugins/tree/main/packages/payments) - Stripe, Patreon, and Ko-fi supporter access (`@matterandmotion/emdash-payments`) / Stripe/Patreon/Ko-fi 支持者权限
  - [readers](https://github.com/matterandmotion/emdash-plugins/tree/main/packages/readers) - Email-link reader accounts (`@matterandmotion/emdash-readers`) / 邮箱魔法链接读者账号
  - [series](https://github.com/matterandmotion/emdash-plugins/tree/main/packages/series) - Series and chapters with prev/next and JSON-LD (`@matterandmotion/emdash-series`) / 系列与章节（上下篇、结构化数据）
  - [engagement](https://github.com/matterandmotion/emdash-plugins/tree/main/packages/engagement) - Likes, view counts, and top lists (`@matterandmotion/emdash-engagement`) / 点赞、浏览与排行
  - [feeds](https://github.com/matterandmotion/emdash-plugins/tree/main/packages/feeds) - RSS 2.0, Atom, and JSON Feed builders (`@matterandmotion/emdash-feeds`) / RSS/Atom/JSON Feed
  - [notify](https://github.com/matterandmotion/emdash-plugins/tree/main/packages/notify) - Email subscribers on publish, with double opt-in (`@matterandmotion/emdash-notify`) / 发布时邮件通知（二次确认）
  - [bookmarks](https://github.com/matterandmotion/emdash-plugins/tree/main/packages/bookmarks) - Bookmarks, continue-reading, and follows (`@matterandmotion/emdash-bookmarks`) / 书签、继续阅读与关注
  - [releases](https://github.com/matterandmotion/emdash-plugins/tree/main/packages/releases) - Release schedules and early access (`@matterandmotion/emdash-releases`) / 发布排期与抢先阅读
- [emdashJetpack](https://github.com/emdashJetpack/emdashjetpack) - Growth suite: analytics, CRM, link monitor, newsletter, memberships, social, AI (`@emdashjetpack/*`) / 增长合集：分析、CRM、链接巡检、newsletter、会员、社交与 AI · ★2 · forks 1 · updated 2026-12-15
  - [core](https://github.com/emdashJetpack/emdashjetpack/tree/main/packages/core) - Analytics beacon and related posts (`emdashjetpack`) / 分析信标与相关文章
  - [crm](https://github.com/emdashJetpack/emdashjetpack/tree/main/packages/crm) - Lead capture with declared storage (`@emdashjetpack/crm`) / 线索采集（声明式存储）
  - [link-monitor](https://github.com/emdashJetpack/emdashjetpack/tree/main/packages/link-monitor) - Link catalog and scheduled checks (`@emdashjetpack/link-monitor`) / 链接目录与定时巡检
  - [newsletter](https://github.com/emdashJetpack/emdashjetpack/tree/main/packages/newsletter) - Double opt-in lists via host email (`@emdashjetpack/newsletter`) / 二次确认邮件列表
  - [memberships](https://github.com/emdashJetpack/emdashjetpack/tree/main/packages/memberships) - Memberships (`@emdashjetpack/memberships`) / 会员
  - [social](https://github.com/emdashJetpack/emdashjetpack/tree/main/packages/social) - Social sharing (`@emdashjetpack/social`) / 社交分享
  - [ai](https://github.com/emdashJetpack/emdashjetpack/tree/main/packages/ai) - AI helpers (`@emdashjetpack/ai`) / AI 辅助
- [Acta EmDash Plugins](https://github.com/vantages-ai/acta-emdash-plugins) - First-party Acta Governance suite: seals, radar, steward, remix, calculators (`@vantages/acta-*`, [vantages.app](https://vantages.app/plugins)) / Acta 治理五件套 · ★0 · forks 0 · updated 2026-12-16
  - [acta-seals](https://github.com/vantages-ai/acta-emdash-plugins/tree/main/plugins/acta-seals) - Hash-locked publishing, human approval, and cryptographic seals (`@vantages/acta-seals`) / 哈希锁定发布、人工审批与加密封印
  - [acta-radar](https://github.com/vantages-ai/acta-emdash-plugins/tree/main/plugins/acta-radar) - Agent-readiness reports, watchlists, drift, and bot triage (`@vantages/acta-radar`) / Agent 就绪报告、观察名单、漂移与机器人分诊
  - [acta-steward](https://github.com/vantages-ai/acta-emdash-plugins/tree/main/plugins/acta-steward) - EU AI Act Art. 4/14 attestation records (`@vantages/acta-steward`) / 《欧盟 AI 法案》第 4/14 条治理证明
  - [acta-remix](https://github.com/vantages-ai/acta-emdash-plugins/tree/main/plugins/acta-remix) - Contributor-clamped remix drafts pending steward review (`@vantages/acta-remix`) / 贡献者草稿工作室（待 Steward 审阅）
  - [acta-calculators](https://github.com/vantages-ai/acta-emdash-plugins/tree/main/plugins/acta-calculators) - Quote-only EU AI Act risk and penalty estimators (`@vantages/acta-calculators`) / 只报价的风险分级与罚金估算
- [orClickag plugins](https://github.com/orClickag/plugins-emdash) - Orclick EmDash plugins: media processing and SEO audit (`media-orclick`, `seo-orclick`) / Orclick 插件合集：媒体处理与 SEO 审计 · ★0 · forks 0 · updated 2026-12-17
  - [media-orclick](https://github.com/orClickag/plugins-emdash/tree/main/packages/media-orclick) - WebP variants, focal-point, H.264, Img/Video components (`media-orclick`) / WebP、焦点、H.264 与响应式图片/视频
  - [seo-orclick](https://github.com/orClickag/plugins-emdash/tree/main/packages/seo-orclick) - Bilingual SEO audit, metadata, and Schema.org (`seo-orclick`) / 双语 SEO 审计、元数据与 Schema.org
- [MatchSheet](https://github.com/FIKANOVA/emdash-sports) - Sports plugins and club starter: fixtures, tables, matchday emails (`@matchsheet/*`, [templates.fikanova.com](https://templates.fikanova.com)) / 俱乐部体育插件合集：赛程、积分榜与比赛日邮件 · ★0 · forks 0 · updated 2026-12-21
  - [sports](https://github.com/FIKANOVA/emdash-sports/tree/main/packages/sports) - Fixtures, results, league tables, and calendar feeds (`@matchsheet/sports`) / 赛程、赛果、积分榜与日历订阅
  - [matchday](https://github.com/FIKANOVA/emdash-sports/tree/main/packages/matchday) - Match reminders and fan emails with double opt-in (`@matchsheet/matchday`) / 比赛提醒与球迷邮件（二次确认）
  - [roles](https://github.com/FIKANOVA/emdash-sports/tree/main/packages/roles) - Limit which collections staff groups may save and publish (`@matchsheet/roles`) / 按岗位限制可保存/发布的集合

PRs welcome / 欢迎投稿.

## Related / 相关资源

- [Plugin Development Guide](https://docs.emdashcms.com/plugins/creating-plugins/your-first-plugin/) - Official guide to building sandboxed plugins / 官方沙箱插件开发指南
- [Porting WordPress Plugins](https://docs.emdashcms.com/migration/porting-plugins/) - Migrate from WordPress / 从 WordPress 迁移插件
- Back to [Awesome EmDash](./README.md)
