# Astro 博客骨架搭建 — 分周期实施路线图

> 本文档是博客搭建的实施指南。按 **Cycle 0 → Cycle 6** 顺序执行，即可完成「骨架 + 一篇占位文章 + 上线」。真实文章内容不在本次范围。

## Context（背景与目标）

**为什么做这件事**：从零搭建一个类似 `liduos.com` 的个人技术博客。已实抓源码确认 liduos 技术栈 = **Astro v6 + Cloudflare 部署 + Markdown 写作**。核心诉求：内容能在**任意电脑**写、**自动同步**、**自动发布**到网页（Git-based 工作流）。

**本次范围（重要）**：只搭**骨架** + **一篇占位文章** + **部署上线**。**不写真实文章内容**。

**预期结果**：一个可在线访问的博客（`xxx.pages.dev`），建立「写 `.md` → `git push` → 自动更新网页」的闭环；换电脑 `git clone` 即续写。

---

## 用户决策（已确认 · 最终版）

| 决策点 | 选择 | 备注 |
|---|---|---|
| 框架 | Astro v6，官方 `blog` 模板 | |
| 内容托管 + 版本 | GitHub | |
| **部署平台** | **Cloudflare Pages** | 接受其国内访问一般的折中 |
| **目标读者** | **以国内为主** | 见下方风险 R1：已知接受 |
| **git 提交邮箱** | **GitHub `noreply` 邮箱** | 保护隐私（见 R2） |
| **外观** | 默认外观先上线 | 主题定制列为未来周期 |
| **域名** | 免费 `*.pages.dev` | 自定义域名本次不做（Cycle 7 跳过） |
| GitHub 账号 | 已有 | 直接 `gh auth login` |

**本次执行范围 = Cycle 0 → Cycle 6**（Cycle 4 文档落盘含在内；Cycle 7 跳过；Cycle 8 仅大纲）。

---

## 关键风险与已识别盲点（评审"拷打"结果）

> 🔴=重大已知风险；🟡=已采取措施缓解；🟢/ℹ️=小坑已补进流程。

- **🔴 R1 — Cloudflare 国内访问一般（已接受）**：`.pages.dev` 在大陆访问质量不稳定。**缓解路径（未来，非本次）**：若日后成硬伤，可叠加腾讯 EdgeOne 或阿里 ESA 对 Cloudflare 源站做反向代理加速，或迁移到 EdgeOne Pages，**Astro 源码无需改动**。
- **🟡 R2 — git 邮箱会随 commit 永久公开**：已通过 Cycle 0 用 GitHub `noreply` 邮箱解决。
- **🟡 R3 — 默认分支可能本地 `master` / 远程 `main` 错位**：Cycle 5 补 `git branch -M main`，并确保 Cloudflare 监听 `main`。
- **🟢 R4 — 多设备写作冲突**：日常流程补「换设备前先 `git pull`」。
- **🟢 R5 — 图片工作流未规划**：技术博客迟早插图。本次不做，列为 Cycle 8 未来项（`src/assets` + Astro 图片优化，或图床）。
- **ℹ️ R6 — Cloudflare 免费额度**：500 次构建/月（个人博客够用，勿无脑狂 push）。
- **ℹ️ R7 — 仓库名 `blog` 可能被占用**：占用则换名，Cycle 6 同步。

---

## 环境基线（已只读核对）

| 项 | 状态 |
|---|---|
| Node | v22.16.0 ✅（满足 Astro v6） |
| npm / npx | 11.16.0 ✅ |
| git | 2.39.2 ✅ |
| git 全局 user.name / user.email | **未设置** ⚠️（Cycle 0 用 noreply 配置） |
| GitHub CLI `gh` | v2.74.0 ✅（登录状态 Cycle 0 确认） |
| `wrangler` | 未安装 → Cycle 6 走 Cloudflare 网页部署 |
| 工作目录 `/Users/xiaoheng/Projects/blog` | **空** ✅ |
| `plans/` 目录 | 本文档所在（Cycle 4） |

---

## 技术决策（已定，实现时不再讨论）

