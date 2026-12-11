<div align="center">

# 无辣的学习笔记

**一个自托管玩家的实操笔记** — Docker / NAS / 自托管 / Cloudflare / AI 工具<br>
每篇都亲手跑过，命令、配置和踩坑照实记录

[线上站点](https://blog.1day.vip) · [RSS 订阅](https://blog.1day.vip/rss.xml) · [更新日志](./CHANGELOG.md)

[![Cloudflare Workers](https://img.shields.io/badge/Cloudflare-Workers-F38020?logo=cloudflare&logoColor=white&style=flat-square)](https://workers.cloudflare.com)
[![React](https://img.shields.io/badge/React-19-blue?logo=react&style=flat-square)](https://react.dev)
[![TanStack Start](https://img.shields.io/badge/TanStack%20Start-black?logo=tanstack&style=flat-square)](https://tanstack.com/start)
[![License](https://img.shields.io/badge/License-GPL--3.0-green?style=flat-square)](./LICENSE)

</div>

---

## 这是什么

这里是 **[blog.1day.vip](https://blog.1day.vip)** 的源代码 —— 一个自用的个人博客。

它不是模板，也不是拿来给别人一键部署的产品：站点配置、主题、广告位、后台入口都是按我自己的习惯写的，没有做多租户、没有做安装向导。仓库公开只是因为我喜欢把东西摆在明面上，顺便有个免费的异地备份。

## 里面写什么

主题只有一个：**把东西自己搭起来，并且真的跑起来**。

| 方向 | 大概内容 |
| :--- | :--- |
| **Docker / 容器** | 常用服务的 compose 写法、反向代理、卷与网络、升级与回滚 |
| **NAS** | 群晖 / 绿联 / 自组 NAS 的折腾记录，存储池、备份、远程访问 |
| **自托管** | 密码管理、图床、笔记、监控、下载器这类「数据放自己手里」的工具 |
| **Cloudflare** | Workers、R2、D1、Tunnel、缓存规则这些边缘服务的实际用法 |
| **AI 工具** | 本地模型、Agent、各类 AI 应用的部署与实测 |
| **安全防护** | 反代加固、权限收敛、备份策略、常见暴露面排查 |

写作习惯：

- **先在自己机器上跑通，再写文章** —— 没验证过的步骤不写
- 命令可以直接复制，配置贴完整片段而不是「省略若干」
- 踩过的坑写进正文，不藏在评论区

## 界面

<div align="center">

**站内侧 · 管理后台**

<img src="docs/assets/admin.jpg" alt="管理后台仪表盘" width="92%">

<br><br>

**读者侧 · 首页**

<img src="docs/assets/home.jpg" alt="博客首页" width="34%">

</div>

## 站点能力

### 读者侧

- **全文搜索**：基于 Orama 的站内搜索，中文分词可用
- **阅读体验**：亮 / 暗双主题（`fuwari` / `default` 两套模板）、代码块 67 种语言高亮、Mermaid 图表直接渲染、文章上下篇串联
- **订阅**：RSS / Atom / sitemap / robots 由站点自己生成，不依赖第三方服务
- **互动**：评论支持嵌套回复（带人机验证与审核）、友情链接申请走「提交 → 审核 → 邮件通知」流程
- **移动端**：所有页面响应式，暗色跟随系统

### 站内侧（后台）

- **写作**：TipTap 富文本编辑器，代码高亮、图片上传、表格、数学公式；自动保存带乐观锁，冲突时提示「覆盖 / 放弃」而不是静默丢掉；文章版本历史可回溯
- **内容管理**：分类 + 标签双维度、媒体库（R2）、Markdown 导入导出
- **站点配置**：标题 / 描述 / 社交链接、主题与背景图、封面图焦点、导航、工具页、favicon 全部后台可改，不用改代码
- **广告位**：正文上方 / 文末 / 工具页三个固定位，加一个可嵌到别的站点的悬浮脚本；链接、开关、点击统计都在后台，换链接不用重新部署
- **数据**：自建浏览量统计（访客匿名化 PV / UV 与 Top 文章），可选接 Umami；通知支持邮件与 Webhook
- **AI 接入**：内置 MCP Server（29 个工具，覆盖文章 / 评论 / 标签 / 分类 / 友链 / 媒体 / 搜索 / 统计 / 系统），AI 客户端走 OAuth 授权后可直接读写博客
- **其他**：中英双语文案、版本更新检查、百度主动推送、评论 AI 辅助审核

## 技术栈

| 层 | 选型 |
| :--- | :--- |
| 运行时 | Cloudflare Workers（D1 / R2 / KV / Queues / Workflows / Durable Objects / Workers AI） |
| 前端 | React 19 + TanStack Router / Query + TailwindCSS 4 |
| 后端 | Hono（网关、认证路由、媒体服务）+ TanStack Start（SSR、Server Functions） |
| 数据 | Drizzle ORM + D1 |
| 认证 | Better Auth（邮箱密码 + GitHub OAuth） |
| 搜索 | Orama |
| 编辑器 | TipTap 3 + Shiki + Mermaid |
| 工具链 | Bun + Vite 7 + Biome + Vitest |

请求链路大致是：

```
Cloudflare CDN → server.ts（Hono 入口）
                   ├── /api/auth/*  → Better Auth
                   ├── /images/*    → R2 媒体
                   ├── /go/:slug    → 广告跳转（302 + 统计）
                   └── 其他         → TanStack Start（SSR）
```

## 目录结构

```
src/
├── features/          # 按业务模块切分，每个模块自带 api / data / service / components / queries
│   ├── posts/         # 文章（其余模块结构类似）
│   ├── affiliate/     # 广告位：位置、挑选、跳转、站外嵌入脚本
│   ├── theme/         # 主题契约 + default / fuwari 两套实现
│   ├── mcp/           # MCP Server（工具 + OAuth）
│   └── …              # comments / media / search / pageview / config / users …
├── routes/            # _public（公开页）/ admin（后台）/ _auth / _user
├── components/        # 通用 UI
└── lib/               # 基础设施：db / auth / hono / middlewares
```

## 本地开发

自用备忘，只记最常敲的几条：

```bash
bun install
bun dev            # 开发服务器，默认 3000 端口
bun typecheck      # 类型检查（提交前必跑）
bun test:node      # 单元测试
bun db:migrate     # 应用 D1 迁移（带校验与回滚）
```

几个环境上的坑：

- `src/paraglide/` 是编译产物，改文案只动 `messages/*.json`
- 本机 `/tmp` 很小，跑测试要指定 `TMPDIR` 到仓库内的 `tmp/`
- 类型检查吃内存，`bun typecheck` 走增量，失败时先看是不是 OOM

> 完整的部署步骤、环境变量清单与 secrets 说明已从这份 README 移出，存放在本地归档目录（不随仓库发布）。需要时查 `.scratch/readme-archive/`。

## 相关文档

- [CHANGELOG.md](./CHANGELOG.md) — 按月的功能变更记录
- [CONTRIBUTING.md](./CONTRIBUTING.md) — 代码风格与开发流程
- [主题开发教程](./docs/theme-guide.md) — 从零写一个主题
- [错误处理与 Result 模式](./docs/error-handling-quickstart.md) — 业务代码的返回值约定

## 许可与致谢

- 本项目基于 [du2333/flare-stack-blog](https://github.com/du2333/flare-stack-blog) 二次开发，遵循 **GPL-3.0**，原作者署名保留在 `package.json` 中。
- 站点内容（文章、图片）版权归作者所有，未经许可请勿转载；代码部分可按 GPL-3.0 使用。