1. **框架**：Astro v6，`npm create astro@latest` 选官方 **blog 模板**（自带文章结构 + Content Collections）。`latest` 若解析到 v5，流程一致。
2. **输出**：静态（默认）。Cloudflare Pages 直接托管 `dist/`，**无需 SSR adapter**。
3. **内容**：Markdown 放 `src/content/blog/`，经 **Content Collections**（`glob()` loader，`src/content.config.ts`）管理。
4. **Git**：`.gitignore` 含 `node_modules/` `dist/` `.astro/` `*.log` `.env*` `.DS_Store`；默认分支统一 `main`。
5. **部署**：Cloudflare Pages 连 GitHub 仓库；build command `npm run build`、output `dist`、env `NODE_VERSION=22`；**走网页部署**以获得 push→自动部署。

---

## ⚠️ 实现顺序的关键洞察

`npm create astro` 在**非空目录**会提示或拒绝。因此**必须先 scaffold（Cycle 1），再创建 `plans/`（Cycle 4）**。
> 如果当前 `plans/` 已存在（本文档已落盘），执行 Cycle 1 的 `npm create astro@latest .` 时，对「目录非空」提示选 **Yes / continue** 即可，不影响。

---

## 分周期路线

### Cycle 0 — 环境就绪
**目标**：配置 git 身份（noreply 邮箱）、登录 `gh`、确认 Cloudflare 账号。
**前提**：无。
**步骤**：
1. 取得 GitHub noreply 邮箱：登录 GitHub → **Settings → Emails** → 勾选 *Keep my email addresses private* → 复制形如 `12345678+username@users.noreply.github.com` 的地址。
2. 配置 git 身份（name 用 GitHub 用户名，email 用上一步 noreply 地址）：
   ```bash
   git config --global user.name  "你的GitHub用户名"
   git config --global user.email "12345678+username@users.noreply.github.com"
   ```
3. 确认/登录 GitHub CLI（交互式，建议用 `! gh auth login` 在会话内跑）：
   ```bash
   gh auth status        # 已登录则跳过下行
   gh auth login         # HTTPS → Y(authenticate git) → 浏览器登录
   ```
4. 确认 Cloudflare 账号（Cycle 6 需登录）；**若无则免费注册**。
**验收**：`git config --global user.name/email` 非空且 email 为 noreply；`gh auth status` 已登录。
**产出**：git 身份；gh 凭证；Cloudflare 账号就绪。
**风险**：`gh auth login` 不可脚本化，需交互；备选 `gh auth login --with-token`（PAT，需 `repo`+`workflow`）。

### Cycle 1 — 初始化 Astro 项目（blog 模板）
**目标**：在当前目录用官方 blog 模板建项目并装好依赖。
**前提**：Cycle 0。
**步骤**：
```bash
cd /Users/xiaoheng/Projects/blog
npm create astro@latest . -- --template blog --install --no-git --yes
ls -la && cat package.json
```
（目录非空（含 `plans/`）时，对提示选 Yes/continue。）
**验收**：`package.json` 含 `astro`；存在 `src/content/blog/` 与定义了 `blog` 集合（`glob()`）的 `src/content.config.ts`。
**产出**：完整 blog 模板项目。
**风险**：装包慢则重试 `npm install`。

### Cycle 2 — 内容骨架（一篇占位文章）
**目标**：读懂模板 schema，加**一篇**能通过校验的占位文章。
**前提**：Cycle 1。
**步骤**：
1. 读 schema 与样例：`cat src/content.config.ts`、`ls src/content/blog/`
   （标准字段：`title` `description` `pubDate`(coerce.date) `updatedDate?` `heroImage?`；必要时加 `tags?: string[]`。）
2. 清掉模板样例文章：
   ```bash
   rm -f src/content/blog/*.md src/content/blog/*.mdx
   ```
3. 新建 `src/content/blog/hello-world.md`（frontmatter 按 schema 调整）：
   ```markdown
   ---
   title: "Hello World"
   description: "占位文章 — 本博客搭建中。"
   pubDate: 2026-06-18
   tags: ["placeholder"]
   ---

   # Hello World

   占位文章。后续真实内容可在任意一台电脑上写，push 到 GitHub 后自动部署到 Cloudflare Pages。
   ```
**验收**：`src/content/blog/` 仅剩 `hello-world.md`，frontmatter 通过 Zod 校验。
**产出**：`src/content/blog/hello-world.md`（必要时微调 `src/content.config.ts`）。
**风险**：frontmatter 不符 schema 会在 Cycle 3 build 报错。

### Cycle 3 — 本地验证（dev + build）
**目标**：确认能跑、能产出 `dist/`。
**前提**：Cycle 2。
**步骤**：
```bash
npm run dev        # http://localhost:4321，确认 "Hello World" 可见可点；Ctrl+C
npm run build
ls -la dist        # 期望 index.html + 文章 HTML
```
**验收**：dev 正常渲染占位文章；`npm run build` 退出码 0 且生成 `dist/index.html`。
**产出**：本地构建通过（`dist/` 被 gitignore）。
**风险**：Cycle 2 的 schema/类型错误在此暴露——修后重建。

### Cycle 4 — 规划文档落盘到 `plans/`（✅ 已完成）
**说明**：本路线图即为 `plans/blog-scaffold-roadmap.md`，已落盘。纳入版本管理（Cycle 5 一并提交）。

### Cycle 5 — Git + GitHub 仓库 + Push
**目标**：版本化并推送到新建 GitHub 仓库。
**前提**：Cycle 0–4。
**步骤**：
```bash
cd /Users/xiaoheng/Projects/blog
# 确认 .gitignore 含 node_modules/ dist/ .astro/ *.log .env* .DS_Store（模板通常已带，缺则补）
git init
git branch -M main                       # ← R3：统一默认分支为 main
git add -A
git commit -m "chore: scaffold Astro blog (official template) + placeholder article"
gh repo create blog --source=. --public --remote=origin --push \
  --description "Astro blog deployed on Cloudflare Pages"
```
**验收**：`git log` 有提交且分支为 `main`；`gh repo view --web` 能看到含 `plans/blog-scaffold-roadmap.md` 的文件；`git remote -v` 有 `origin`。
**产出**：本地仓库 + GitHub `<you>/blog`（分支 `main`）。
**风险**：仓库名 `blog` 被占用则换名（Cycle 6 同步）。

### Cycle 6 — 部署到 Cloudflare Pages（网页）
**目标**：拿到线上 `*.pages.dev` 地址，push 即自动重部署。
**前提**：Cycle 5 + Cloudflare 账号（Cycle 0 已确认）。
**步骤（网页，推荐）**：
1. Cloudflare → **Workers & Pages → Create → Pages → Connect to Git**。
2. 授权 Cloudflare GitHub App，选 `blog` 仓库。
3. 配置：
   - Framework preset：**Astro**
   - Build command：`npm run build`
   - Build output directory：`dist`
   - Root directory：`/`
   - **Production branch：`main`** ← 与 Cycle 5 分支一致（R3）
   - 环境变量：**`NODE_VERSION=22`** ← 关键，防默认 Node 过旧致 v6 构建失败
4. **Save and Deploy**，等构建变绿，记下 URL（如 `https://blog-<hash>.<account>.pages.dev`）。
**验收**：构建 **Success**；线上地址显示博客与 "Hello World"；一次 `git push` 触发新构建。
**产出**：线上 `*.pages.dev` + 已连接自动部署。
**风险**：preset 必须是 Astro；务必 pin `NODE_VERSION=22`；首次冷构建较慢；**国内访问一般为已知接受项（R1）**。

### Cycle 7 — 自定义域名（本次跳过，未来可选）
**前提**：Cycle 6 + 自有域名。**本次按决策不做**（先用免费 `*.pages.dev`）。
注：即便绑定自定义域名到 Cloudflare，国内访问仍受 R1 影响；若追求国内最优，走 Cycle 8 的加速方案而非单纯绑域名。

### Cycle 8 — 未来增强（仅大纲，本次不实现）
| 功能 | 集成 | 备注 |
|---|---|---|
| **国内访问优化** | 腾讯 EdgeOne / 阿里 ESA 反代加速 Cloudflare | 直击 R1；Astro 源码不改 |
| RSS | `@astrojs/rss` | `src/pages/rss.xml.ts` |
| Sitemap | `@astrojs/sitemap` | 需 config 设 `site:` |
| OG 分享图 | `astro-og-canvas` / `@astrojs/og` | 构建时生成 |
| 全文搜索 | **Pagefind** | build 后索引 |
| 中英双语 | Astro 内置 `i18n` | 分语种目录 |
| 评论 | Giscus | GitHub Discussions |
| 统计 | Cloudflare Web Analytics | 无 cookie |
| **图片工作流** | `src/assets` + Astro 图片优化 / 图床 | 补 R5 |
> 前置：动 Cycle 8 前先在 `astro.config.mjs` 设 `site: 'https://你的域名'`。

---

## 最终目录结构（Cycle 5 提交后）
```
/Users/xiaoheng/Projects/blog/
├── .gitignore
├── README.md
├── astro.config.mjs
├── package.json
├── package-lock.json
├── tsconfig.json
├── public/favicon.svg
├── plans/
│   └── blog-scaffold-roadmap.md
└── src/
    ├── content.config.ts
    ├── content/blog/hello-world.md
    ├── components/  (BaseHead, Footer, Header, ...)
    ├── layouts/     (BaseLayout.astro, BlogPost.astro)
    └── pages/       (index.astro, blog/index.astro, blog/[...slug].astro, …)
```

## 端到端验证
```bash
cd /Users/xiaoheng/Projects/blog
npm run build && echo "BUILD OK"      # 1. 本地构建干净
git branch --show-current             # 2. 当前分支应为 main
git remote -v && gh repo view --web   # 3. 仓库与远程就绪
git commit --allow-empty -m "test: trigger redeploy" && git push
# 4. Cloudflare → Pages → 项目 → Deployments 出现新构建
# 5. 打开 *.pages.dev，"Hello World" 正常渲染
```
通过 = 本地构建 OK + 分支 main + GitHub 可见 + push 触发 Cloudflare 构建 + 线上显示占位文章。

## 日常写作与发布流程（建好后的心智模型）
1. **换设备先同步**（R4）：`git pull` 拉最新。
2. **写**：在 `src/content/blog/` 建 `.md`（带 `title/description/pubDate`，可选 `tags`）。纯 Markdown，无数据库/CMS。
3. **发布**：`git add . && git commit -m "post: …" && git push`。
4. **自动部署**：Cloudflare 检测 push → `npm run build` → 新 `dist/` 上线（约 1–2 分钟），无需手动操作。
> 净效果：**写文章 = 编辑一个 .md 文件 = 一次 git push**，博客自动更新。

## 关键文件（实现时创建/修改）
- `src/content.config.ts` — Content Collections 定义（按需加 `tags`）
- `src/content/blog/hello-world.md` — 占位文章
- `astro.config.mjs` — 后续设 `site:`（Cycle 8 前置）
- `.gitignore` — 确认忽略项齐全
- `plans/blog-scaffold-roadmap.md` — 本路线图（已落盘）

## 实现注意事项
- **git 邮箱用 GitHub noreply 地址**（Cycle 0），勿用真实邮箱（R2）。
- **默认分支统一 `main`**：`git branch -M main` + Cloudflare Production branch = `main`（R3）。
- **需 Cloudflare 账号**：Cycle 6 登录；无则免费注册。
- **国内访问一般为已知接受风险**（R1）；未来可叠加 EdgeOne/ESA 加速，源码不改。
- **务必 pin `NODE_VERSION=22`**（Cycle 6）。
- **先 scaffold 再建 `plans/`**（plans/ 已存在则对非空提示选 continue）。
- **交互步骤**：`gh auth login`（建议用 `! gh auth login` 在会话内完成）；Cloudflare 网页部署需在浏览器操作。
