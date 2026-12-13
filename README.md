# Inferred

> 真相从不明说，只能被推断。
> The truth is never stated. It is inferred.

**Inferred** 是一个原创互动悬疑推理案卷站。用户阅读案卷、查看证词、标记物证、写下推理，然后揭晓真相并复盘伏笔。

```
阅读案卷 → 查看证词 → 标记线索 → 写下推理 → 揭晓真相 → 复盘伏笔
```

- **仓库**：`sheephess9527/inferred.uk`，部署分支 `main`
- **技术栈**：Astro + MDX + Cloudflare Workers（`@astrojs/cloudflare`，页面以预渲染静态为主，仅 `/weekly/` 与 404/旧链接跳转走 SSR）
- **当前规模**：**231 篇案卷**（001–231）+ **94 篇线索**
- **线上域名**：规范域名 **`https://www.inferred.uk`**（见下方「域名与部署现状」）
- **最新提交**：见下方更新日志

---

## Content Security Policy

- The static-page alias fallback uses synchronous `/host-redirect.js` early in the head; progress migration runs in `/case-progress.js` before component modules, preserving canonical keys without a trailing slash.
- Production CSP no longer permits `unsafe-inline` in either `script-src` or `style-src`.
  Other directives are unchanged, including Pagefind's `wasm-unsafe-eval` and
  Cloudflare Analytics origins.
- Only `pnpm dev` (`import.meta.env.DEV`) allows inline scripts/styles for Astro/Vite development injection; production builds and Wrangler retain the strict policy.
- `src/middleware.ts` supplies the HTTP header for SSR HTML; `public/_headers`
  supplies the same policy for prerendered Cloudflare Workers Static Assets.
  Keep the two policies synchronized (`pnpm verify:csp` checks this).
- Astro stylesheets and processed component scripts are always external
  (`build.inlineStylesheets: 'never'`, Vite `assetsInlineLimit: 0`). No client
  islands, inline style attributes, or HTML event-handler attributes currently exist.
- The theme bootstrap is a synchronous, same-origin `/theme.js` in the head,
  preserving theme selection before body rendering without an inline hash.
  Home quick-start and case-progress scripts now read escaped `data-*` JSON
  rather than `define:vars`. Case progress remains synchronous so deduction
  questions are available before component modules execute.
- Search initialization is `/search.js`, deferred after Pagefind's external UI
  script. Pagefind CSS remains external. JSON-LD remains an inert
  `application/ld+json` data block, with `<` escaped; it does not execute and
  requires no CSP script hash. There are no remaining inline executable scripts
  or styles, so there are no hashes to maintain.
- Validate after building: `pnpm build && pnpm verify:csp && pnpm check && pnpm verify:og`.
  `verify:csp` scans every emitted static HTML file and includes rejection checks
  for inline scripts/styles/handlers. After `pnpm exec wrangler dev --port 8787`,
  verify both delivery paths with
  `pnpm verify:csp http://localhost:8787/cases/the-last-page/ http://localhost:8787/weekly/`.
  Add SSR route URLs to this command when introducing new dynamic HTML surfaces.

## 🚀 快速接手（新 AI / 新账号必读）

> 本节是给「第一次接手本项目的 AI 或维护者」的最小上下文。读完本节 + 下面「AI / 维护者速查」即可开始干活。

### 1. 这是什么、跑在哪

- 原创互动推理案卷站，纯静态内容（案卷/线索写在 `src/content/`），Astro 构建后由 **Cloudflare Workers** 托管（预渲染静态页 + 少量 SSR，见「部署 → 路由与静态资源」）。
- **`main` 是部署分支**：Cloudflare 监听 `main`，push 即自动构建上线。历史上虽有功能分支 `claude/website-optimization-review-shj08x`，但最终内容都要合并/推送到 `main` 才会上线。**改完内容务必最终落到 `main`。**

### 2. 上手三步

```bash
pnpm install            # Node.js 22.23.4 或更高版本；Windows 用 pnpm.cmd
pnpm dev                # 本地预览 http://localhost:4321
pnpm check              # 提交前必须 0 errors
```

### 3. 最常见的任务 = 新增案卷

- 规则与模板见下方「**AI / 维护者速查**」和「**案卷 MDX 模板**」两节，**动手前必读**。
- 关键约束（最容易踩坑）：
  - `caseId` 连续编号、三位字符串，**下一篇从 `"232"` 起**。
  - 每案 **3 道** frontmatter `questions`（不是 5；早期批次记录里的「5 道」是过时写法，以最新案卷 121–145 为准）。
  - **JS 字符串（`evidence` / `questions={[...]}`）和 YAML 字符串里禁止用 ASCII 直双引号 `"`**，引用文字一律用中文角括号 `「」`，否则 `pnpm build` 报 acorn 解析错误。
  - 物证 `label` **禁止 `**` 加粗**（会原样显示星号）。
- 新增后跑 `pnpm check`，再把案卷加进「案卷一览」表格与「内容批次记录」，更新顶部规模数字，最后 commit + push 到 `main`。

### 4. 域名与部署现状（重要，含未决问题）

| 域名 | 状态 | 说明 |
|------|------|------|
| `https://www.inferred.uk` | ✅ 正常 | **规范域名**，`astro.config.mjs` 的 `site`、`robots.txt`、sitemap 均指向它 |
| `https://inferred.uk`（裸域名） | ✅ 正常 | 522 已于 2026-06-28 解决，现可正常访问 |
| `www.tuilis.com` / `tuilis.com` | ✅ 跳转正常 | SSR 路由由 `src/middleware.ts` 301 跳到 `www.inferred.uk`；预渲染页面不经 Worker，由 `BaseLayout` 内联脚本兜底跳转（canonical 也指向 www）。要让边缘直接 301，可在 tuilis.com 区域加免费 Redirect Rule（见「路由与静态资源」）；已在 Cloudflare 加 Custom Domain |

### 5. 当前待办（接手后可直接推进）

- [x] ~~新内容不上线~~ **已解决（2026-06-28）**：根因是 Cloudflare Worker `inferred` 的「构建」里连错了 Git 仓库——连的是 `sheephess9527/quiz-app`，而内容都 push 到 `sheephess9527/inferred.uk`。删除重连到 `inferred.uk` 后，121–140 一次性上线。**部署命令本身一直是对的（`pnpm dlx wrangler deploy`）。**
- [x] ~~轮换 Cloudflare API 令牌~~ **已完成（2026-06-28）**：先前对话中明文出现过的令牌已删除/重置。
- [x] ~~修复 `inferred.uk` 522~~ **已解决（2026-06-28）**：裸域名现可正常访问。
- [ ] **向 Google Search Console 提交 sitemap**：`https://www.inferred.uk/sitemap-index.xml`（规范域名）。
- [x] ~~启用访问统计~~ **早已启用**：Cloudflare Web Analytics 在仪表板侧已配置（自动注入），无需再动。`src/siteConfig.ts` 的 `cloudflareAnalyticsToken` 留空即可，仅作手动接入的备用通道。注意：2026-07-04 之前 middleware 的 CSP 未放行 `cloudflareinsights.com`，SSR 页面（首页/列表页）的统计脚本可能被浏览器拦截、导致数据偏低；该次 CSP 放行后已恢复正常，此前的统计数字仅供参考。

### 6. 铁律

- **每次改代码/内容都要同步更新本 README**（规模数字、一览表、批次记录、更新日志）。
- 提交信息清晰；改完最终推送到 `main`。

---

## AI / 维护者速查

本节供 AI 助手或维护者快速恢复上下文，**新增案卷前必读**。

### 案卷生成规则（硬性）

1. **`publishedAt`**：取**创建当天**日期（`YYYY-MM-DD`）。同批次可相同。
2. **`caseId`**：三位数字字符串（`"001"`…），按 `publishedAt` 从旧到新**连续编号**，**禁止跳号、乱序**。当前已用到 `"231"`，下一篇从 `"232"` 起。
3. **正文结构**：严格七段式 MDX，标题固定：
   - `## 一、案发`
   - `## 二、人物`
   - `## 三、证词`
   - `## 四、物证`
   - `## 五、推理问题`
   - `## 六、你的推理`
   - `## 七、揭晓真相`（含 `### 真相` / `### 关键矛盾` / `### 伏笔解析` 编号列表，末句固定：**真相从不明说。它只能被推断。**）
4. **文风**：优雅克制、公平本格（fair play）；灵感可来自世界经典悬疑（阿加莎、卡尔、钱德勒、高罗佩、日本本格等），但**剧情须原创**。
5. **公平性**：关键线索须在揭晓前以物证/细节形式出现；禁止事后空降设定。
6. **组件约定**：
   - `export const evidence` **7 条**（`clueCount: 7`）；其中 1–2 条用 `detail` 标注红鲱鱼误导方向
   - `EvidenceList` / `DetectiveNotes` 的 `caseId` 与 frontmatter 一致
   - `DeductionQuestions` 通常 **5 个问题**
   - **5–6 个** `PersonCard`：死者 + 真凶 + **至少 2 个红鲱鱼嫌疑人**（参考 001、091）
   - **4 个** `TestimonyBlock`：互相矛盾、各为其主
   - **禁止 `**` 加粗**：物证 `label` 在 `EvidenceList` 中按纯文本渲染，星号会原样显示
   - **禁止在 JS 字符串内使用 ASCII 直双引号**：`export const evidence` 块和 `DeductionQuestions` 的 `questions={[...]}` 均为 JavaScript 上下文，字符串由 `"` 界定；若文案内需引用文字，必须改用中文角括号 `「」`，否则 acorn 解析器会将内层 `"` 视为字符串结束符，导致 `pnpm build` 报错（`Could not parse expression with acorn`）。
   - `readingTime` 进阶案卷用 `"12-16 分钟"`
   - 第六节在 `<DetectiveNotes>` 前写一句**推理引导语**（邀请读者先判断再揭晓）
   - 揭晓须说明红鲱鱼为何误导；`伏笔解析` **6–7 条**
7. **`questions`**：每案 **3 道**选择题，必须覆盖 Q1 嫌疑人、Q2 手法/物证、Q3 真相方向；`answer` 为 0-based 下标；选项须使用案件内真实人名和物证，并包含有迷惑性的干扰项。YAML 字符串内含双引号时改用中文书名号 `「」` 避免解析错误。
9. **`featured`**：每批约 25–30% 为 `true`；首页精选仅展示最新 10 篇 featured（`index.astro` `.slice(0, 10)`）。**近邻相似案卷只保留一篇 featured**（见下方审计备忘）。
10. **slug**：文件名即 URL，英文 kebab-case，如 `the-coat-from-yesterdays-reel.mdx` → `/cases/the-coat-from-yesterdays-reel`。

### 案卷状态（站点 vs 读者进度）

两套状态并存，UI 优先显示读者进度：

| 层级 | 字段 / 存储 | 取值 | 界面文案 |
|------|-------------|------|----------|
| 站点 | frontmatter `status` | `unsolved` / `solved` | 未解 / 已解 |
| 读者 | `localStorage` `inferred:progress:/cases/{slug}` | `reading` / `solved` | 推理中 / 已结案 |

**触发逻辑**（`src/pages/cases/[slug].astro`、`RevealAnswer.astro`）：

1. 打开案卷页 → 若非已结案，写入 `reading`
2. 展开「揭晓真相」→ 写入 `solved`，并派发 `inferred:case-solved` 事件

**显示位置**（`e648432` + `9b2bc04` 修复）：

- 列表卡片 `CaseCard.astro`：`data-progress-badge`
- 详情页眉：`data-case-eyebrow-text`，初始渲染中文「未解/已解」，JS 根据 localStorage 同步为「推理中/已结案」
- `CaseMeta.astro`：读取同一 `localStorage` 键，揭晓后即时更新（已移除 `data-progress-badge` 无效逻辑）

新增案卷 `status` 保持 `"unsolved"` 即可；读者进度由前端自动管理。

### 发布后流程（必须按序）

```bash
pnpm og:export      # 生成 public/og/ 与 public/share/cases/
pnpm check          # astro check，0 errors
pnpm verify:og      # 检查案卷/线索 OG、案卷海报齐全，且无孤立 OG JPG
git add -A
git commit -m "content: add cases XXX-YYY ..."
git push origin main
```

Cloudflare 监听 `main` 自动构建部署。

分享图保持 JPEG：`pnpm og:export` 使用 Sharp 的 mozjpeg、渐进式编码与 4:2:0 色度采样；案卷/线索 OG 和 `og-default.jpg` 的 quality 为 75，1080×1440 案卷海报为 70（OG 为 1200×630）。生成产物需提交。`pnpm verify:og` 检查每篇案卷/线索的 OG JPG、每篇案卷的海报 JPG 是否存在，并拒绝没有对应文档的 OG JPG；删除文档时须手动删除对应孤立 OG 图片。

`/og/*`、`/share/*`、`/og-default.jpg` 使用 `Cache-Control: public, max-age=2592000`（30 天）。相同 URL 的图片更新后，缓存/分享抓取器可能需要最多 30 天刷新；第三方抓取器也可能有独立缓存策略，需另行请求刷新。

### 域名与部署现状

**规范域名**：`https://www.inferred.uk`。`astro.config.mjs` 的 `site`、`public/robots.txt` 的 Sitemap、`@astrojs/sitemap` 生成的全部 URL 都用这个域名。对外宣传、搜索引擎提交一律用它。

**Cloudflare 部署**：Worker 名为 `inferred`，监听 `main` 分支自动构建。根目录 `wrangler.jsonc` 的 `assets.directory` 为 `dist`；构建产物 `dist/server/wrangler.json` 里实际为 `../client`（Astro Cloudflare adapter 自动改写，正确，勿手动改）。`observability` 为 `enabled: true` + `head_sampling_rate: 0.1`（2026-11-23 起，Workers Logs 头部采样降到 10%）。

#### 别名域名跳转（已正常）

`www.tuilis.com` / `tuilis.com` → `www.inferred.uk`（301 永久跳转）通过 `src/middleware.ts` 实现：检测 `host` 头命中 `REDIRECT_HOSTS` 集合时直接返回 301，路径与查询参数保留。

**仪表板操作（一次性，已完成）**：Cloudflare 仪表板 → Workers → `inferred` → Settings → Domains & Routes → Add Custom Domain → 填入 `www.tuilis.com`（和 `tuilis.com`）→ Save。Cloudflare 自动签发证书、配置 DNS，无需手动加 A/AAAA。

#### 裸域名 `inferred.uk`（522 已解决）

裸域名 `https://inferred.uk`（不带 www）现可正常访问，2026-06-28 已解决先前的 **Error 522**。两个域名（带/不带 www）均可用，规范域名仍为 `www.inferred.uk`。

> 备忘（若 522 再次出现）：历史根因是 DNS 里裸域名的 `CNAME @ → www.inferred.uk`（橙云代理）让 Cloudflare 把 www 当源站去连，而 Worker 无传统源站 → 522。可行修法：DNS 用占位 `AAAA @ → 100::`（开代理）+ Rules → Redirect Rules 把 `(http.host eq "inferred.uk")` 301 到 `concat("https://www.inferred.uk", http.request.uri.path)`，让边缘直接重定向、不连源站。改 DNS/路由属高风险操作，**改后立即验证 `www.inferred.uk` 仍可访问**。

#### 搜索引擎收录

向 Google Search Console / Bing / 百度提交 sitemap 时用规范域名 **`https://www.inferred.uk/sitemap-index.xml`**。站点验证码填在 `src/siteConfig.ts`。

### Windows 环境备忘

- PowerShell 执行策略可能阻止 `pnpm.ps1`，用 **`pnpm.cmd`** 代替 `pnpm`。
- `git -C <repo路径> ...` 比 `cd ... && git` 更稳（避免 PowerShell `&&` 解析问题）。

### 重复案情审计备忘（2026-06-20）

全库 100 篇**无严格案情重复**（无两篇共享同一凶手+手法+误导+破解）。

曾发现 3 对「近邻案卷」，已通过 frontmatter/摘要差异化；featured 错开：

| 配对 | 区分要点 | featured |
|------|----------|----------|
| 052 蜡烛刻度 / 088 双端燃速 | 刻度计时 vs 燃速诡计 | 仅 **088** |
| 041 冲印工坊 / 066 商业照相馆 | 旋转遮光门假密室 vs 动线推理 | 仅 **066** |
| 039 缓效毒补棋 / 063 对弈骤止 | 死后多摆四步 vs 对弈中钝器 | 仅 **039** |

新增案卷前宜 grep 已有 `types` / 核心诡计，避免同批次撞车。`types` 只能用「标签词表」里的规范标签；近期若连续 3 篇以上共享同一机制（尤其 `仪器记录`），下一篇必须换类型。

### 内容批次记录

| 日期 | caseId | 数量 | 提交 | 说明 |
|------|--------|------|------|------|
| 2026-06-20 | 056–060 | 5 | `89324a6` | 首批进阶批次 |
| 2026-06-20 | 061–070 | 10 | `c2cad64` | 难度提升批次 |
| 2026-06-20 | 071–090 | 20 | `f6ecfd9` | 经典悬疑灵感大批次 |
| 2026-06-20 | — | — | `b023f7b` | 三对近邻案卷差异化（无新编号） |
| 2026-06-20 | 091–100 | 10 | `6bcb3a4` | 监控/邮务/机械诡计批次 |
| 2026-06-21 | 056–100 | 45 | `e648432` | 扩充人物/证词/红鲱鱼；去除 `**`；修复进度状态显示 |
| 2026-06-21 | 101–105 | 5 | — | 时间线诡计批次（电钟断电/通话0秒/影子朝向/草籽物证/邮戳悖论） |
| 2026-06-22 | 106–110 | 5 | — | 红鲱鱼证人批次（检修井保洁/笔录书记员/温控供应商/邮差动线/保险估价） |
| 2026-06-22 | 111–120 | 10 | — | 日常边缘角色批次（账册整理/渡轮检票/望远镜讲解/面包屑伙计/印泥复印/电梯检修/棋钟记录/雨量志愿者/窗镜保洁/图书馆上架） |
| 2026-06-24 | 121–130 | 10 | `8eb0efb` | 多场景批次（剧本杀馆/花市/律所/木屋/录音棚/博物馆/茶馆/拍卖鉴定/机场/养老院）；每案 3 道 frontmatter 选择题 |
| 2026-06-24 | 131–135 | 5 | — | 文书与物证批次（停尸登记/码头铅封/校车刷卡/怀表链延时/药房批次） |
| 2026-06-28 | 136–140 | 5 | — | 仪器/机械物证批次（天文台星轨/潜水电脑表/落地钟打点/马拉松计时芯片/殡仪馆火化）；每案 3 道选择题 |
| 2026-06-29 | 141–145 | 5 | — | 场景/物证扩展批次（攀岩馆确保/印刷厂偷印/温室花粉时钟/缆车空载计数/宠物医院芯片）；每案 3 道选择题 |
| 2026-06-26 | 146–150 | 5 | — | 工业/日常物证批次（纺织梭位/蜂箱秤/色带叠印/清冰车路线/邮轮点名）；每案 3 道选择题 |
| 2026-06-26 | 线索 91–95 | 5 | — | 配套线索（电子秤曲线/织机梭位/色带叠印/清冰路线/点名册缺口） |
| 2026-07-11 | 151–155 | 5 | — | 仪器/日志物证批次（闸机空抬/溶氧崩溃/灯光黑场/发酵探头/风速仪读零）；每案 3 道选择题 |
| 2026-07-15 | 156–160 | 5 | — | 行业记录仪批次（酒庄阀门计数器/缫丝厂张力纸带/透析血泵转数/跳伞AAD高度计/古籍修复紫外灯）；每案 3 道选择题 |
| 2026-07-21 | 161–165 | 5 | — | 行业记录仪批次二（电台播出日志/紫砂窑温曲线/消防气瓶压力记录/马术心率项圈/盾构推力记录）；每案 3 道选择题 |
| 2026-07-26 | 166–170 | 5 | — | 行业监测/日志批次三（血库温度记录仪/布草 RFID 二次洗涤/变电站 SCADA 尖峰/洗印机槽位计时/污水厂 ORP 探头）；每案 3 道选择题 |
| 2026-07-26 | 线索 96–100 | 5 | — | 配套线索（冷链温度记录仪/RFID 二次循环/SCADA 与天气借口/工序计时跳步/探头旁路走平） |
| 2026-07-28 | 171–173 | 3 | — | 行业记录仪批次四（过山车锁扣传感器/赛车ECU黑匣子/数据中心温控日志）；每案 3 道选择题 |
| 2026-08-04 | 174–178 | 5 | — | 行业记录仪批次五（高尔夫灌溉记录/造纸烘缸温控/巧克力调温曲线/手术麻醉记录/帆船GPS航迹）；每案 3 道选择题 |
| 2026-08-11 | 179–180 | 2 | — | 行业记录仪批次六（影院放映服务器日志偷票房/电竞反作弊日志代打）；每案 3 道选择题 |
| 2026-08-18 | 181–183 | 3 | — | 行业记录仪批次七（果汁厂巴氏杀菌记录/汽修厂OBD诊断记录/温泉水疗馆余氯监测）；每案 3 道选择题 |
| 2026-09-23 | 184–188 | 5 | — | 行业记录仪批次八（网约车计价器日志/快递分拣扫描日志/影视渲染农场日志/直播电商后台数据/植保无人机飞控日志）；每案 3 道选择题 |
| 2026-10-10 | 189 | 1 | — | 每日巡检首篇（长途货运北斗行驶记录仪 vs 运输日志，揭穿疲劳驾驶瞒报）；每日自动流水线产出 |
| 2026-10-11 | 190 | 1 | — | 每日巡检（远洋货轮 VDR 航程数据记录仪环形缓存覆写 vs 数据完整性确认书，揭穿故意延迟毁证）；每日自动流水线产出 |
| 2026-10-12 | 191 | 1 | — | 每日巡检（大桥应变传感器报警阈值被人为上调 vs 安全评估报告，揭穿掩盖结构超标避免封桥）；每日自动流水线产出 |
| 2026-10-13 | 192 | 1 | — | 每日巡检（司法心理鉴定：虚假记忆植入 vs 记忆恢复评估报告，揭穿咨询师暗示性诱导重塑目击证词保护真凶）；主动切换机制类型打破连续 15 篇"独立设备日志 vs 人工报告"物证套路的风格集中；每日自动流水线产出 |
| 2026-10-14 | 193 | 1 | — | 每日巡检（峡谷声学诡计：回声指纹物理规律 vs 人为播放录音伪造呼救方向，揭穿教练用扬声器伪造游客仍在对岸存活呼救制造虚假死亡时间地点）；继续风格多样化，不回头用设备日志/心理暗示类机制；每日自动流水线产出 |
| 2026-10-15 | 194 | 1 | — | 每日巡检（水族馆视觉诡计：玻璃反射几何规律 vs 目击证人证词，揭穿保育员借观测走廊反射盲区被误认嫁祸同事掩盖真凶身份）；连续第三天切换不同诡计类型；每日自动流水线产出 |
| 2026-10-16 | 195 | 1 | — | 每日巡检（电池检测认证：独立云端测试记录 vs 人工签发合格证书，揭穿实验室主管调换批次编号让不合格电池顶着合格证书流入市场）；连续三天换型后适度回归设备记录类机制，手法改用批次编号调换的新变体；每日自动流水线产出 |
| 2026-10-17 | 196 | 1 | — | 每日巡检（经典时间诡计：均时差天文常数 vs 未修正的日晷证词时间，揭穿讲解员利用真太阳时与标准时间十四分钟偏差为自己伪造不在场窗口）；继续风格多样化，首次采用非设备日志类的纯时间知识诡计；每日自动流水线产出 |
| 2026-10-18 | 197 | 1 | — | 每日巡检（文字/方言同音诡计：门禁刷卡身份记录 vs 登记本口音代笔姓名，揭穿后台主管利用姓氏方言同音让登记员误记姓名嫁祸同事脱离嫌疑）；继续风格多样化，首次采用方言同音字类文字诡计；每日自动流水线产出 |
| 2026-10-19 | 198 | 1 | — | 每日巡检（本格密室诡计：门框铰链侧磨损痕迹 vs「反锁密室排除他杀」的结案认定，揭穿修复工匠主管利用传统暗销门轴可拆卸工艺卸门行凶再装回伪造密室）；继续风格多样化，首次采用非设备日志类的本格密室诡计；每日自动流水线产出 |
| 2026-10-20 | 199 | 1 | — | 每日巡检（临终留言诡计：汉字规范笔顺鉴定 vs 仅凭外观判断的刻痕字形认定，揭穿学员利用笔顺相近让无辜同学被误指认而自己逃脱嫌疑）；连续第七天切换不同诡计类型，首次采用笔顺鉴定类临终留言诡计；每日自动流水线产出 |
| 2026-10-21 | 200 | 1 | — | 【第200篇里程碑】每日巡检（矿井瓦斯监测：独立传感器原始采样记录 vs 人工安全生产日报，揭穿安全主管私自拉长采样周期让瞬时超标峰值系统性漏采掩盖瓦斯涌出风险）；适度回归设备记录类招牌机制，手法改用采样周期拉长导致漏采的全新变体；每日自动流水线产出 |
| 2026-10-22 | 201 | 1 | — | 每日巡检（不在场证明破解：丛林路径实测步行耗时下限 vs 关卡监督员编造的目击时刻，揭穿监督员离岗破坏防护装置致学员坠落后编造过早的目击时间掩盖离岗事实）；纯证词/动线逻辑矛盾类型，不涉及任何电子设备记录；每日自动流水线产出 |
| 2026-10-23 | 202 | 1 | — | 每日巡检（叙述性诡计：投稿手稿「虚构情节」细节 vs 从未公开的现场勘查记录，揭穿作家把亲身作案细节写进小说当作虚构发布，利用「手稿默认是虚构」的叙事前提隐藏真相）；首次采用纯文本叙事层面的诡计机制；每日自动流水线产出 |
| 2026-10-24 | 203 | 1 | — | 每日巡检（身份伪装诡计：编号布条领取记录 vs 人工考勤签到，揭穿助教借用离场同事留下的编号布条冒充其完成护具检修实则动手破坏）；首次采用非方言类的纯外部标识物身份冒用机制；每日自动流水线产出 |
| 2026-10-25 ～ 2026-10-31 | — | — | — | 用户要求暂停每日巡检流水线，Routine 禁用；11-01 按计划重新启用（当日未产出新案卷） |
| 2026-11-02 | 204 | 1 | — | 每日巡检（设备记录：风机叶片双传感器冗余系统 A 号报警后被远程禁用 vs 仅凭 B 号正常读数生成的「结构健康」报告，揭穿维护主管为避免停机检修影响发电量考核掐断报警传感器）；暂停恢复后首篇，手法改用双传感器冗余禁用的新变体；每日自动流水线产出 |
| 2026-11-03 | 205 | 1 | — | 每日巡检（心理误导：魔术设计手册量化的 18 秒注意力转移窗口 vs 在场人员「没注意到任何人」的证词，揭穿助理魔术师利用这套把戏的注意力盲区离场行凶）；换用与 192 记忆植入完全不同的心理学机制；每日自动流水线产出 |
| 2026-11-04 | 206 | 1 | — | 每日巡检（声学诡计：录音棚驻波死点声学测绘 vs 控制室「全程没有异常」的证词，揭穿制作人利用棚内声学死点在该位置行凶而证人确实什么都没听到）；换用与 193 回声指纹完全不同的声学机制；每日自动流水线产出 |
| 2026-11-05 | 207 | 1 | — | 每日巡检（视觉诡计：强制透视展厅技术图纸的视觉错位范围 vs 讲解员「清楚看到安全观景台」的证词，揭穿技术总监利用展厅本身的强制透视设计让证人误判其所在位置）；换用与 194 反射盲区完全不同的视觉几何机制；每日自动流水线产出 |
| 2026-11-06 | 208 | 1 | — | 每日巡检（设备记录：钢缆张力监测系统基线被人为重新设定至已损伤状态 vs 「偏差正常，钢缆状态良好」的评估报告，揭穿维护主管为避免停运换缆影响旅游旺季收入掩盖钢缆永久性损伤）；适度回归设备记录类招牌机制，手法改用基线污染的新变体；每日自动流水线产出 |
| 2026-11-07 | 209 | 1 | — | 每日巡检（经典时间诡计：国家天文台官方历书闰六月记载 vs 忽略闰月简化换算的「到期日提醒」函件，揭穿合伙人故意漏算闰月将合同到期日提前一个月激化分红纠纷致人受伤）；换用与 196 均时差完全不同的历法机制；每日自动流水线产出 |
| 2026-11-08 | 210 | 1 | — | 【第210篇里程碑】每日巡检（文字诡计：遗嘱手写无标点原稿的两种断句方式 vs 当年公证处认定的归属结论，揭穿大房一方亲属利用对自己有利的错误断句掩盖家产应归幼子一方的事实）；换用与 197 方言同音完全不同的句读歧义机制；每日自动流水线产出 |
| 2026-11-09 | 211 | 1 | — | 每日巡检（本格密室诡计：门闩凹槽异常水渍痕迹 vs 「反锁密室排除他杀」的结案认定，揭穿雕刻师用预先计算融化时间的冰块卡住门闩延迟落锁伪造反锁密室）；换用与 198 门轴拆卸完全不同的冰块延迟落锁机制；每日自动流水线产出 |
| 2026-11-10 | 212 | 1 | — | 每日巡检（暴风雪山庄/自然现象：山屋须知「4900 米融雪烧开需约 50 分钟」vs 摄影师「23:10 起火、23:35 端出热汤」，揭穿热汤是事先做好装壶带上山的，所谓厨房不在场时间是编的）；刻意改变叙事骨架：清晨发现、封闭环境、现在时，不再是「复核三周前旧案的研究员被灭口」，且不再用 `物证误导` 作填充标签；每日自动流水线产出 |
| 2026-11-11 | 213 | 1 | — | 每日巡检（临终留言：死者在终审样张上把一个名字划去、另一个名字下加小点，而《校样标记约定》写明划去＝应删、下加小点＝无误保留，揭穿警方按外行直觉误读标记、扣押了被洗清的人，真凶是被划去的编务主管）；回到 `临终留言`（上次为 199），舞台改为县志办公室清晨校样室，非「深夜」；每日自动流水线产出 |
| 2026-11-12 | 214 | 1 | — | 每日巡检（叙述性诡计/动线推理：失明证人口述的「ta」被书记员整理成「他」，警方据此只查男性，而轻脚步、玉器叩扶手声、栀子花露水全部指向女性，揭穿行政社工伪造签名、推人下楼）；回到 `叙述性诡计`（上次为 202）与 `动线推理`（上次为 151），场景为周日午休的老年公寓，非「深夜」；每日自动流水线产出 |
| 2026-11-13 | 215 | 1 | — | 每日巡检（医药毒理/不在场证明：诊疗卡写明延迟型 α-半乳糖过敏通常 3–6 小时发作，21:20 倒推窗口只落在 16:30 下午茶，洗清晚宴与主厨，揭穿策划师把含牛油与明胶的点心换进死者那盒「素点心」）；回到 `医药毒理`（上次为 183），场景为婚礼前一天的海岛婚庆庄园，非「深夜」；每日自动流水线产出 |
| 2026-11-23 | 216 | 1 | — | 每日巡检（时间诡计/文书诡计：站里挂钟与磅单按新疆时间走、比北京时间慢两小时，撞倒的钟停在 19:48 与死者 21:36 的通话差整两小时，揭穿承包人用 19:31 县城小票伪造对错误死亡时间才成立的不在场证明，掩盖改车牌反复过磅、虚增交售量骗补）；换用与 196 均时差、209 闰月完全不同的时区/民间计时机制，场景为南疆棉花收购站，非「深夜」；每日自动流水线产出 |
| 2026-11-24 | 217 | 1 | — | 每日巡检（机械诡计/物证推理：水碓只要堰里有水就自己转一夜 vs「碓声响了一夜，人就活着」的集体误读，撞断的是打浆牌上少了的那一笔、干着的翻浆耙和打过了头的浆，揭穿合伙人回碓房杀人后在水槽洗凶器、把擦血的手巾扔进浆槽，再劈湿松柴烘干袖口赶去祠堂开会）；换用与 211 冰块延迟、213 临终留言、215 毒理、216 时区完全不同的自运行机械机制，场景为富阳湖源溪畔的竹纸作坊，非「深夜」；每日自动流水线产出 |
| 2026-11-25 | 218 | 1 | — | 每日巡检（心理误导/证词矛盾：进靛池房脱鞋、鞋尖朝外是老蓝三十年的规矩 vs 门口那双鞋鞋尖朝里、鞋底干净，成了「人在里面」的社会符号；15:08 阿婆看见的「老蓝」其实是不用踮脚、不咳、围着备用围裙的凶手，而带血的两尺布被剪掉、剩下半幅复染，所以第三架深一成）；换用与 216 时区、217 自运行机械完全不同的「预期驱动的目击 + 证词细节反噬」机制，场景为浙东运河边梅堰镇的蓝印花布染坊，初冬午后而非「深夜」；每日自动流水线产出 |

| 2026-12-01 | 219 | 1 | — | 每日巡检（自然现象/物证推理：后作木牌写明「半干的油布叠压才生热，新浸的湿布只潮不烧」 vs 那一夜会烧的六幅全摊开挂在北风里、被叠进箱的八幅却是当天下午才浸的湿布，两头都成不了自燃；火从东头第一幅的下摆起、一幅一幅往西递，下摆留着先烤干再焦再着火的过渡带，灯架板上两个桐油圈相距两寸半，揭穿凶手挪灯烤布、从外拴死后门，并借二十年前那句「油布自己着的」第二次灭口）；换用与 216 时区、217 自运行机械、218 预期目击完全不同的「行业规矩随年代失效 + 自燃条件不成立」机制，场景为塘栖广济桥东的灯铺，冬至前九天的夜里但非深夜旧骨架；每日自动流水线产出 |
| 2026-12-03 | 221 | 1 | — | 每日巡检（文书诡计/文字诡计：承志堂《胶册》上阿胶那几页被刀片刮过——苏州码子的「三」刮成「二」，剩下的两道竖之间空得下一道；全店别处的错数都守《账房规矩》第四条（朱笔划、旁写、押花押），只有这几页没有，揭穿二柜骆云生三年倒卖真阿胶、用黄明胶填坛，被头柜闻鹤年核出只剩五两，竟夜来把「三十二」刮成「二十二」并把坛填到二十二斤，被撞见后用湿滤药纱布捂死，拖回膏方房摆成喝药酒猝死；破绽在刮账那一笔的宽度、死者小本上量那道竖的铅笔、碗里黄酒与坛里白酒的差别、干着的竹酒提、棉袄后背的擦痕，以及他右手攥着的一片这家店从不进的黄明胶；避开 216–220 的时区/自运行机械/预期目击/自然现象自燃/圆廊声学，改以「老式数字里只有一二三能被一刀换掉」破案，场景为河坊街国药号后院膏方房、大雪前两天的膏方季末；每日自动流水线产出 |
| 2026-12-02 | 220 | 1 | — | 每日巡检（声学诡计/建筑诡计：圆楼一圈走马廊把贴着板壁说的悄悄话送到正对面，「半圈之外听得清清楚楚，站在中间的人一个字也听不见」 vs 施雨桐在上厅门口听见耳边的六个字、廊上却一个人也没有，揭穿外甥沈砚舟站在隔着一个天井的南面廊上、用三十多年前哄他睡觉的暗号「后梯，莫带灯」把舅舅叫下没灯的后梯，在梯脚抓住脚踝拽下，伪装成踩空）；避开 216–219 的时区/自运行机械/预期目击/自然现象与本站招牌 `仪器记录` 家族，改以「建筑本身的几何把声音聚到一个点」破案，场景为闽西永定圆楼、霜降前返潮的夜里；每日自动流水线产出 |
| 2026-12-04 | 222 | 1 | — | 每日巡检（医药毒理/物证误导：化验单上咸肉每公斤一百二十毫克、暴腌菜八十毫克，看着双双超标，可一个成年人要三克纯亚硝才致死，他吃下去的总量连百分之一都不到——「超标」两个字把案子骗了一个月；酱料老铺「硝必与盐预混、掺红曲染成暗粉、挂牌写『硝盐，勿当食盐』」是掌柜三十年的规矩，盐罐底下却埋着三指深一层纯白的粉，白硝全店只腌腊间二师傅顾长根车座铁盒里有；他三年用店里的盐、酱油和后院晾架接私活，多出四百二十斤盐、还被看见车上两只带火印的缸被掌柜算出，一句「你的手，以后不要再碰我们家的盐」逼他当夜借送酱鸭进灶间埋硝；破绽在罐里白粉埋在粗盐下、竹勺缝里的白晶、碗底那口水的浓度、门槛内侧的粉红硝盐、没上笼的酱鸭、以及死者临死前把盐罐挪到桌中盖好横勺的留样动作；避开 219–221 的自然现象自燃、圆楼声学与苏州码子文书，场景为杭州湖墅运河边恒昌南货栈后院灶间、冬至前三天的腌年货旺季；每日自动流水线产出 |
| 2026-12-05 | 223 | 1 | — | 每日巡检（视觉诡计/不在场证明：当字灯是红玻璃罩的，红光底下绿的东西是黑的；老朝奉一辈子「灯下不看玉」，赵仲鸣却说九点四十站在德兴茶馆台阶上看见他站在门口把「翡翠绿镯」举到灯前照，绿得像新叶子——可茶馆到当铺隔着一个街弯只看得见一点红光，死亡又在九点到九点半，九点半儿子敲门时前门已从里头闩死，九点四十阿茂看见门关灯亮门口无人；「被偷走」的镯子其实是赵半年前在下方桥料器张处照真镯配的料器，老朝奉造册时一称，包票一两二钱三分、戥子上九钱七分，轻二钱六分，他磕下一角攥在右手里，阴沟里拼出的碎镯正缺那一弯；撕走的清册那页墨未干，反字透出「重九钱七分，非原物」；赵十二年用料器换真玉十七件，秀兰的药钱一直是老朝奉在付，一句「钥匙留下，明天起不用来了」逼他抓起刻着「瑞和」的铜镇纸砸了两下，再从里头抽开后门的闩、留一条虚掩的缝；破绽在红灯与街弯、茶博士记的两回出去与鞋底青泥煤渣、后门从里头抽开的闩、铜镇纸字口的血、料器张粉牌上的「照样子配」、以及死者手里那片贝壳状断口的绿；避开 219–222 的自然现象自燃、圆楼声学、苏州码子文书与亚硝酸盐总量，场景为绍兴仓桥直街拐弯处的瑞和当、满当造册的第三天；每日自动流水线产出 |
| 2026-12-06 | 224 | 1 | — | 每日巡检（证词矛盾/物证推理：桑叶掐断冒白浆，沾手一见风就黑，渗进指甲缝洗不掉，要等七天蜕皮——蚕月里顾家、秀娥、承业的手都是黑的，只有二儿子仲平的手白净，他手上那层新搓出来的红和指甲缝里洗不掉的一线黑，正说明他洗过；他说初八下昼在东头剪了三担桑、夜里十点又进蚕室添了两回桑，可蚕眠定了，一整匾蚕抬着头一片桑没吃，匾底蚕沙表层干成黑硬的沙，桑架上的桑全是下昼剪的蔫叶；蚕室只一道蚕门，门口那盆六点换的新石灰上只有老人一双磨偏后跟的布鞋印，进去一行出来一行；后窗二尺高、临后河，窗台半个脚尖朝里的黑泥鞋印，灶膛口烘着的那双鞋底是同一种混碎蚌壳的滩泥；邻村王阿林初八下昼三点收到三担桑、付了十二块银元，说送桑人「手白白净净，不像养蚕的」；东头七棵桑被剪到拳；桑剪刃口新缺口正对颈侧伤口下缘的豁口；真正锁死的是他自己的话：他说十点父亲还在桑间灯下跟他说话，而阿六九点五十看见顾家的船靠上水埠、承业十点半拍门是仲平从里头开的门，十点到拍门之前只有他在场；他十点半对哥哥说「爹在后头蚕室里看蚕」，只是拦着哥哥别进桑间；避开 219–223 的自燃、圆楼声学、苏州码子文书、亚硝酸盐总量与红灯吃绿，改以「蚕月里没有一双白手」破案，场景为太湖南岸震泽镇东栅顾家的桑间与蚕室、春蚕大眠的头一夜；每日自动流水线产出 |
| 2026-12-07 | 225 | 1 | — | 每日巡检（身份伪装/动线推理：估衣铺出梅后晒伏盘点，十二件好衣账上有、架上无，下午老板把掌眼师傅陆长生叫进里间，说「今夜九点邵老板带账来，一笔一笔对，你也在场」；八点半前后陆从后门回来，在存衣房抓起铜包角的衣箱砸死正蹲着点货的师傅，八点二十到九点收拾现场、换上师傅待客的灰绸长衫和瓜皮帽；九点一刻王阿婆隔街喊「周老板还算账」，他不敢回头只抬手，九点二十邵子安来，他用师傅哑了半个月的嗓子说几句「明天再说」把客人挡回去——这一挡既拦住了对账，又让三个人替他作证师傅九点二十还活着，而他此刻「在城西的屋里」；九点三十五送走邵、上铺板锁门，九点三刻在水弄堂河埠搓袖子（血），十点回老娘处；破绽在一个咳了半个月的人一刻钟一声没咳、比邵记得的高半头、袖子短露手腕、钉掌皮鞋声，而师傅待客必换的长衫还挂在里间钩上、肩后背缝绷断两处，黑皮鞋还在钩下、鞋面一层薄灰鞋底只后跟一圈旧泥——要待客的人不会把这两样都留在屋里；阿顺听见的「你也在场」与他「老板让我回家、一夜没出门」正面冲突，老娘耳背九点就睡、邻居无人能证，河埠那个搓袖子的高个子（浅色褂子）把最后一句补齐；避开 224 证词矛盾/物证推理、223 视觉诡计/不在场证明、222 医药毒理/物证误导，改以「待客的两件东西都还在屋里」破案，场景为苏州阊门外上塘街估衣巷的「德昌估衣」、出梅第四天的闷热夜里；每日自动流水线产出 |
| 2026-12-08 | 226 | 1 | — | 每日巡检（物证推理/物证误导：装池行托一张画，画心必须朝下覆在案上，正面朝下、背面上浆，托纸才覆得平——可聚墨斋案上那幅「托到一半」的画，画心朝上，四角不压；浆盆是满的、结了皮，排刷干硬、一根浆星也没有，案面干净发干，死者右手三指只沾血不沾浆、虎口上还包着前天裁纸划开的布，秦伯安又说他这两天连排刷都捏不住；窗纸上那个弯腰的影子只有案沿那么高，案底的血从砖缝里一线一线往外渗，案角老漆完好无新伤，伤却是两寸余的圆弧、中心浅凹——那不是起身撞案角，是蹲在案下被圆而重的东西从上方砸的；凶器是西墙待取中堂地杆左端的青玉轴头，松香封碎了、三粒落进案底砖缝，装回去没拧到底、露出一线白榫，玉上新崩里嵌着擦不掉的红；死者六点吃的那半碗粥，检验吏自己的记录写着米粒还整着没化开，把死亡从戌时推到七点之前，而六点三刻到九点一刻只有闵少怀在这间屋里；他编的是八点半「拿九华堂的信到后头去，老人蹲在案前排纸，头也没抬，说了句放着吧」——案上没有那封信，匣子是空的，而九华堂正是三年里收了他十一幅二层画的上海笺扇庄；动机是一幅送回来的画：庄慕韩三年前经九华堂花八百块买走的「王石谷真迹」，印文悉反、帘纹翻在朝外那面，应敬山照光一看就知道是从自己铺子里出去的二层，下午上楼在闵少怀床底箱里翻出三幅，却没报官，只等夜里私了，庄慕韩明早要当面揭画；破绽在画心朝上、满浆盆结皮与干排刷、案角无新伤而血在案底、松香封与没拧到底的轴头、肩上那片六点就停了的冷雨、以及一个只有案沿高的影子；避开 225 身份伪装/动线推理、224 证词矛盾/物证推理、223 视觉诡计/不在场证明，改以「托纸要画心朝下」这条入门第一天的规矩破案，场景为苏州桃花坞后街的装池铺、大雪后第三日；每日自动流水线产出 |
| 2026-12-09 | 227 | 1 | — | 每日巡检（文书诡计/物证推理：义仓的老规矩——验契那天火漆尚温、一印封缄、铜闩落窝，从此匣门与闩窝锈合，不复可开；可管仓老人死前刚验过契，樟木契匣上那枚「吴氏义仓」的火漆封完好无缺，铜闩锈死在闩窝里，锁孔里的陈泥干得发硬——柜子从封印之后就再没开过，真契只能在封印之前就被换掉；而封印前唯一有机会单独碰到铁皮柜的，就是验契那天下午借着修仓架、把蛀坏仓架卸在柜门前又借潮气要探为由支开老人的堂侄吴双寿；管仓老人自己认出了这一层：柜门上那层他抹了二十六年的浮灰没有动过，验契册子头一页「火漆尚温，一印封缄」那一行被他折了角、用烟针划了墨线——他晚了一天一夜对账，亥时被吴双寿从舱口用木斗砸死，门又被人从外面顺手闩上，可管仓的人夜里从来都是从里面闩门的；避开 226 装池行画心朝下、225 冒充活人、224 蚕月黑手、223 红灯吃绿，改以「封印之后柜子根本打不开」破案，场景为徽州府岩镇吴氏世租房仓间、腊月验契次日夜里；每日自动流水线产出 |
| 2026-12-10 | 228 | 1 | — | 每日巡检（自然现象/时间诡计：盐场人人都知道盐吃潮——干盐能把衣服里头的潮气吸干，一夜下来领口、袖口结一层细白盐霜；团正死在塘下引水沟的沟底，人都说是大潮夜守水头失足，可他棉袄面子糊着沟泥、里子干得发硬，领口里侧结着盐霜，指甲缝里是干盐不是沟泥，棉裤只湿到小腿——在沟里泡了半宿的人结不出这种霜；他死在潮头到闸门（子时三刻）之前：尸僵上下遍及、十指掰不动，往前推是亥时，而放潮的钟点正是凶手的不在场证明。真相是内侄司秤应鸿庆三年把官秤的砣底锉开灌四钱铅，一秤二百斤少记一斤，一年四千五百斤私盐每月大潮夜从塘顶放绳交给慈溪船户水根；三日后场署验秤，老人已用指甲在铅面掐了一道印、刮一片铅包进油纸揣在怀里，当夜到盐坨边确认仓里的盐，他转身从盐坨壳下摸出原配的官砣（五斤二两，藏在盐里等年底验秤换回）从背后顿死，尸塞进掏空的盐坨，提老人的官灯上塘搁在闸屋窗台假装他还在守潮，子时三刻叫阿六扳闸做下不在场，寅时末水落才把尸拖进只剩脚踝水的引水沟；避开 227 火漆封印/物证推理、226 画心朝下、225 冒充活人、224 蚕月黑手，改以「盐把潮气吃干」这条盐场常识破案，场景为杭州湾南岸余姚场姚家埠团的盐仓与塘下引水沟、大潮退尽的清晨；每日自动流水线产出 |
| 2026-12-11 | 229 | 1 | — | 每日巡检（机械诡计/密室：油坊的人都知道「绳没有三年以内断的」——磨断的绳茬口是散的、长短不齐，而梁钩上那副断口九股黄麻有七股齐平如切、覆着细密斜齿痕；掌榨师傅程有根三年在油沟尽头用活榉木闸板每榨抽底油三斤，账要被初十的对账穿帮，初五借口换新吊绳、初八晚饭离席半刻锯断九股中的七股，把归锤的差事二十年来头一回让给坊主——师父守榨头夜三更亲手吊起三百斤的千斤锤，绳在梁钩上断，锤落人亡；他出门时顺手一带，那扇下榫松了半个月、「用力一带闩自己跳进窝」的门替他反锁出一场谁也走不出去的意外，断了的路留在梁上、攥在死者手里，栽给船老大宋慕陶的两只油篓反倒成了初八夜还有一榨私油的铁证；避开 228 盐吃潮、227 火漆封印、226 画心朝下、225 冒充活人，改以「磨断的茬是散的，锯断的才是齐的」破案，场景为皖南贵池梅街恒泰油坊的榨间、冬至前三日头一夜上榨；每日自动流水线产出 |
| 2026-12-12 | 230 | 1 | — | 每日巡检（医药毒理/物证推理：缸场的人都知道「不扇就探头的，三年里倒过两个」——醪面破泡出的气比空气重，沉在缸口一尺内，开耙前先扇三下再探头；酒头脑茹敬山死在第七缸边，脸埋在醪里，仵作一句「酒气闷倒、栽缸呛死」就收了笔，这地方三年真倒过两个。可他那双手在身后、手背朝上、十指往里钧，指甲缝里塞满缸外壁的稻草泥，掌心却是缸里的醪——撑住的在缸里、抓住的在缸外，他当时正在往外爬；缸外壁离地二尺一寸被蹭掉两块泥、印着棉裤布纹，是膝；后颈一片四指宽的淤，拇指落在另一侧。第二层是那缸为什么烫：十二缸同日落、同量水（糯米一石二斗、麦曲二十斤、酒药四两、水六斗），只有第七缸泡厚两指、面高一指、缸壁到清早还温，比别缸早一个多时辰到二耙火候；灶上汤罐少了半桶（这个季节一夜只蒸掉一指），罐沿一圈挂着浮灰的水线，缸场稻草灰上从灶间后门到第七缸一串滴痕、边上冻了薄冰、只到第七缸就断；第七缸背后草垛阴影里两个并排的深脚印，朝缸、踩得极实。二师傅邵长生十八年等那个位子，半年来三指贴不住缸壁的手抖被师傅看出来，头耙那顿晚饭桌上师傅当众撤了他的缸、转口叫十六岁的阿沅学看火；他戌时三刻提半桶烫缸水倒进第七缸催熟，等师傅戌时末摸缸、打发徒弟、亥时初一个人提灯过去，探头时被酒气闷倒——却撑着缸内壁把脸顶出来、翻手抓住外沿往上爬，他从影子走出来一只手按在后颈上；他以为这是一场意外，可气闷得倒人，没长手；避开 229 断绳茬口、228 盐吃潮、227 火漆封印、226 画心朝下，改以「一双手撑住的在缸里、抓住的在缸外」破案，场景为绍兴东浦沈记酒坊的缸场与灶间、冬酿落缸后第三夜；每日自动流水线产出 |
| 2026-12-13 | 231 | 1 | — | 每日巡检（建筑诡计/不在场证明：走碇步的人「灯照石不照水」，淹了的石跟水同色，所以他们数着石头走、从不低头找；碇步石又靠三块两寸厚的垫脚找平，三点定一个面，缺一个角石就往那个角倒——这两条只有本村石匠知道的常识，被人拿来当刀。老石匠钟石根死在第七块石边，额角磕在第八块石棱上，灯落水灭；全村都说那夜水没涨、石头都露着，这话是真的：矮下去的不是水，是石头。第七块石顶面成了斜面，东南角沉到水下两寸，底下三块垫脚只剩两块，缺的那块两寸垫石带着他三十年不变的錾号（一竖两点），躺在下游第八、九块之间的石缝里，泥是新的；他的石簿上写着「七号，三垫，高一指」（旁边画了东南的三角）。凶手是碇步会司事、他的族侄钟立本——十六岁随叔父学石匠七年，二十三岁去管账十八年；三年里会仓短五十七石，秋洪冲歪十一块石，岁修料的脚力钱四百二十文照收而石一块未买（叔父自补边料），同一批石又以「邻村陈家旧料」一钱二分银一块卖给桥工葛茂林砌进桥基，一个石头卖两回；而桥基三块石上一二七、一三一、一四六的号没打废号的叉，说明它们从没上过碇步，老人下晌当众问过石的来历、说了「明早叫会里人一起来看」，当晚就出了事。立本亥时提圆竹罩灯蹲在北岸水口，把右手伸进水里摸出那块垫脚丢进下游，回屋让灯亮着当不在场；亥时末老人数着石头过溪，一脚踩在斜面上滑进石缝。破绽在水没涨而石矮了两寸、三块垫脚只剩两块、圆灯蹲在水口的证词与屋里灯亮到半夜的不在场、他右袖口里侧湿过一圈而裤腿是干的（站在水里的人湿裤腿，蹲在岸上伸手的人湿袖口）、圆灯罩底的溪沙泥星、指甲崩口，以及账页记到八十九石就断、底下换了支笔；避开 230 酒气闷倒/医药毒理、229 断绳茬口/密室（与「磨断的茬是散的」完全不同：这篇没有任何工具痕迹，只有一块被拿掉垫脚的石头）、228 盐吃潮/潮汐、227 火漆封印、226 画心朝下、225 冒充活人，也与 217 水碓堰闸不同（那篇靠堰里水没断，这篇水位一寸未变）；场景为处州府丽水县柘溪边的宕口村与永济碇、十一月二十八月尽溪瘦；每日自动流水线产出 |

**质量标杆案卷**：`001`（早期完整版）、`091`（进阶批次范例）。

---

## 线索文章写作规范

### 标准结构（硬性）

每篇线索文章的固定格式：

```
---
title: "文章标题"
summary: "一句话摘要，点出核心线索价值"
publishedAt: "YYYY-MM-DD"
order: N
---

[开头段落，1-2句，用具体场景或对话引出核心概念]

## 一、[第一节主题]
[完整段落 + 少量 bullet，每条 bullet 有解释句]

## 二、[第二节主题]

## 三、[第三节主题]

## 四、[第四节主题]

## 五、怎么用

1. **[动词短语]**：[一句完整说明]
2. ...（共5条）

[主题结语，1-2句]

真相从不明说。有时，它就……
```

### 语言标准（目标读者：高中生）

**粗体用法——只做一件事：点出该 bullet 最重要的那个词**

- 每条 bullet 只加粗开头的核心关键词，后面的说明句不加粗
- 一个句子里粗体词不超过 1 个
- "五、怎么用"的每个步骤只加粗开头动词短语
- 不在段落正文句子中间加粗

```
✗ 错误示例（一句话5个粗体）：
互锁证明是**集体编织**：每人只承担**一小段真实**，缝隙用**人情与恐惧**缝合，拆法是**找网中**那一格。

✓ 正确示例（一条bullet只加粗开头词）：
- **环状互锁**：甲证乙、乙证丙、丙再证甲。这种链条的弱点是最中间那个节点——断开它，整条链就失去支撑。
```

**句子结构——完整、自然，不做电报**

- 每句话有明确的主语，不省略
- 一个 bullet 最少两句话：第一句描述现象，第二句解释含义或用法
- 避免用 `——` 连接超过两个分句
- 不用 `A→B→C` 这类符号代替文字说明

**词汇选择——高中生第一次读就能懂**

| 避免 | 替换为 |
|------|--------|
| "本格推理" | "推理小说" 或 "经典解谜推理"（首次出现可加括号说明） |
| "梅格雷式" | "梅格雷探长式"，或直接描述这种侦探风格 |
| "艾克罗伊德式" | 直接描述手法，不点名 |
| "动线" | "移动路线" 或 "行动路径" |
| "硬物证" | "实物证据" 或 "可验证的物证" |
| "脑内缓存" | "脑子记住" |

**每节内容——有血有肉，不是词汇表**

一个节不能只有要点列表，要有连接词和逻辑：  
"因为……所以……""这意味着……""举个例子……""关键在于……"

---

## 案卷 MDX 模板

在 `src/content/cases/` 新建 `.mdx`，复制并修改：

```mdx
---
title: "案件标题"
caseId: "101"
status: "unsolved"
difficulty: 4
types:
  - "仪器记录"   # 取自「标签词表」，1–3 个
  - "文书诡计"
scene:
  - "场景一"
  - "场景二"
readingTime: "12-16 分钟"
clueCount: 7
questions:
  - q: "案件中最核心的嫌疑人是谁？"
    choices:
      - text: "人物A"
      - text: "人物B"
      - text: "人物C"
      - text: "人物D"
    answer: 0
  - q: "最关键的作案手法或物证是什么？"
    choices:
      - text: "手法/物证A"
      - text: "手法/物证B"
      - text: "手法/物证C"
      - text: "手法/物证D"
    answer: 2
  - q: "案件的核心真相最接近哪个方向？"
    choices:
      - text: "方向A"
      - text: "方向B"
      - text: "方向C"
      - text: "方向D"
    answer: 1
publishedAt: "2026-06-20"
summary: "一句话摘要，点明核心矛盾。"
featured: false
---

import PersonCard from '../../components/PersonCard.astro';
import TestimonyBlock from '../../components/TestimonyBlock.astro';
import EvidenceList from '../../components/EvidenceList.astro';
import DeductionQuestions from '../../components/DeductionQuestions.astro';
import DetectiveNotes from '../../components/DetectiveNotes.astro';
import RevealAnswer from '../../components/RevealAnswer.astro';

export const evidence = [
  { label: "物证一。", detail: "" },
  { label: "物证二。", detail: "红鲱鱼：指向错误嫌疑人。" },
  // …共 7 条，勿用 ** 加粗
];

## 一、案发
（2–3 段叙事；开场抛出矛盾，点名多名在场者）

---

## 二、人物

<PersonCard name="死者" … />
<PersonCard name="真凶" … />
<PersonCard name="红鲱鱼甲" … />
<PersonCard name="红鲱鱼乙" … />
<PersonCard name="证人/同事" … />
<!-- 共 5–6 人 -->

---

## 三、证词

<TestimonyBlock speaker="真凶" time="问询时">“…”</TestimonyBlock>
<TestimonyBlock speaker="红鲱鱼甲" time="…">“…”</TestimonyBlock>
<TestimonyBlock speaker="红鲱鱼乙" time="…">“…”</TestimonyBlock>
<TestimonyBlock speaker="证人" time="…">“…”</TestimonyBlock>
<!-- 共 4 段，互相矛盾 -->

---

## 四、物证

<EvidenceList caseId="101" items={evidence} />

---

## 五、推理问题

<DeductionQuestions questions={["…", "…", "…", "…", "…"]} />

---

## 六、你的推理

在打开答案前，写下你的判断：谁在说谎？哪条线索最可疑？

<DetectiveNotes caseId="101" />

---

## 七、揭晓真相

<RevealAnswer>

### 真相
（凶手、手法、动机；说明红鲱鱼为何有效）

### 关键矛盾
（一句点题）

### 伏笔解析
1. 线索一——说明。
2. …
（共 6–7 条，勿用 **）

真相从不明说。它只能被推断。

</RevealAnswer>
```

### Astro 组件开发注意事项

**`<style is:global>` 陷阱**：Astro `<style>` 块编译后会给选择器附加 `[data-astro-cid-xxx]` 属性限定符。但通过 `innerHTML` 或 `document.createElement` 在客户端脚本里动态创建的元素**不携带**该属性，导致 scoped 样式静默失效。凡是组件通过 JS 构建 DOM（如 `DetectiveNotes`、`CaseSummary`），必须使用 `<style is:global>`，并确保 class 名称唯一（`deduction__`、`case-summary__` 前缀已足够唯一）。

**案件总结排版**：`CaseSummary` 使用全局样式恢复了揭晓后的物证识别、推理判断统计行及逐题详情排版。浏览器冒烟测试覆盖动态生成的统计行和逐题详情的布局。

### frontmatter 字段（`src/content.config.ts`）

| 字段 | 类型 | 说明 |
|------|------|------|
| `title` | string | 中文标题 |
| `caseId` | string | 三位编号，与 `publishedAt` 顺序一致 |
| `status` | `unsolved` \| `solved` | 默认 `unsolved` |
| `difficulty` | 1–5 | 整数 |
| `types` | enum[] | 诡计/机制标签，1–3 个，**只能取自下方「标签词表」**（`content.config.ts` 的 `CASE_TYPES` 用 `z.enum` 校验，写错 `pnpm check` 会报错） |
| `scene` | string[] | 场景标签，通常 2 个 |
| `readingTime` | string | 如 `"10-13 分钟"` |
| `clueCount` | number | 通常 7 |
| `hints` | string[]? | 折叠提示列表（可选） |
| `questions` | array? | 推理判断选择题，格式见下（可选，默认使用通用题） |
| `publishedAt` | date | 发布日期 |
| `summary` | string | 卡片摘要 |
| `featured` | boolean | 是否精选 |

#### 标签词表（`types`）

共 21 个规范标签（2026-11-09 由 135 个自由文本标签归并而来）。新增/修改标签须同时改 `src/content.config.ts` 的 `CASE_TYPES` 与本表；首页「案件类型」入口与档案页筛选直接使用这些字符串。

| 标签 | 含义 / 归并来源 |
|------|----------------|
| `密室` | 密室、假密室、不可能犯罪、消失诡计、锁室机关 |
| `建筑诡计` | 利用建筑结构：暗门、夹层、隐藏通道、空间错位 |
| `暴风雪山庄` | 封闭环境 + 人员名单（封闭空间、名单诡计、多人犯罪） |
| `不在场证明` | 不在场证明与地点伪证 |
| `动线推理` | 行动路线、脚印、闭馆动线 |
| `时间诡计` | 时间线、时间鉴定、历法/钟表/刻度类（含原「时间线诡计」「经典时间诡计」） |
| `证词矛盾` | 证词前后矛盾、群体证言、红鲱鱼证人、知情伪装 |
| `叙述性诡计` | 叙述/视角层面的误导 |
| `物证推理` | 泛指的物证观察与推断（惯用手、日常细节、现场重建等） |
| `物证误导` | 栽赃、调换、隐藏物证、自杀伪装 |
| `文书诡计` | 文书/票据/笔迹/印泥/邮戳/遗书等伪造或篡改 |
| `仪器记录` | 独立仪器或系统记录 vs 人工报告（本站招牌机制家族；**风格集中检查以此标签为准**） |
| `身份伪装` | 身份冒用、误认、置换 |
| `心理误导` | 心理学手法、注意力与记忆 |
| `声学诡计` | 声音传播、录音、回声 |
| `视觉诡计` | 镜像、监控、视角、视错觉 |
| `机械诡计` | 机械延时、装置、剧场机关 |
| `临终留言` | 死者留下的信息 |
| `文字诡计` | 文字游戏、谐音、句读歧义 |
| `自然现象` | 气象、天文、潮汐、植物、热力学、燃烧 |
| `医药毒理` | 毒杀、药物、化学与法医物证 |

规则：每篇 1–3 个标签（通常 2 个），**描述怎么破案，不写作家流派**（塞耶斯式、硬汉派等）也不写动机或场景词（敲诈、保险诈骗、监控）。2026-11-09 归并时已移除这类流派/动机/场景标签；历史见 git。

#### `questions` 格式

```yaml
questions:
  - q: "题目文字"
    choices:
      - text: "选项A"
      - text: "选项B"
      - text: "选项C"
      - text: "选项D"
    answer: 2        # 正确选项的 0-based 下标（0=A, 1=B, 2=C, 3=D）
```

每案 **3 题**，建议覆盖：Q1 核心嫌疑人、Q2 关键物证/手法、Q3 真相方向。未设 `questions` 时组件回退至 3 道通用题（无答案评分）。

---

## 案卷一览（001–231）

| caseId | 标题 | slug | ★ |
|--------|------|------|---|
| 001 | 暴风雨之夜的第七位客人 | `the-storm-villa` | ★ |
| 002 | 楼梯间的两面镜子 | `the-stairwell-mirror` | ★ |
| 003 | 滑墙画廊 | `the-sliding-wall-gallery` | ★ |
| 004 | 纸门后的第三个房间 | `the-paper-screen-room` | ★ |
| 005 | 霓虹窗上的倒影 | `the-neon-reflection` | ★ |
| 006 | 湖里的那个人 | `the-misidentified-man` | ★ |
| 007 | 墙那边的笑声 | `the-laughter-through-the-wall` | ★ |
| 008 | 最后一页不是遗书 | `the-last-page` | |
| 009 | 最后一根烟 | `the-last-cigarette` | |
| 010 | 爵士俱乐部后门 | `the-jazz-club-backdoor` | ★ |
| 011 | 空展台上的倒影 | `the-empty-mannequin` | |
| 012 | 临终那行字 | `the-dying-scrawl` | ★ |
| 013 | 黄昏雨窗 | `the-dusk-rain-window` | |
| 014 | 配重落下的那一刻 | `the-delayed-counterweight` | |
| 015 | 交叉时刻表 | `the-crossing-timetable` | ★ |
| 016 | 固定座位的常客 | `the-cafe-regular` | |
| 017 | 没有脚印的雪地 | `snow-without-footprints` | ★ |
| 018 | 同一壶里的毒 | `poison-in-the-last-cube` | ★ |
| 019 | 凌晨 2:17 的电梯 | `elevator-at-2-17` | ★ |
| 020 | 雨夜旅馆的第三个杯子 | `third-cup-in-the-rainy-inn` | ★ |
| 021 | 宣读遗嘱的二十秒 | `the-will-reading` | |
| 022 | 寡妇的信封 | `the-widows-envelope` | ★ |
| 023 | 完美的镜子 | `the-perfect-mirror` | ★ |
| 024 | 第十位客人 | `the-tenth-guest` | ★ |
| 025 | 通往虚无的特快 | `the-express-to-nowhere` | ★ |
| 026 | 会移动的椅子 | `the-moving-chair` | |
| 027 | 时钟的不在场证明 | `the-clockwork-alibi` | |
| 028 | 最后一个字 | `the-dying-word` | |
| 029 | 最后一张牌 | `the-final-card` | |
| 030 | 隐藏的钥匙 | `the-hidden-key` | |
| 031 | 消失的客人 | `the-missing-guest` | |
| 032 | 红心王后的留言 | `the-queen-of-hearts-message` | |
| 033 | 榻榻米的误差 | `the-tatami-count` | |
| 034 | 消失的灯 | `the-vanishing-lamp` | ★ |
| 035 | 第六位证人 | `the-sixth-witness` | |
| 036 | 花圈上的露水 | `the-dew-on-the-wreath` | |
| 037 | 阅览室的眼镜 | `the-reading-room-glasses` | |
| 038 | 颠倒的结 | `the-inverted-knot` | |
| 039 | 不完整的棋局 | `the-unfinished-game` | ★ |
| 040 | 霜上的半个名字 | `the-half-name-in-frost` | ★ |
| 041 | 显影之间 | `between-exposures` | |
| 042 | 怀表慢了四分钟 | `the-watch-four-minutes-slow` | |
| 043 | 多说的那一句 | `the-sentence-too-many` | |
| 044 | 双人房的单数 | `the-odd-number-in-the-double-room` | |
| 045 | 最干净的指纹 | `the-cleanest-fingerprint` | |
| 046 | 灯塔的门闩 | `the-lighthouse-bolt` | |
| 047 | 白大褂 | `the-white-coat` | |
| 048 | 同一片海 | `the-same-sea` | |
| 049 | 分不清的红与绿 | `red-and-green` | |
| 050 | 颠倒的号码 | `the-upside-down-number` | |
| 051 | 隔水的枪声 | `the-shot-across-the-water` | |
| 052 | 蜡烛烧到第几格 | `how-far-the-candle-burned` | |
| 053 | 左手沏的茶 | `tea-poured-with-the-left-hand` | |
| 054 | 退潮线 | `the-receding-tide-line` | |
| 055 | 无人去翻的唱片 | `the-record-nobody-flipped` | |
| 056 | 镜厅里的对门 | `the-opposite-door-in-the-mirror-hall` | ★ |
| 057 | 冰楔托住的画框 | `the-frame-held-by-ice` | |
| 058 | 少了一点的「未」 | `the-dot-missing-from-wei` | ★ |
| 059 | 雪径上的双向印 | `the-prints-that-walked-both-ways` | |
| 060 | 檐角还在滴水 | `the-eaves-still-dripping` | |
| 061 | 书签折角的那一页 | `the-dog-eared-page-mark` | |
| 062 | 卧铺上的冷茶 | `the-cold-tea-on-the-sleeper-berth` | ★ |
| 063 | 未落完的一手 | `the-unfinished-move-in-go` | |
| 064 | 双墙间的檀香 | `the-sandalwood-between-the-walls` | |
| 065 | 太整齐的碎瓷 | `the-too-neat-porcelain-shards` | |
| 066 | 红灯区外的脚印 | `the-footprint-outside-the-red-zone` | ★ |
| 067 | 印泥深浅不一 | `the-seal-with-uneven-pressure` | |
| 068 | 湿绳迟断的幕坠 | `the-wet-rope-that-broke-late` | |
| 069 | 干砚旁的润笔 | `the-moist-brush-by-dry-inkstone` | |
| 070 | 偏移的星图 | `the-shift-on-the-star-chart` | ★ |
| 071 | 压在底稿下的那封信 | `the-letter-in-the-bottom-sheet` | ★ |
| 072 | 互锁的不在场 | `the-alibi-that-locks-each-other` | ★ |
| 073 | 食梯绳上的油渍 | `the-dumbwaiter-rope-grease` | |
| 074 | 玻璃门后的弯弹 | `the-bullet-that-bent-at-the-glass-door` | |
| 075 | 三瓶墨水的三角 | `the-triangle-of-ink-bottles` | ★ |
| 076 | 陌生人的围裙结 | `the-apron-knot-of-a-stranger` | |
| 077 | 多出十公分的房间 | `the-room-that-gained-ten-centimeters` | |
| 078 | 慢上一刻的客厅钟 | `the-slow-parlor-clock` | |
| 079 | 日历上被圈的日子 | `the-circled-dates-on-the-calendar` | |
| 080 | 永远用不完的那一粒 | `the-one-pill-that-never-ran-out` | |
| 081 | 骑不上坡的自行车 | `the-bicycle-that-could-not-climb-the-hill` | |
| 082 | 燃得过快的香 | `the-incense-that-burned-too-fast` | |
| 083 | 听错墙的那场争吵 | `the-quarrel-heard-from-the-wrong-wall` | |
| 084 | 楼梯间的不对称负重 | `the-asymmetric-burden-in-the-stairwell` | |
| 085 | 来自更低处的伤口 | `the-wound-from-a-shorter-hand` | |
| 086 | 封蜡未破，酒却淡了 | `the-seal-unbroken-but-the-proof-was-gone` | |
| 087 | 四斤，不是司机 | `the-four-jin-not-the-driver` | ★ |
| 088 | 两端同时燃的烛 | `the-candle-burned-from-both-ends` | ★ |
| 089 | 录音里裂开的那一声 | `the-voice-that-split-on-the-recording` | |
| 090 | 略去保险柜的那份报告 | `the-report-that-omitted-the-safe` | ★ |
| 091 | 昨日录像里的外套 | `the-coat-from-yesterdays-reel` | |
| 092 | 盖了两次的邮戳 | `the-stamp-cancelled-twice` | |
| 093 | 先断的 E 弦 | `the-e-string-snapped-first` | ★ |
| 094 | 墨水干涸的那一行 | `the-guest-book-with-dry-ink` | |
| 095 | 内侧结霜的玻璃 | `the-frost-inside-the-greenhouse` | |
| 096 | 链斗空了一拍 | `the-paternoster-skipped-a-beat` | |
| 097 | 打烊架上尚温的面包 | `the-warm-loaf-on-the-closing-shelf` | |
| 098 | 挂钩上的黄铜钥匙 | `the-brass-key-still-on-the-hook` | ★ |
| 099 | 没有咸味的潮池 | `the-tide-pool-without-salt` | |
| 100 | 七号座留下的竞拍牌 | `the-paddle-left-at-lot-seven` | ★ |
| 101 | 断电的七点四十三 | `the-clock-that-stopped-at-seven-forty-three` | |
| 102 | 未接通的电话 | `the-call-that-never-connected` | |
| 103 | 午后的阴影 | `the-afternoon-shadow` | |
| 104 | 鞋底的草籽 | `seeds-in-the-sole` | |
| 105 | 早了两小时的回信 | `the-reply-that-came-too-early` | |
| 106 | 从未关严的通风口 | `the-vent-that-was-never-closed` | ★ |
| 107 | 少了一行的庭审笔录 | `the-transcript-with-one-less-line` | |
| 108 | 温室读数偏高一度 | `the-greenhouse-reading-one-degree-high` | ★ |
| 109 | 送错楼层的包裹 | `the-parcel-left-on-the-wrong-floor` | |
| 110 | 干得过慢的罩光漆 | `the-varnish-that-dried-too-slow` | ★ |
| 111 | 翻过两次的账页 | `the-ledger-page-turned-twice` | ★ |
| 112 | 低了半音的汽笛 | `the-ferry-whistle-half-a-tone-low` | |
| 113 | 对准错楼层的望远镜 | `the-telescope-on-the-wrong-floor` | |
| 114 | 向里延伸的面包屑 | `the-breadcrumb-trail-leading-inward` | |
| 115 | 左边未干的印泥 | `the-stamp-pad-wet-on-the-left` | ★ |
| 116 | 停在两层之间的电梯 | `the-elevator-stopped-between-two-floors` | |
| 117 | 被偷走的棋钟分钟 | `the-chess-clock-with-stolen-minutes` | ★ |
| 118 | 暴雨前被倒空的雨量筒 | `the-rain-gauge-emptied-before-the-storm` | |
| 119 | 只起雾一侧的镜子 | `the-mirror-fogged-on-one-side-only` | |
| 120 | 早一天还回来的馆藏书 | `the-library-book-returned-one-day-early` | ★ |
| 121 | 剧本杀馆的最后一局 | `the-last-round-in-the-larp-room` | |
| 122 | 凌晨四点的兰花 | `the-dawn-flower-market` | |
| 123 | 最后一份委托书 | `the-last-brief` | |
| 124 | 暴雪木屋的脚印 | `the-snowbound-cabin` | |
| 125 | 录音棚最后一轨 | `the-last-take` | |
| 126 | 闭馆之后 | `the-museum-after-hours` | |
| 127 | 第二泡茶 | `the-second-steeping` | |
| 128 | 那张鉴定书 | `the-forged-certificate` | |
| 129 | 从未起飞的登机口 | `the-gate-that-never-departed` | |
| 130 | 错误的那一颗 | `the-wrong-pill` | |
| 131 | 停尸柜编号对不上的那一格 | `the-morgue-drawer-mismatch` | ★ |
| 132 | 铅封上两个不同的号 | `the-bay-seal-two-numbers` | ★ |
| 133 | 少刷的那一站 | `the-bus-stop-never-scanned` | |
| 134 | 怀表链多出来的那一截 | `the-pocket-watch-chain-slack` | ★ |
| 135 | 批次号差了一位 | `the-dispensing-lot-one-digit` | |
| 136 | 星图差了一帧 | `the-star-log-off-by-one-frame` | ★ |
| 137 | 没有上浮记录的潜水表 | `the-dive-computer-that-never-surfaced` | |
| 138 | 敲了十三下的钟 | `the-clock-that-chimed-thirteen` | ★ |
| 139 | 没有人跑的那一棒 | `the-relay-split-that-never-ran` | |
| 140 | 太轻的那只骨灰盒 | `the-urn-that-weighed-too-little` | ★ |
| 141 | 反扣的那只快挂 | `the-carabiner-clipped-backward` | |
| 142 | 夜班印错的那一令纸 | `the-night-run-with-the-wrong-ink` | ★ |
| 143 | 温室里那粒早开的花粉 | `the-greenhouse-pollen-clock` | |
| 144 | 多走了一趟的缆车 | `the-gondola-that-counted-one-more` | ★ |
| 145 | 芯片读出另一只狗 | `the-chip-that-named-another-dog` | |
| 146 | 纬纱梭多数了一拍 | `the-weaving-shuttle-stopped-on-the-wrong-count` | ★ |
| 147 | 半夜沉下去的蜂箱秤 | `the-hive-scale-dipped-at-midnight` | |
| 148 | 色带重叠的那一分钟 | `the-ribbon-that-typed-the-same-minute` | |
| 149 | 四号道没清过的冰 | `the-zamboni-never-touched-lane-four` | |
| 150 | 救生艇点名少了一名 | `the-lifeboat-roll-call-one-short` | ★ |
| 151 | 闸机空抬的那一次 | `the-parking-gate-with-a-blank-lift` | ★ |
| 152 | 黎明跌穿的溶氧线 | `the-dissolved-oxygen-crash-at-dawn` | |
| 153 | 没人按的那道黑场 | `the-cue-that-fired-with-no-hand` | |
| 154 | 温探头挪到了隔壁缸 | `the-probe-moved-to-the-next-vat` | ★ |
| 155 | 大风夜读零的风速仪 | `the-anemometer-that-read-zero` | |
| 156 | 棘轮只认四十七次 | `the-valve-counter-with-extra-clicks` | ★ |
| 157 | 胶口错了三天 | `the-tension-chart-glued-three-days-early` | |
| 158 | 血泵算得比人诚实 | `the-dialysis-counter-that-ran-too-fast` | |
| 159 | 两个高度，一句谎 | `the-altimeter-that-reset-at-altitude` | ★ |
| 160 | 多亮了两小时的灯 | `the-uv-lamp-timer-that-lied` | |
| 161 | 话筒亮着，人却不在 | `the-playout-log-that-wasnt-live` | ★ |
| 162 | 壶是老的，窑是新的 | `the-kiln-curve-that-was-too-young` | |
| 163 | 气瓶比报告喘得更久 | `the-air-tank-log-that-lasted-too-long` | ★ |
| 164 | 项圈三周没歇过 | `the-heart-rate-collar-that-never-rested` | |
| 165 | 推力表没让一成八 | `the-thrust-log-that-outran-the-schedule` | |
| 166 | 血库冰箱暖了十二分钟 | `the-blood-fridge-that-warmed-twelve-minutes` | ★ |
| 167 | 芯片多洗了一次的那批床单 | `the-laundry-chip-that-washed-twice` | |
| 168 | 不是雷击的那次电压尖峰 | `the-scada-spike-that-wasnt-lightning` | |
| 169 | 跳过一道药浴的显影计时 | `the-color-timer-that-skipped-a-bath` | ★ |
| 170 | 午夜走平的氧化还原电位 | `the-orp-probe-that-flatlined-at-midnight` | |
| 171 | 联锁没拦住，报告拦住了 | `the-restraint-sensor-that-stayed-silent` | ★ |
| 172 | 0.4秒，刹车片没瞒住 | `the-ecu-log-that-braked-too-late` | |
| 173 | 机房热了三个钟头没人说 | `the-cooling-log-that-stayed-cold-on-paper` | |
| 174 | 地下水少了四成 | `the-irrigation-log-that-watered-past-midnight` | ★ |
| 175 | 少烧了十五度 | `the-drying-cylinder-log-that-ran-too-cool` | |
| 176 | 省掉了一道结晶 | `the-tempering-curve-that-skipped-a-step` | |
| 177 | 九分钟，浅睡过去 | `the-anesthesia-log-that-ran-shallow` | ★ |
| 178 | 浮标记得那条近路 | `the-gps-track-that-cut-the-mark` | |
| 179 | 满座，报的却是十九人 | `the-turnstile-count-the-ledger-forgot` | ★ |
| 180 | 另一双手，键盘认出来了 | `the-anti-cheat-log-that-knew-the-hands` | |
| 181 | 少烫了八度 | `the-pasteurization-log-that-ran-too-cool` | ★ |
| 182 | 故障码，清不掉 | `the-obd-log-that-never-cleared` | |
| 183 | 悄悄矮了五天的余氯 | `the-chlorine-log-that-drifted-low` | ★ |
| 184 | 计价器多走了九公里 | `the-meter-log-the-settlement-shrank` | ★ |
| 185 | 出库之后，货还在架上 | `the-scanner-log-that-never-left-the-warehouse` | |
| 186 | 渲染农场，账算多了 | `the-render-farm-log-that-overcharged-hours` | |
| 187 | 后台只认一千三百单 | `the-livestream-backend-log-that-inflated-sales` | |
| 188 | 远田，无人机没去过 | `the-flight-log-that-skipped-the-far-field` | ★ |
| 189 | 连续七小时，卫星没眨眼 | `the-satellite-log-that-never-blinked` | ★ |
| 190 | 为什么迟了十三个小时才按 | `the-voyage-recorder-that-looped-over-the-truth` | ★ |
| 191 | 阈值调高了，裂缝没停过 | `the-alarm-threshold-that-moved-with-the-crack` | ★ |
| 192 | 那张脸，是被教出来的 | `the-face-that-was-taught-not-seen` | ★ |
| 193 | 呼救声，比回声快了一步 | `the-cry-that-outran-its-own-echo` | ★ |
| 194 | 反射里站着的，从来不是他 | `the-reflection-that-stood-for-someone-else` | ★ |
| 195 | 证书是真的，电池却换了一块 | `the-certificate-that-tested-a-different-battery` | ★ |
| 196 | 慢了十四分钟的，不是日晷 | `the-sundial-that-wasnt-slow` | ★ |
| 197 | 门禁不认同音字 | `the-badge-reader-that-never-misheard` | ★ |
| 198 | 那扇门，被卸下来又装了回去 | `the-door-that-was-lifted-off-and-put-back` | ★ |
| 199 | 他到底想刻哪个字 | `the-character-he-never-finished-carving` | ★ |
| 200 | 瓦斯躲过了十分钟一次的提问 | `the-gas-spike-that-slipped-between-samples` | ★ |
| 201 | 三分钟，走不完那段丛林路 | `the-three-minutes-that-couldnt-cover-the-trail` | ★ |
| 202 | 写得太准的，从来不是虚构 | `the-chapter-that-was-too-accurate-to-be-fiction` | ★ |
| 203 | 二号还在，人已经走了 | `the-number-that-stayed-after-he-left` | ★ |
| 204 | 传感器关了，裂缝没停 | `the-sensor-they-turned-off-mid-crack` | ★ |
| 205 | 十八秒的盲区，藏进去的是人 | `the-eighteen-second-blind-spot` | ★ |
| 206 | 那个角落，声音从来传不出去 | `the-corner-where-sound-never-carried` | ★ |
| 207 | 「安全位置」根本不在那儿 | `the-safe-spot-that-was-never-there` | ★ |
| 208 | 基线动了，伤就看不见了 | `the-baseline-they-moved-after-the-damage` | ★ |
| 209 | 闰月被漏算，日子就提前了 | `the-leap-month-that-got-skipped` | ★ |
| 210 | 断句点歪了，家产就偏了 | `the-comma-that-moved-the-inheritance` | ★ |
| 211 | 冰化之前，那扇门根本没锁上 | `the-door-that-wasnt-locked-until-the-ice-melted` | ★ |
| 212 | 烧开一锅水，要五十分钟 | `the-pot-that-could-not-boil-in-twenty-minutes` | ★ |
| 213 | 校对了一辈子，他死前改了一行字 | `the-line-he-proofread-before-dying` | ★ |
| 214 | 证人只说了一个 tā | `the-witness-only-said-ta` | ★ |
| 215 | 发作在晚宴之后，下手在晚宴之前 | `the-reaction-came-after-the-feast` | ★ |
| 216 | 钟停在七点四十八，人死在九点四十八 | `the-clock-that-stopped-two-hours-early` | |
| 217 | 碓声替他说了一夜的话 | `the-hammer-that-spoke-all-night` | |
| 218 | 第三架布，比别的深一成 | `the-third-rack-one-shade-deeper` | |
| 219 | 火是顺着布，一幅一幅烧过去的 | `the-fire-that-walked-along-the-line` | |
| 220 | 那句悄悄话，绕了半圈才到他耳边 | `the-whisper-that-came-around-the-ring` | ★ |
| 221 | 抹掉一道竖，十斤胶就不见了 | `the-stroke-that-erased-ten-jin` | |
| 222 | 盐罐底的那一层雪 | `the-snow-at-the-bottom-of-the-salt-jar` | |
| 223 | 红灯底下，翡翠是黑的 | `no-green-under-the-red-lantern` | |
| 224 | 蚕月里，没有一双白手 | `no-white-hands-in-silkworm-month` | |
| 225 | 九点一刻，账桌后面不是他 | `the-man-behind-the-desk-was-not-him` | |
| 226 | 案上那幅画，画心朝上 | `the-painting-that-lay-face-up` | |
| 227 | 封是好的，柜子打不开了 | `the-seal-that-never-broke` | |
| 228 | 棉袄的里子，比面子还干 | `the-lining-that-was-drier-than-the-coat` | |
| 229 | 三天的新绳，断得像磨了三年 | `the-new-rope-that-broke-like-an-old-one` | ★ |
| 230 | 酒气闷得倒人，可它没长手 | `the-gas-that-had-no-hands` | |
| 231 | 第七块石头，矮了两寸 | `the-seventh-stone-sank-two-inches` | ★ |

★ = `featured: true`

---

## 线索一览（94 篇）

| order | 标题 | slug |
|-------|------|------|
| 1 | 如何识别证词矛盾 | `how-to-spot-testimony-contradictions` |
| 2 | 密室诡计的五种常见类型 | `five-types-of-locked-room` |
| 3 | 为什么"多余物品"往往不是多余的 | `the-superfluous-object` |
| 4 | 本格推理里的「日式现场」 | `japanese-honkaku-scenes` |
| 5 | 主持者也在场：别忽略宣读、记录、引导的人 | `the-hidden-narrator` |
| 6 | 当「超自然」成为布景 | `staged-supernatural` |
| 7 | 暴风雪山庄：为什么每个人都可疑 | `closed-circle-mystery` |
| 8 | 公平本格：作者对你负有什么义务 | `fair-play-promise` |
| 10 | 氛围即证词：法国心理悬疑在读什么 | `atmosphere-as-evidence` |
| 11 | 临终留言的七种经典手法 | `dying-message-tricks` |
| 12 | 梅格雷式细节：从一杯咖啡到一封信 | `daily-detail-inference` |
| 13 | 列车不在场证明的六种破绽 | `alibi-train-tricks` |
| 14 | 灰色动机：不是每个人都该被铐走 | `gray-motives` |
| 15 | 不可能犯罪的四种核心模式 | `impossible-crime-patterns` |
| 16 | 硬汉派的谎言：每个人都在撒谎 | `hardboiled-lie-tells` |
| 17 | 公平本格的五条铁律 | `fair-play-hidden-clues` |
| 18 | 光与影：霓虹、烟、爵士灯下的线索 | `light-shadow-clues` |
| 19 | 隐藏空间的七种设计 | `hidden-room-tricks` |
| 20 | 蛇蝎美人还是红鲱鱼？ | `femme-fatale-or-herring` |
| 21 | 移动墙体：房间转过了，门还锁着 | `moving-walls-trick` |
| 22 | 身份置换的五条检查清单 | `identity-swap-checklist` |
| 23 | 死亡时间撒谎的六种方式 | `time-of-death-lies` |
| 24 | 榻榻米算术：六叠与七叠之间 | `tatami-arithmetic` |
| 25 | 毒物进入身体的八条路径 | `poison-delivery-paths` |
| 26 | 镜像诡计：上下楼梯，可能不是同一段 | `mirror-reflection-tricks` |
| 27 | 读脚印之前，先问三个问题 | `reading-footprints` |
| 28 | 机械延迟诡计的五种设计 | `mechanical-delay-tricks` |
| 29 | 桥牌诡计：牌桌上的双重叙事 | `bridge-card-tricks` |
| 30 | 文字游戏谜题的五种类型 | `word-play-mysteries` |
| 32 | 不在场证明的四个破绽方向 | `false-alibi-techniques` |
| 37 | 现代本格推理的三大趋势 | `modern-honkaku-trends` |
| 38 | 二维码时代的公平线索 | `digital-age-fair-clues` |
| 39 | 录音里的不在场证明 | `recorded-alibi-tricks` |
| 40 | 天气是一座时钟 | `weather-as-a-clock` |
| 41 | 同时出现在两个地方 | `two-places-at-once` |
| 42 | 太完美的线索 | `the-too-perfect-clue` |
| 43 | 机关总会留下痕迹 | `every-mechanism-leaves-a-trace` |
| 44 | 职业藏不住 | `a-profession-cant-be-faked` |
| 45 | 照片能证明你在场吗 | `can-a-photo-prove-you-were-there` |
| 46 | 色盲、视角与「看见」 | `colorblindness-and-seeing` |
| 47 | 颠倒过来读 | `read-it-upside-down` |
| 48 | 声音是一把尺 | `sound-as-a-ruler` |
| 49 | 会燃烧的钟 | `clocks-that-burn` |
| 50 | 惯用手会泄密 | `handedness-tells` |
| 51 | 潮汐、露水与月亮：自然界的钟 | `natural-clocks-tide-dew-moon` |
| 52 | 唱片、磁带与进度条：记录介质里的时间 | `recording-media-as-timers` |
| 53 | 监控循环：录像也能撒谎 | `surveillance-loop-alibis` |
| 54 | 邮戳、挂号与寄达时间 | `postmark-time-traps` |
| 55 | 声响掩护：用噪音遮住动作 | `noise-as-cover` |
| 56 | 墨水干涸：笔尖写下的是时刻 | `ink-drying-clocks` |
| 57 | 冷热与假密室：温度也在推理 | `heat-cold-locked-rooms` |
| 58 | 钥匙仪式：展示、托管与调包 | `key-ceremony-tricks` |
| 59 | 泥土、花粉与「你来过这里」 | `soil-pollen-signatures` |
| 60 | 拍卖槌落下之后：身份错位 | `auction-estate-identity` |
| 61 | 滑轮、链条与动线诡计 | `pulley-chain-escapes` |
| 62 | 茶温与面包皮：餐桌上的钟 | `food-temperature-clocks` |
| 63 | 叙述省略：他没说的那一小时 | `what-narrator-omitted` |
| 64 | 拼接与频谱：数字录音的缝 | `splice-spectrum-lies` |
| 65 | 红鲱鱼审计：五问清单 | `herring-audit-checklist` |
| 66 | 互锁不在场：一张网，不是一根绳 | `woven-alibi-networks` |
| 67 | 术语陷阱：专家也会露怯 | `expert-jargon-traps` |
| 68 | 物证板怎么钉：四类标记法 | `pinning-the-evidence-board` |
| 69 | 揭晓前重读：与作者的契约 | `reread-before-reveal` |
| 70 | 误导的三层结构 | `layers-of-misdirection` |
| 71 | 从古典到案卷：灵感转化法 | `from-classics-to-cases` |
| 72 | 连读案卷：去重自检法 | `archive-reread-method` |
| 73 | 折痕与翻页：纸记得被摸过几次 | `paper-fold-turn-count` |
| 74 | 音程当作钟：校准过的谎言 | `pitch-as-mechanical-clock` |
| 75 | 视差与对准：镜头也会指错 | `parallax-and-wrong-alignment` |
| 76 | 碎屑路径：向内延伸的最后一米 | `crumb-trail-direction` |
| 77 | 印泥湿度：印章记得哪只手 | `stamp-pad-pressure-tells` |
| 78 | 层间停靠：两层之间的空档 | `elevator-between-floors-gap` |
| 79 | 棋钟与读秒：被偷走的是回合 | `chess-clock-stolen-time` |
| 80 | 雨量筒被倒空：旱地也能伪造 | `emptied-rain-gauge-tricks` |
| 81 | 镜面雾气：体温画出的站位图 | `mirror-fog-body-heat` |
| 82 | 流通记录：闭馆后的手工缝隙 | `circulation-record-gaps` |
| 83 | 边缘岗位的改写权 | `marginal-role-edit-rights` |
| 84 | 备用钥匙：例行访问里的非常时刻 | `contractor-spare-key-access` |
| 85 | 手工账与系统日志 | `manual-ledger-vs-system-log` |
| 86 | 替换装与撕标：耗材里的动机 | `swapped-consumable-labels` |
| 87 | 班组胶带：同源纤维 | `workplace-tape-fiber-match` |
| 88 | 现场热力图：温度也是证人 | `heat-map-at-crime-scenes` |
| 89 | 改派单：排班表上的时间缝 | `schedule-tampering-windows` |
| 90 | 持钥配偶：最先该查也最该疑 | `spouse-with-keys-herring` |
| 91 | 电子秤读数：重量也是时钟 | `electronic-scale-logs-as-clocks` |
| 92 | 织机梭位：机械计数改不了 | `loom-shuttle-counters-as-records` |
| 93 | 色带叠印：打字机记得每一分钟 | `typewriter-ribbon-overlap-tricks` |
| 94 | 清冰车路线：没压过的冰会留纹 | `ice-resurfacer-route-logs` |
| 95 | 点名册缺口：重复姓名在替谁站位 | `roll-call-manifest-gaps` |
| 96 | 冷链温度记录仪：门开了多久 | `cold-chain-temperature-loggers` |
| 97 | RFID 二次循环：洗一遍给账看 | `rfid-inventory-double-cycles` |
| 98 | SCADA 与天气借口：尖峰从哪来 | `scada-vs-weather-excuses` |
| 99 | 工序计时被跳过：少走的那一步 | `process-timer-skipped-steps` |
| 100 | 探头旁路与走平曲线：监测如何闭嘴 | `sensor-bypass-flatline-curves` |

新增线索：`order` 从 **101** 起，在 `src/content/clues/` 新建 `.md`。

---

## 功能一览

- 案卷详情页（档案风排版）
- **站内搜索**（`/search/`）：Pagefind 构建期静态索引（`pnpm build` 内含 `pagefind --site dist/client`），零后端；只索引案卷/线索正文（`data-pagefind-body`），**揭晓真相区已排除索引防剧透**（`RevealAnswer` 上的 `data-pagefind-ignore`）；支持 `/search/?q=词` 直达
- 案卷进度：未解 / 推理中 / 已结案（`localStorage`，揭晓后即时更新）
- 档案馆：按状态 / 难度 / 类型 / 场景筛选
- 互动物证板（重要 / 可疑 / 误导 / 排除，`localStorage`；揭晓后自动对比评分）
- **推理判断**：案卷专属选择题（每案 3 题），选项带圆形 radio 指示器（选中→红色实心），揭晓后自动评分并按题显示✓/✗/答案（`DetectiveNotes`）
- **案件总结**（`CaseSummary`）：揭晓后展示物证识别 + 推理判断综合评分（perfect / good / low 三级）及逐题选择明细（你选了X / 正确答案Y）
- 折叠揭晓（`<details>`，不持久化展开状态）
- 阅读进度条、亮暗色模式
- SEO + sitemap（带 lastmod / changefreq / priority 加权）+ Open Graph + JSON-LD
- 搜索引擎站点验证（Google / Bing / 百度，验证码填于 `src/siteConfig.ts`）
- 分享：`ShareBar`（海报 / 微信 / 小红书 / 复制图文）
- **新案卷订阅**（`/rss.xml`）：构建时生成，收录全部案卷，按 `publishedAt` 倒序，仅含标题/摘要/链接/日期/分类，不含正文与揭晓真相，防剧透；`<head>` 带 `<link rel="alternate">` 发现标签。浏览器直开时使用同源样式 `/rss.css` 排版；首页 `NewsletterBox` 提供订阅链接与可选中复制的完整地址，将地址粘贴到 RSS 阅读器的「添加订阅」即可；不收集邮箱，不依赖脚本或外部服务。
- **本周悬案**（`/weekly/`）：固定 URL、内容按「自 Unix 纪元以来的周数」对 featured 案卷取模轮换，服务端每次请求实时计算，无需每周手动换链接；专供外部分享（小红书/豆瓣等）长期引用同一地址；首页快速入口新增入口卡
- PWA：雷达眼 logo 图标（512/192/apple-touch/maskable）
- 响应式布局，支持「添加到主屏幕」

---

## 本地运行

需要 Node.js 22.23.4 或更高版本（Astro 7 的最低要求）。

```bash
pnpm install
pnpm dev          # http://localhost:4321
pnpm build
pnpm preview      # wrangler dev
pnpm check
pnpm og:export
pnpm verify:og
pnpm exec playwright install --with-deps chromium  # 首次运行浏览器测试
pnpm test:e2e
```

### 浏览器冒烟测试

`pnpm test:e2e` 自动执行生产构建（含 Pagefind），再用 `wrangler dev` 在
`http://127.0.0.1:8787` 提供 Cloudflare Worker / 静态资源；无需另开开发服务器。
仅运行 Chromium，每个测试使用独立浏览器上下文，不共享 localStorage。
覆盖物证分类循环与清除确认、推理问题勾选、判断题切换、阅读/结案状态、揭晓评分与案件总结、
结案后锁定、难度投票及刷新持久化，以及 `/weekly/` 服务端路由到真实案卷的跳转。
当前案卷没有配置 `hints`，因此真实页面未渲染提示系统，暂未覆盖顺序解锁；新增带提示的案卷时需补充该用例。
CI 的独立 `e2e` job 安装 Chromium 后运行同一命令；失败时上传 HTML 报告、截图与 trace（保留 7 天）。
本地用 `pnpm exec playwright show-report` 查看报告。

同时修复结案进度键的尾斜杠不一致：所有进度读写统一使用无尾斜杠的案卷路径，
避免刷新后难度投票消失、列表仍显示推理中。访问案卷时自动迁移旧的尾斜杠进度，
优先保留已结案状态；评分结果键保持不变。冒烟测试包含该迁移回归用例。

Windows 若 `pnpm` 报错，改用 `pnpm.cmd`。

---

## 目录结构

```
.github/workflows/     # CI：check + verify:og + build；独立 Chromium e2e job
tests/e2e/            # localStorage 交互冒烟测试
scripts/
  export-og.mjs
  generate-share-images.mjs
  generate-share-posters.mjs
  verify-og.mjs
public/
  og/cases/            # 案卷分享图（og:export 生成）
  share/cases/         # 带 QR 的海报
src/
├── components/        # CaseCard, ShareBar, RevealAnswer, EvidenceList…
├── content/
│   ├── cases/         # 案卷 .mdx
│   └── clues/         # 线索 .md
├── layouts/BaseLayout.astro
├── pages/
│   ├── index.astro
│   ├── cases/[slug].astro
│   ├── archive.astro
│   ├── clues/[slug].astro
│   ├── about.astro
│   ├── rss.xml.js      # 新案卷订阅
│   └── weekly.astro    # 本周悬案（/weekly/，固定 URL 每周轮换）
└── content.config.ts
```

---

## 部署

Cloudflare Workers Git 集成，跟踪 `main`：

| 项 | 值 |
|----|-----|
| 构建命令 | `pnpm run build` |
| Node.js | 22.23.4 或更高版本（若 Worker Builds 已设置 `NODE_VERSION`，请确认符合要求） |
| 部署命令 | `pnpm dlx wrangler deploy` |
| 说明 | 构建环境不装 devDependencies，故用 `pnpm dlx` 而非 `pnpm exec wrangler` |

> ⚠️ **「新内容不上线」排查顺序（按踩坑概率排序）：**
>
> 1. **连接的 Git 仓库是否正确**（最关键，2026-06-28 实际踩的坑）。
>    Cloudflare 仪表板 → Workers & Pages → `inferred` → Settings → Builds → **Git 存储库**，必须是 **`sheephess9527/inferred.uk`**。曾误连为 `sheephess9527/quiz-app`，导致 push 到 inferred.uk 的内容永远不会被构建。点该行 ↗ 图标可打开核对；连错就删除重连到 inferred.uk。
> 2. **部署命令**必须是 `pnpm dlx wrangler deploy`（会构建并直接发布到生产）。**不要用 `wrangler versions upload`**——它只上传不发布到生产流量，push 后线上停留旧版本。
> 3. **Deployments 标签**里最新构建是否成功（红了点进去看日志）。
> 4. **浏览器/边缘缓存**：强刷，或 Cloudflare Caching → Purge Everything。

### 路由与静态资源

Astro 保持 `output: 'server'`，Cloudflare 适配器生成 Worker 和指向 `dist/client` 的静态资源配置。预渲染案卷、线索、Pagefind 索引和分享图由 Workers Static Assets 提供；已有静态分享图在 Worker/Astro middleware 之前直接返回，响应头来自 `public/_headers`，未命中的请求交给 Worker。无需 `routes.extend.exclude` 或 `_routes.json`。

`output: 'server'`，但除下列例外，所有页面都 `export const prerender = true`，构建为 `dist/client/` 下的静态文件，由 Workers Static Assets 在 Worker 之前直接返回，**不产生 Worker 调用**（Workers 免费计划每天 10 万次请求配额只消耗在 SSR 路由上）：

| 路由 | 渲染方式 | 原因 |
|------|----------|------|
| `/`、`/archive/`、`/search/`、`/cases/`、`/clues/`、`/about/`、`/cases/*`、`/clues/*`、`/rss.xml`、`/version.json` | 预渲染（静态） | 内容只随构建变化；每次 push `main` 都会重新构建 |
| `/weekly/` | SSR | 按当前周序号实时选案，且 OG 标签需反映当周案卷（社交平台爬虫不执行 JS） |
| 404 页（`src/pages/404.astro`） | SSR | 未命中静态文件的请求本来就会进 Worker；若预渲染，adapter 直接回静态 404、跳过 middleware，旧线索 301 和 tuilis 跳转会失效 |

注意事项：

- **安全头**：静态页不经过 `src/middleware.ts`，其 CSP 等安全头来自 `public/_headers` 的 `/*` 规则；修改 CSP 时两处须同步。
- **旧线索跳转**（`CLUE_REDIRECTS`）：这些 slug 没有静态文件，请求落到 Worker，由 middleware 301。
- **别名域名**：Workers Static Assets 只能按路径决定是否先跑 Worker，不能按域名。`tuilis.com` 访问预渲染页时不经 middleware，由 `BaseLayout` 内联脚本 `location.replace` 到 `https://www.inferred.uk`（保留路径、查询串和 hash）。想要零 Worker 调用的真正 301，用免费的 Rules → Redirect Rules（每个区域免费 10 条）：tuilis.com 区域 `(http.host in {"tuilis.com" "www.tuilis.com"})` → 动态 `concat("https://www.inferred.uk", http.request.uri.path)`，保留查询串，301。裸域名 `inferred.uk` 同理。**不要用 `assets.run_worker_first: true`**，它会让每个静态请求都调用 Worker，抵消预渲染的收益。
- 新增页面时：内容不依赖请求（时间、Cookie、查询串、Host）就加 `export const prerender = true`。
- 本地验证：`pnpm build && npx wrangler dev --port 8787`，用 `curl -H "Host: tuilis.com"` 区分（静态页返回 200，SSR 路由返回 301）。

## 更新日志（精编）

### 2026-12-13 — 新案卷 231

- 新增案卷 **1 篇**（caseId 231）：《第七块石头，矮了两寸》，`types` 为 `建筑诡计` + `不在场证明`，场景为处州府丽水县柘溪边的宕口村与永济碇，十一月二十八月尽、溪瘦到一年最低。
- 核心机制：全案的钥匙是走碇步的两条常识——其一，过碇步的人「灯照石不照水」，石面白、水面黑，淹了的石跟水同色，所以他们从不低头找石，只数着石头走；其二，碇步石靠三块两寸厚的垫脚找平，三点定一个面，缺一个角石就往那个角倒，村里只有打过石的人知道。凶手不推人、不下毒、也不让水涨：他亥时蹲在北岸水口的石上，把右手伸进水里，摸出第七块石东南角那块垫脚（连同一片半寸垫片）丢进下游，石面歪了一角，东南角沉到水下两寸。老人照旧数着走，一脚踩在斜面上滑进石缝，额角磕在第八块石棱上，灯落水灭了。次日全村都说那夜水没涨——这话每个字都是真的，因为矮下去的不是水，是石头。凶手是碇步会司事、死者族侄钟立本：十六岁随叔父学石匠七年，二十三岁去管账；三年里仓谷短五十七石、十一块岁修料的脚力钱照收而石一块未买（叔父自补边料），他又把同一批石以「邻村陈家旧料」一钱二分银一块卖给桥工砌进桥基，一个石头卖了两回；而桥基石上没打废号的叉，说明它们从没上过碇步，号一查，明天就得摊在会里人面前。避开 230 酒气闷倒/医药毒理、229 断绳茬口/密室、228 盐吃潮/潮汐时间、227 火漆封印、226 画心朝下、225 冒充活人，改以「水没涨，矮的是石头」和「三块垫脚缺一个角」破案；与 217 水碓堰闸也完全不同——那篇的堰是让人自以为没断水，这一篇根本没有闸，水位一寸未变。
- 3 道 frontmatter 选择题 + 5 题 `DeductionQuestions`；7 条物证（含 1 条红鲱鱼：翁阿桥的钢钎新锈、湿到膝的裤腿与被扣的半年工钱，而真正动手的立本袖口湿、裤腿干；另有仵作「夜行失足」与众人「水没涨」的真话误读在正文中呈现）；6 张 `PersonCard`（死者钟石根、真凶钟立本、三条红鲱鱼：石工翁阿桥、桥工包头葛茂林、村董邵敬斋，外加死者老伴何阿凤）；4 段 `TestimonyBlock`（立本说一步没出门、灯亮到丑时、水没涨；何阿凤说石簿里写号未打叉、明早要摊给会里人看；阿桥说亥时水口北岸有一盏圆竹罩灯蹲着、自己清早头一个过溪喊人；葛茂林拿邻村旧料单子自证）；难度 5，`featured: true`（225–228 四篇连续 false、230 false，本篇拉回约 25–30% 的比例）。
- `pnpm build` 通过；`pnpm og:export` + `pnpm verify:og` 通过（231 案全配图、231 张海报、无孤立 OG，存量图已 `git checkout` 还原）；`pnpm verify:csp` 通过（331 个静态 HTML，无内联执行与内联样式）；`pnpm check` 再次因容器内存上限触发 V8 OOM（exit 134），沿用脚本做结构与语法校验兜底（新案：七段式、3 道选择题且 answer 均在 0–3、7 条物证、6 张人物卡、4 段证词、7 条伏笔、末句、无 `**`、无 ASCII 直双引号、JS 块无转义引号、字段与类型全部合 schema）。
- 案卷总数 **230 → 231**；一览表、批次记录、顶部规模数字、下一篇 `caseId`（232）同步。

### 2026-12-12 — 新案卷 230

- 新增案卷 **1 篇**（caseId 230）：《酒气闷得倒人，可它没长手》，`types` 为 `医药毒理` + `物证推理`，场景为绍兴东浦沈记酒坊的缸场与灶间，冬酿落缸后第三夜、冬至前五日。
- 核心机制：全案的钥匙是酒坊人人都知道、外人想不到的一条老规矩——落缸后头三夜，醪面起厚泡，泡破的气比空气重，沉在缸口一尺之内，风也吹不散；人把头探进那一尺，先是一阵发黑，膝一软就进去了，栽进醪里呛一口，醪糊住口鼻就再爬不出来。所以开耙前先伸手在缸口扇三下；不扇就探头的，三年里倒过两个。这条规矩既是钥匙，也是凶手最好的护身符：一个真正懂行的人死在这里，谁都会以为是懂了规矩却抵不过规矩。第二层是那把水：十二缸同日落、同量水，只有第七缸提前一个多时辰到二耙火候——灶上汤罐少半桶、罐沿一圈挂着浮灰的水线、缸场稻草灰上从灶间后门到第七缸一串冻了薄冰的滴痕（只到第七缸就断）；第七缸背后的草垛阴影里两个并排的深脚印，说明有人在那里站了一个时辰。第三层是那一双手：酒气闷得倒人，可它没长手——死者掌心是缸内的醪、指甲里是缸外壁的稻草泥，一只手在里、一只在外的姿势只有一个意思：他正在往外爬，是被人按了回去。凶手邵长生十八年等的是酒头脑那个位子，手抖半年被师傅看出、头耙那顿晚饭被当众撤了缸；他不点燃、不下毒、不当面动手，只把一缸酒提前催熟，让老人半夜一个人走到缸边——计划本身只想要一场意外，那一按是他自己的意外。避开 229 断绳茬口与密室、228 盐吃潮与潮汐钟、227 火漆封印、226 画心朝下，与 212 高海拔烧水（毒理与时间倒推）、222 亚硝酸盐（剂量与摄入量）也都不同：这一篇的毒不是药，是发酵自己吐出来的气，而死因不是中毒，是人被一只右手按在水气里。
- 3 道 frontmatter 选择题 + 6 题 `DeductionQuestions`；7 条物证（含 2 条红鲱鱼：桶底刻着「沅」字的洗缸木桶、一副抖了半年的手与袖口的米白渍；另有仵作把掌心醪痕读作「栽下去时双手撑过」的误读以 plain detail 呈现）；6 张 `PersonCard`（死者、真凶、四条红鲱鱼：坊主沈慕堂、灶间烧火的宋银娣、小徒弟阿沅、收酒客周阿六）；4 段 `TestimonyBlock`（邵长生说亥时睡下一夜没起，宋银娣添满了汤罐、亥时二刻看见一个不拿灯的人从后院过来，阿沅记住师傅的灯从不落地、耙从不离钩，沈慕堂拿字条背后的「不去」两字自证）；难度 5，`featured: false`（229 刚用过 true，接续压比例）。
- `pnpm build` 通过；`pnpm og:export` + `pnpm verify:og` 通过（230 案全配图、230 张海报、无孤立 OG，存量图已 `git checkout` 还原）；`pnpm verify:csp` 通过（330 个静态 HTML，无内联执行与内联样式）；`pnpm check` 因容器内存上限触发 V8 OOM（exit 134），沿用脚本做全量结构与语法校验兜底（230 篇全扫：caseId 1–230 连续无缺无重，新案七段式、3 道选择题、7 条物证、6 张人物卡、4 段证词、7 条伏笔、末句、无 `**`、无 ASCII 直双引号，JS 块解析通过；报出的 22 条 problem 全部为早期批次旧案的历史遗留，非本次引入）。
- 案卷总数 **229 → 230**；一览表、批次记录、顶部规模数字、下一篇 `caseId`（231）同步。

### 2026-12-11 — 新案卷 229

- 新增案卷 **1 篇**（caseId 229）：《三天的新绳，断得像磨了三年》，`types` 为 `机械诡计` + `密室`，场景为皖南贵池梅街恒泰油坊的榨间，冬至前三日头一夜上榨。
- 核心机制：全案的钥匙是油坊人人都知道、外人想不到的一条规矩——黄麻绳新的时候一根吃一千斤，用到第三年梁口起毛才会断，油坊的绳没有三年以内断的；而磨断的绳茬口是散的、长短不齐，梁钩上那副断口九股黄麻却有七股齐平如切、覆着细密的斜齿痕——磨断的茬是散的，锯断的才是齐的。掌榨师傅程有根三年在油沟尽头用活榉木闸板每榨抽底油三斤（三年两百来斤油），账房初七夜对出十二榨榨榨少三斤、坊主贴了封条定初十对账；他初五借口「旧绳磨得狠了」换上新吊绳，初八晚饭离席半刻在梁钩吃劲的那一线锯断九股中的七股、把断口两股搓毛仿成旧茬，再把归锤的差事二十年来头一回让给坊主——守榨头夜的人睡前必归锤，仰面吊起三百斤的千斤锤，人正站在梁钩正下方。绳断锤落，门却是被他自己「啪」地反锁的：下榫松了半个月的那扇门，「用力一带闩自己跳进窝」（阿寿上个月挨骂的旧事），程有根出门时顺手一带，就把这声落闩借给了坊主的平安。断在梁上的绳他拿不走，死者掌心的勒痕与指甲缝里的黄麻丝是归锤拉绳的痕迹；栽给船老大宋慕陶的两只火印封泥油篓，篓底头道油的新渍反倒成了初八夜里坊中还有一榨私油的铁证，灶膛里没烧干净的榉木闸板带着三个月的油泥磨痕。避开 228 盐吃潮/潮汐钟、227 火漆封印、226 画心朝下、225 冒充活人，与 068 湿绳迟断（浸水自然脆断延后）也不同：这一篇的绳不是自己会断，是有人等它断。
- 3 道 frontmatter 选择题 + 7 题 `DeductionQuestions`；7 条物证（含 2 条红鲱鱼：跑腿领新绳的学徒阿寿、船上藏着恒泰油篓的船老大宋慕陶；另有攥在死者手里的半截断绳与外层蓬乱的旧绳毛两处对意外说的误导以 plain detail 呈现）；6 张 `PersonCard`（死者、真凶、两条红鲱鱼、两位证人）；4 段 `TestimonyBlock`（程有根说乏了才让差、宋慕陶交代篓子是他表侄初八夜半送上船、阿寿改口后补上摔门跳闩的旧事、祝阿婆听见亥时末的落闩与三更的闷响）；难度 5，`featured: true`（216–228 连续十三篇已压成 false，恢复总体比例；近期无相似案设 featured）。
- `pnpm build` 通过；`pnpm og:export` + `pnpm verify:og` 通过（229 案全配图、229 张海报、无孤立 OG，存量图已 `git checkout` 还原）；`pnpm verify:csp` 通过（329 个静态 HTML，无内联执行与内联样式）；`pnpm check` 因容器内存上限触发 V8 OOM（exit 134），沿用脚本做全量结构与语法校验兜底（229 篇全扫：caseId 1–229 连续无缺无重、七段式、3 道选择题、7 条物证、6 张人物卡、4 段证词、7 条伏笔、末句、无 `**`、无 ASCII 直双引号；报出的 21 条 problem 全部为早期批次旧案的历史遗留，非本次引入）。
- 案卷总数 **228 → 229**；一览表、批次记录、顶部规模数字、下一篇 `caseId`（230）同步。

### 2026-12-10 — 新案卷 228

- 新增案卷 **1 篇**（caseId 228）：《棉袄的里子，比面子还干》，`types` 为 `自然现象` + `时间诡计`，场景为杭州湾南岸余姚场姚家埠团的盐仓与塘下引水沟，九月十九大潮退尽的清晨。
- 核心机制：全案的钥匙是盐场人人都知道、外人却想不到的一条常识——盐吃潮，吃得比人想的狠。干盐能把衣服里头的潮气吸干，一夜下来领口、袖口结出一层细白盐霜。团正死在塘下引水沟的沟底，后脑一处两寸见方的凹伤，人都说是大潮夜守水头失足。可他的棉袄面子糊着沟泥，里子干得发硬、一搓掉渣，领口里侧结着盐霜，指甲缝里是干盐不是沟泥，棉裤只湿到小腿。第二层是时间：引水沟只在潮水漫过拍门的那一个多时辰里有水，而潮头到闸门是子时三刻——那正是凶手与巡丁阿六一同扳闸、有人的时候。尸僵上下遍及、十指掰不动，往前推是亥时；人死在潮水来之前，潮水来之后尸体的钟只走一种。第三层是盐坨：东墙那面硬壳碎了，壳下掏出一个人的空当，墙根一撮盐压得极实、撮尖一个肩印，新碎的盐是白的、旧壳是灰的，碎口四周还没有重结壳——结壳要一夜。凶器与动机在同一样东西上：官秤上现挂的砣比秤簿记的多四钱，砣底一圈新锉口灌着铅，一秤二百斤少记一斤，一年四千五百斤；原配的那只官砣埋在盐坨底下，无锉口无铅，环内侧一片洗不掉的暗红，缝里嵌着卤晶。避开 227 火漆封印与物证推理、226 画心朝下、225 冒充活人、224 蚕月黑手的机制，改以「盐把潮气吃干」这条盐场常识破案。
- 3 道 frontmatter 选择题 + 7 题 `DeductionQuestions`；7 条物证（含 2 条红鲱鱼：沟沿那把灶头鲍阿根的木齿卤耙、塘外沙坎上那道篙印）；5 张 `PersonCard`（死者、真凶、三条红鲱鱼：鲍阿根、阿六、水根）；4 段 `TestimonyBlock`（应鸿庆说亥时起一夜在塘上守潮，鲍阿根认了那句狠话但不碰盐，阿六说亥时末那盏官灯走得又直又稳、还有他摸到领口盐霜，水根说塘顶那根绳一夜没放下来）；难度 5，`featured: false`（接续 216–227 的压比例，215 及以前已用 true）。
- `pnpm build` 通过；`pnpm og:export` + `pnpm verify:og` 通过（228 案全配图、228 张海报、无孤立 OG）；`pnpm verify:csp` 通过（328 个静态 HTML，无内联执行与内联样式）；`pnpm check` 因容器内存上限（约 1GB）触发 V8 OOM，改用脚本做全量结构与语法校验兜底（228 篇全过：七段式、3 道选择题、7 条物证、5 张人物卡、4 段证词、7 条伏笔、末句、无 `**`、无 ASCII 直双引号、caseId 001–228 连续无缺无重）。
- 案卷总数 **227 → 228**；一览表、批次记录、顶部规模数字、下一篇 `caseId`（229）同步。

### 2026-12-09 — 新案卷 227

- 新增案卷 **1 篇**（caseId 227）：《封是好的，柜子打不开了》，`types` 为 `文书诡计` + `物证推理`，场景为徽州府岩镇吴氏世租房仓间，腊月验契次日夜里。
- 核心机制：全案的钥匙是义仓的老规矩——验契那天火漆尚温、一印封缄、铜闩落窝，从此匣门与闩窝锈合，不复可开；可管仓老人死前刚验过契，火漆封完好无缺，说明柜子从封印之后就再没开过，真契只能在封印之前就被换掉，而封印前唯一有机会单独碰到铁皮柜的，就是借着修仓架、把蛀坏仓架卸在柜门前又支开老人的堂侄吴双寿。另一头，管仓老人自己认出了这一层：柜门上那层他抹了二十六年的浮灰没有动过，封是好的，柜子没开过——而能一个人碰到那只柜子的只有一个人。他晚了一天一夜对账，亥时被吴双寿从舱口用木斗砸死，门又被人从外面顺手闩上——可管仓的人夜里从来都是从里面闩门的。避开 226 装池行画心朝下、225 冒充活人、224 蚕月黑手、223 红灯吃绿的机制，改以「封印之后柜子根本打不开」这条仓房老规矩破案。
- 3 道 frontmatter 选择题 + 7 题 `DeductionQuestions`；7 条物证（含 2 条红鲱鱼：柜里借据两笔对不上、备用铜锁钥匙绳结没动；吴双寿管钥匙跑文书、仓架蛀坏偏偏对着柜门）；5 张 `PersonCard`；4 段 `TestimonyBlock`；难度 5，`featured: false`。
- `pnpm og:export` + `pnpm verify:og` 通过（227 案全配图）；`pnpm verify:csp` 通过；`pnpm check` 因容器内存上限触发 V8 OOM，改用脚本做全量结构与语法校验兜底。
- 案卷总数 **226 → 227**；一览表、批次记录、顶部规模数字、下一篇 `caseId`（228）同步。

### 2026-12-08 — 新案卷 226

- 新增案卷 **1 篇**（caseId 226）：《案上那幅画，画心朝上》，`types` 为 `物证推理` + `物证误导`，场景为苏州桃花坞后街的装池铺「聚墨斋」，大雪后第三日、砚台里的水结了薄冰的冬月。
- 核心机制：全案的钥匙是装池行入门第一天的规矩——托一张画，画心必须朝下覆在案上，正面朝下、背面上浆，托纸才覆得平；可案上那幅「托到一半」的画，画心朝上。这一案活从来没有人干过：浆盆是满的、上面结了皮，排刷干硬得一根浆星也没有，案面干净发干，死者右手三指只沾血不沾浆，虎口上还包着前天裁纸划开的布（秦伯安说他这两天连排刷都捏不住，后头的活都是别人代做的）。摆这一案的人是个会揭画、会上墙的老手，偏偏忘了最不用想的那一步。死亡时间也被挪过：六点那碗粥只吃了半碗，检验吏自己的记录写着米粒还整着没化开，把死亡从戌时推到七点之前；六点三刻到九点一刻之间，只有闵少怀在这间屋子里。另一个被摆出来的东西是「活着」：八点半「老人蹲在案前排纸，头也没抬，说了句放着吧」是闵少怀编的——案上没有他说的那封信，匣子是空的，而九华堂正是三年里收了他十一幅二层画的上海笺扇庄。凶器是西墙那幅待取中堂地杆左端的青玉轴头：松香封碎了、三粒落进案底砖缝，装回去没拧到底、露出一线白榫，玉上新崩里嵌着擦不掉的红；而案角的老漆完好无新伤，血全在案底三寸的砖缝里一线一线往外渗——那是蹲在案下被圆而重的东西从上方砸的，不是起身撞角。动机是一幅被送回来的画：庄慕韩三年前经九华堂花八百块买走的「王石谷真迹」，印文悉反、帘纹翻在朝外那面，应敬山照光一看就知道是从自己铺子里出去的二层，下午上楼在闵少怀床底箱里翻出三幅，却没报官——铺子的名声比命重，他只想私了；而庄慕韩明早要当着人的面把画揭开，那就是当众。八点三刻更夫看见的那个只有案沿高的影子，是闵少怀蹲在案底下擦血，不是老人在排纸。与 225 的冒充活人、224 的蚕月黑手、223 的红灯吃绿、222 的亚硝酸盐剂量都不同：这一篇的规则是「画心朝下才是干活的样子」，破在一个人把场面摆反了。
- 3 道 frontmatter 选择题 + 7 题 `DeductionQuestions`；7 条物证（含 2 条红鲱鱼：庄慕韩为那幅画争得半条街都听见、他又是最后一个见到活人的外人；秦伯安会揭裱、份子被减、年底要被辞，那把沾血的竹起子还是他的——可起子是他前天借给老板削柄的，而他在前头给程老板上屏，客人从头看到尾）；6 张 `PersonCard`；4 段 `TestimonyBlock`（闵少怀说六点三刻回来、在灶间坐到八点半才送信，秦伯安说份子被减是真的但他一夜在前头，庄慕韩说五点半回客栈下棋到十点，阿桐说七点关后门时后门虚掩、晾画房的门关着灯亮着——那门从来不关）；难度 5，`featured: false`（接续 221–225 的压比例，220 已用 true）。
- `pnpm build` 通过；`pnpm og:export` + `pnpm verify:og` 通过（226 案全配图）；`pnpm verify:csp` 通过；`pnpm check` 因容器内存上限（约 1GB）触发 V8 OOM，改用脚本做全量结构与语法校验兜底（30 项全过：七段式、3 道选择题、7 条物证、6 张人物卡、4 段证词、7 条伏笔、末句、无 `**`、无 ASCII 直双引号）。
- 案卷总数 **225 → 226**；一览表、批次记录、顶部规模数字、下一篇 `caseId`（227）同步。

### 2026-12-07 — 新案卷 225

- 新增案卷 **1 篇**（caseId 225）：《九点一刻，账桌后面不是他》，`types` 为 `身份伪装` + `动线推理`，场景为苏州阊门外上塘街估衣巷的「德昌估衣」，出梅第四天的闷热夜里。
- 核心机制：凶手冒充的不是身份，是「一个刚刚还活着的人」。估衣铺夏天出梅要晒伏盘点，老板周德昌盘出十二件好衣账上有、架上无，下午关起里间的门跟掌眼师傅陆长生摊牌，说今夜九点邵老板带账来对，你也在场。陆长生八点半前从后门回来，在存衣房用一只铜包角的旧衣箱砸死正蹲着点货的师傅，收拾好现场，换上师傅待客的灰绸长衫和瓜皮帽，九点坐到账桌后面；九点一刻对门王阿婆喊了一声，他不敢回头只抬了抬手；九点二十邵子安来，他压着嗓子说了几句，把客人挡回去——这一挡既拦住了对账，又让三个人替他作证：周老板九点一刻还坐在账桌后、九点二十还谈生意，那么他就是九点二十以后才死的，而那时陆长生在城西的屋里。破在师傅自己的两条规矩：他待客必换长衫与皮鞋，可长衫还挂在里间钩上、肩后绷断两处（他矮胖，穿了三年没挣开过一道线；凶手高半头、宽一圈），黑皮鞋还摆在钩下、鞋面一层薄灰、鞋底只后跟一圈旧泥；死在身上的却是白夏布短褂和软底布鞋——他吃过晚饭、准备先去后院点货的装扮。再叠上邵子安自己没多想的三个细节：一刻钟一声没咳（师傅咳了半个月，夜里咳得整座楼都听得见）、比他记得的高半头、走起来是钉掌的皮鞋声；加上阿顺听见的「你也在场」与凶手「老板让我回家」的正面冲突、耳背老娘九点就睡、河埠上那个搓袖子的高个子（浅色褂子，九点三刻，往西走）。
- 3 道 frontmatter 选择题 + 7 题 `DeductionQuestions`；7 条物证（含 2 条红鲱鱼：阿桂那把落在死者脚边的剪刀与三个月的工钱、邵子安为货款争执和他私下收过陆长生的衣）；6 张 `PersonCard`；4 段 `TestimonyBlock`（陆长生说八点到老娘处一夜没出门，邵子安说九点二十还见着人，何巧云说十点回来存衣房门虚掩没灯，阿桂说那夜在家；邵子安那「高半头、没咳、皮鞋声」与何巧云「咳得整座楼都听得见、夜里只穿布鞋」正面冲突）；难度 5，`featured: false`（接续 221–224 的压比例）。
- 案卷总数 **224 → 225**；一览表、批次记录、顶部规模数字、下一篇 `caseId`（226）同步。

### 2026-12-06 — 新案卷 224

- 新增案卷 **1 篇**（caseId 224）：《蚕月里，没有一双白手》，`types` 为 `证词矛盾` + `物证推理`，场景为太湖南岸震泽镇东栅顾家的桑间与蚕室，春蚕大眠的头一夜、离蚕上山还有七八天。
- 核心机制：桑叶掐断时冒出的白浆沾手就黑，渗进指甲缝，洗不掉，要等七天蜕一层皮；蚕月里干活的人手都是黑的，只有离开这排矮屋、改跑镇上茧行茶楼的二儿子顾仲平，双手白净。他解释说自己下昼剪过三担桑、傍晚洗了手才去镇上——可手背那层新搓出来的红和指甲缝里洗不掉的一线黑，正好说明他洗过；而一个真在蚕月里剪桑的人，手本来就该是黑的。他说十点进蚕室添了两回桑，可蚕在大眠，一整匾抬着头、一片桑没吃，匾底蚕沙表层干成黑硬的沙，桑架上的桑全是下昼剪的、剪口断面干缩转褐；蚕室只一道门，门口六点换的新石灰上只有老人一双磨偏后跟的布鞋印，进去一行、出来一行。桑间后窗二尺高、临后河，窗台半个脚尖朝里的黑泥鞋印，灶膛口烘着的布鞋鞋底是同一种混碎蚌壳的滩泥，窗下泥坡只有滑进去的一道。后河东头七棵桑被剪到拳，邻村王阿林初八下昼三点收到三担桑、付十二块银元，记得送桑人「手白白净净，不像养蚕的」，还说了一句「别说这桑是顾家的」。桑剪刃口米粒大的新缺口正对颈侧伤口下缘的豁口。真正锁死他的是他自己那句「十点爹还在桑间灯下跟我说话」：这一句把死亡钉在十点之后，而阿六九点五十看见顾家的船靠上水埠，承业十点半拍门时门是仲平从里头开的，十点到拍门之前只有他在场；他十点半对哥哥说「爹在后头蚕室里看蚕」，只是拦着哥哥别进桑间。老人最后没有喊一声，不是不想喊，是蚕眠定了，他怕惊了蚕。与 219 自燃条件、220 圆廊声学、221 苏州码子、222 亚硝酸盐剂量、223 红灯吃绿都不同：这一篇的规则是「蚕月里手黑才是干活的手，手白的是来收茧的先生」，破在一个人把自己洗白了。
- 3 道 frontmatter 选择题 + 6 题 `DeductionQuestions`；7 条物证（含 2 条红鲱鱼：秀娥那双黑得发亮的手、承业那半个时辰无人证的夜路）；6 张 `PersonCard`；4 段 `TestimonyBlock`（仲平的「十点父亲在桑间」与承业的「他说父亲在蚕室」正面冲突，秀娥与王阿林各补一半）；难度 5，`featured: false`（接续 221–223 的压比例，220 已用 true）。
- 案卷总数 **223 → 224**；一览表、批次记录、顶部规模数字、下一篇 `caseId`（225）同步。

### 2026-12-05 — 新案卷 223

- 新增案卷 **1 篇**（caseId 223）：《红灯底下，翡翠是黑的》，`types` 为 `视觉诡计` + `不在场证明`，场景为绍兴仓桥直街拐弯处的瑞和当，初冬夜里、满当造册的第三天。
- 核心机制：当字灯是红玻璃罩的，红光底下绿的东西是黑的；老朝奉一辈子说「灯下不看玉」，去年中秋还拿一只绿扳指考过学徒阿贵。二柜赵仲鸣却在九点四十说，他站在德兴茶馆台阶上看见老朝奉把那只满当的「翡翠绿镯」举到灯前照，绿得像新叶子——可茶馆到当铺隔着一个街弯，只看得见一点红光；法医又把死亡定在九点到九点半，九点半儿子茹少棠敲门时前门已从里头闩死，九点四十阿茂看见门关着、灯亮着、门口无人。那句「绿」不是看来的，是从包票上「翡翠绿镯」四个字里读来的。真正被偷走的是一只料器假镯：赵仲鸣半年前用当票裹着真镯去下方桥料器张处照着配了一只，真镯经上海掮客出手；老朝奉造册时一称，包票一两二钱三分、戥子上九钱七分，轻二钱六分，他在柜台边一磕，崩下一片攥在右手里，阴沟里拼出的碎镯正缺那一弯。他撕走清册上写着「非原物」的那页，墨未干，反字透到对页。十二年里他用料器换真玉十七件，秀兰的药钱一直是老朝奉在付；一句「钥匙留下，明天起不用来了」逼他抓起刻着「瑞和」的铜镇纸砸了两下，再从里头抽开后门的闩、留下一条虚掩的缝，回茶馆坐下，九点半出头又出去一趟，把假镯磕碎在阴沟边。破绽：红灯与街弯、茶博士记得的两回出去与鞋底后弄的青泥煤渣、后门从里头抽开的闩、铜镇纸字口里的血、料器张粉牌上的「照样子配」、以及死者手里那片贝壳状断口的绿。与 207 强制透视、194 水族馆反射都不同：这一篇的视觉规则不是几何错位，而是红光把绿吃掉，外加一句「看不见的地方偏说看见了」的证词反噬。
- 3 道 frontmatter 选择题 + 6 题 `DeductionQuestions`；7 条物证（含 2 条红鲱鱼：茹少棠的欠条、老韩压在血上的靴印）；6 张 `PersonCard`；4 段 `TestimonyBlock`（赵仲鸣的九点四十与阿茂的空门口正面冲突，温砚秋的红灯颜色与老韩的泥靴各说一半）；难度 5，`featured: false`（接续 221–222 的压比例）。
- 案卷总数 **222 → 223**；一览表、批次记录、顶部规模数字、下一篇 `caseId`（224）同步。

### 2026-12-04 — 新案卷 222

- 新增案卷 **1 篇**（caseId 222）：《盐罐底的那一层雪》，`types` 为 `医药毒理` + `物证误导`，场景为杭州湖墅运河边恒昌南货栈的后院灶间，冬至前三天、腌年货的旺季。
- 核心机制：老掌柜每晚用灶台盐罐里的盐冲半碗淡盐水（腿抽筋的老毛病），死于亚硝酸盐中毒、高铁血红蛋白六成二、静脉血呈巧克力色不转红。全店都以为是他傍晚尝了那批上重硝的咸肉、中午又吃了十五日腌下的暴腌菜；可肉每公斤一百二十毫克、菜八十毫克，按胃里那点量折算连致死量（三克）的百分之一都不到——「超标」不等于「够量」，这是全案的定量钥匙。真凶是腌腊间二师傅顾长根：店里三十年的规矩是硝与盐一比二十预混、掺红曲染成暗粉、挂牌写「硝盐，勿当食盐」，而盐罐底下三指深埋着一层纯白的硝；白硝只有他车座饼干铁盒里有。他三年用店里的盐、酱油、后院晾架和带火印的缸接私活，被掌柜盘出多出四百二十斤盐，一句「你的手，以后不要再碰我们家的盐」逼他在十八日下午借送酱鸭进灶间埋硝，并正好借那批重硝的肉与那缸暴腌菜当替罪羊。破绽：白粉埋在粗盐下、竹勺缝里未化的白晶、碗底残水的高浓度、门槛内侧的粉红硝盐、说好要蒸却凉了一夜的酱鸭、以及死者临死前把盐罐挪到桌子正中、盖好、横搁竹勺的留样动作。与 215「过敏发作在晚宴之后」区分：那一篇是延迟发作的时间窗，本篇是摄入量的量级核算，毒物与判定路径都不同。
- 3 道 frontmatter 选择题 + 6 题 `DeductionQuestions`；7 条物证（含 2 条红鲱鱼：学徒阿德的重硝与红指甲、老伴的暴腌菜）；5 张 `PersonCard`；4 段 `TestimonyBlock`（顾长根与阿德就「谁把酱鸭拿进灶间」正面冲突）；难度 5，`featured: false`（接续 221 的压比例，220 已用 true）。
- 案卷总数 **221 → 222**；一览表、批次记录、顶部规模数字、下一篇 `caseId`（223）同步。

### 2026-12-03 — 新案卷 221

- 新增案卷 **1 篇**（caseId 221）：《抹掉一道竖，十斤胶就不见了》，`types` 为 `文书诡计` + `文字诡计`，场景为杭州河坊街承志堂国药号后院膏方房，大雪前两天、膏方季最后一个星期。
- 核心机制：老账用苏州码子记数，一、二、三是竖道，刮掉或添上一道只能在 1 到 3 之间换数，四以上一刀改不动；因此「哪一页值得重查」本身就能从字形反推。库房《胶册》阿胶那几页纸面发毛，本月的「〣〢」被刮成「〢〢」，剩下的两道竖之间空得下一道；全本别处的错数都守墙上《账房规矩》第四条（朱笔划、旁写、押花押），唯独这几页没有——刮账的人会写这套字、天天翻这本账，却不敢留下自己的一笔。二柜骆云生三年把真阿胶倒卖到儿子城西的小药店，坛里用黄明胶填；头柜闻鹤年核出只剩五两、看懂了刮痕，只在小本上记下两个数、量那道竖的宽度，打算等东家盘点时摊开。骆当夜带二十二斤黄明胶来把坛填到改后之数，被撞见后用一块湿的滤药纱布捂死，拖回竹椅、从自己的保温壶倒半碗黄酒药酒摆成猝死。破绽：碗里黄酒对坛里白酒、干着的竹酒提与单层旧糨糊封纸、棉袄后背的擦痕而竹椅靠背无灰、右手攥着一片断面多细孔的黄明胶、后院电瓶车座下的邻县收据。另有一层度量衡误读：方单八两是老秤，出库五两是市秤，五两市秤正是老秤八两（250 克），胶量其实没少，警方从「八两对五两」查下去是错方向。与 210 句读断句、197 方言同音、199 笔顺鉴定都不同：这一次被改的不是文句也不是字义，而是数字本身的笔画数。
- 3 道 frontmatter 选择题 + 5 题 `DeductionQuestions`；7 条物证（含 2 条红鲱鱼）；6 张 `PersonCard`；4 段 `TestimonyBlock`；难度 5，`featured: false`（接续 216–219 的压比例，220 已用 true）。
- 案卷总数 **220 → 221**；一览表、批次记录、顶部规模数字、下一篇 `caseId`（222）同步。

### 2026-12-02 — 新案卷 220

- 新增案卷 **1 篇**（caseId 220）：《那句悄悄话，绕了半圈才到他耳边》，`types` 为 `声学诡计` + `建筑诡计`，场景为闽西永定金丰溪上游石坑村的圆楼「和兴楼」，霜降前三天山里返潮的一夜。
- 核心机制：圆楼的二层、三层各是一整圈内弧板壁，贴着它说的话会顺两边的弧一段一段折过去、在正对面那一点汇到一处，所以半圈之外（隔着一个天井、二十多米开外）听得像在耳边，站在半圈上的人反而一句也听不见；这也是三十多年前舅舅哄怕黑的外甥睡觉时教他的法子，后来成了两人夜里溜出去的暗号「后梯，莫带灯」。外甥沈砚舟在整租合同与四万七千块改造款上被舅舅一句「楼是柯家的楼，你姓沈」逼到墙角，趁阿婆出去泼泔水的空档上三楼，站在上厅正对面的南面廊上、把廊灯捻到只剩一粒，贴着板壁说出那六个字；舅舅听出是谁，吹了灯、不带灯走到后梯口，他从西半圈先下去等在梯脚，抓住脚踝往外一扯，人从梯的空侧翻下、后脑撞在方石墩棱上。破绽全在地面：糠上脚印只到第三级、两级并排脚尖朝外，三级以下一个脚印也没有只有一道拖痕，右脚踝四道由下往上的指印，泼出来的新糠里半个带方铁掌的皮鞋印（楼里只有他穿皮鞋），以及被蹭落在灶间门槛外的那撮糠。与 083「听错墙的那场争吵」区分：那一篇是薄板隔墙下「声从哪面墙来」的方向误判，本篇是圆廊把声音送到几何正对面、距离更远却更清楚，且暗号本身就是认人的钥匙。
- 3 道 frontmatter 选择题 + 5 题 `DeductionQuestions`；7 条物证（含 2 条红鲱鱼）；6 张 `PersonCard`；4 段 `TestimonyBlock`；难度 5，`featured: true`（216–219 连续四篇为 false，首页精选近一个月未更新，本篇恢复为 true）。
- 案卷总数 **219 → 220**；一览表、批次记录、顶部规模数字、下一篇 `caseId`（221）同步。

### 2026-12-01 — 新案卷 219

- 新增案卷 **1 篇**（caseId 219）：《火是顺着布，一幅一幅烧过去的》，`types` 为 `自然现象` + `物证推理`，场景为塘栖广济桥东水北街的「葛记灯铺」，冬至前九天起北风的一夜。
- 核心机制：二十年前铺里烧死过一个学徒，全镇从此都记住「油布自己会着」；后作墙上那块木牌却写明「半干的才生热；新浸的湿布只潮，不烧；叠压进箱，三四个钟头就走火」，而牌是那场火之后才挂的——离开铺子二十年的凶手脑子里只剩旧结论，于是把当天下午才浸的八幅湿布叠进木箱（烧不起来，箱底至今湿着）、再挪灯去烤绳上那六幅半干布，两种摆法都不成立；六幅布从东头一幅一幅轻下去、第一幅下摆留着一道先烤干再焦再着火的过渡带，灯架板上两个桐油圈相距两寸半，后门木闩积灰完整而门环被扎灯的双套结从外拴死——于是「自燃」只剩一个来处：一支被人挪近、拧高的小火头。换用与 216 时区计时、217 自运行机械、218 预期驱动目击均不同的机制：这一次不是仪器说谎，而是一句二十年前的话在二十年后的手艺面前失效。
- 3 道 frontmatter 选择题 + 5 题 `DeductionQuestions`；7 条物证（含 1 条红鲱鱼）；6 张 `PersonCard`；4 段 `TestimonyBlock`；难度 5，`featured: false`（近三篇均为 false，继续压 `featured` 占比）。
- 案卷总数 **218 → 219**；一览表、批次记录、顶部规模数字、下一篇 `caseId`（220）同步。

### 2026-11-27 — 全站视觉与页面版式改版（D1 素宣朱砂日间 + 墨灰烛光夜间 + 纯中文化双栏卷宗室）

- **双主题与跟随系统升级（`src/styles/global.css`、`public/theme.js`、`src/layouts/BaseLayout.astro`、`public/site.webmanifest`）**：
  - **日间模式（D1 素宣朱砂）**：清透宣纸白画布 `#f6f4ef` + 纯净卡片 `#fdfcf9` + 朱砂火漆印主色 `#9f2b2b` + 古铜金星级 `#855d2d`，告别旧版偏暗发黄底色。
  - **夜间模式（D1 墨灰烛光）**：柔和暖炭墨灰 `#181816 / #21201d` + 暗朱砂 `#c84b4b` + 暖铜金 `#caa06a`，告别 `#0e0e0c` 纯黑眩光。
  - 顶栏新增「日/夜 + 自动」组合控件，点击「自动」可清除 `localStorage['inferred:theme']` 恢复跟随系统 `prefers-color-scheme`，系统切换时实时同步。
- **彻底纯中文化与顶栏/四栏页脚重整（`src/components/Header.astro`、`src/components/Footer.astro` 及全站页面与组件眉标）**：
  - 清除全站生硬英文装饰眉标（`Cases / Featured Cases / How It Works / Case File # / Evidence / Your Call / Solution / Case Report` 等），统一为克制的纯中文卷宗语汇（`卷宗第 XXX 号`、`现场物证板`、`锦囊提示`、`推演思考清单`、`落笔裁决`、`真相拆封`、`结案复盘`）。
  - 顶栏补齐 `精选 | 案卷库 | 档案馆 | 本周悬案 | 推理技法 | 关于` 与独立 `⌕ 搜索` 胶囊；修复旧版手机端 5 项导航硬塞 4 列网格错行的 Bug，改为紧凑响应式抽屉菜单；页脚升级为四栏结构。
- **首页「侦探案头」五幕式重构（`src/pages/index.astro`）**：首屏改为左文案动作、右「侦探案头」快速开卷面板（继续推理、今日推荐、本周悬案、随机抽卷 + 个人破案进度条），删去冗余抒情过渡段直达精选案卷；底部新增「按作案手法调阅 + 推理技法专栏读案手记」均衡双区。
- **218 篇案卷详情页升级为「宽屏双栏卷宗室」（`src/pages/cases/[slug].astro`、`src/components/CaseMeta.astro`）**：宽屏（`> 1040px`）左侧为衬线正文阅读区，右侧常驻吸顶卷宗元信息卡与实时滚动高亮的「卷宗目录」（一键跳达案发、人物、证词、物证、推理问题、落笔裁决与揭晓真相）；宽屏下连续的 `PersonCard` 自动呈紧凑双列排布，便于同屏比对嫌疑人关系与不在场证明；窄屏自动回退单栏。
- **验证**：`pnpm check`（0 errors）、`pnpm build` + Pagefind 全文索引、`pnpm verify:csp`（318 个静态 HTML 零内联脚本/样式）、`pnpm verify:og` 与 Playwright E2E 持久化/快速入口/RSS 测试全部通过。

### 2026-11-25 — 新案卷 218

- 新增案卷 **1 篇**（caseId 218）：《第三架布，比别的深一成》，`types` 为 `心理误导` + `证词矛盾`，场景为浙东运河支流边梅堰镇的「蓝记染坊」。
- 核心机制：老板进靛池房有脱鞋的规矩，鞋尖朝外是他三十年的习惯；当天门边那双布鞋鞋尖朝里、鞋底干净，成了「人在里面」的社会符号——顾连生 13:40 看见鞋便退了，全院也都以为老蓝还在舀靛泥。而 15:08 对门阿婆看见「老蓝翻布」，其实看见的是凶手：不用踮脚就够到竹竿、没有逢翻布必咳的两声、围裙下摆是新靛。真正钉死他的是死者指甲缝里那根两股捻的蓝棉线（备用围裙下摆正好缺一根经线）、手背三道抓痕，以及把带血的布剪掉两尺、剩下的半幅复染一遍——所以第三架比别的深一成。换用与 216 时区计时、217 自运行机械完全不同的「预期驱动的目击 + 证词细节反噬」机制，场景为初冬午后的染坊，非「深夜」。
- 3 道 frontmatter 选择题 + 5 题 `DeductionQuestions`；7 条物证（含 1 条红鲱鱼）；6 张 `PersonCard`；4 段 `TestimonyBlock`；难度 5，`featured: false`。
- 案卷总数 **217 → 218**；一览表、批次记录、顶部规模数字、下一篇 `caseId`（219）同步。

### 2026-11-24 — 新案卷 217

- 新增案卷 **1 篇**（caseId 217）：《碓声替他说了一夜的话》，`types` 为 `机械诡计` + `物证推理`，场景为富阳湖源溪畔的竹纸作坊「同和纸坊」。
- 核心机制：水碓只靠堰水驱动，闸一开便自己转一夜，「碓声响了一夜」被所有人读成「死者还活着」；真正推翻这个前提的是打浆牌上本该有的 20:40 那一笔、干着的翻浆耙和打过头的浆。凶器是门后的六角钢钎（碓头只落在臼心、创口是斜击且带两道平行棱边），作案后在石水槽洗凶器、把擦血的手巾扔进打浆槽让碓头捣成纤维，再劈湿松柴烘干活口溅血的右袖赶去祠堂。与 211 冰块延迟、213 临终留言、215 医药毒理、216 时区计时均为不同机制。
- 3 道 frontmatter 选择题 + 5 题 `DeductionQuestions`；7 条物证（含 1 条红鲱鱼）；6 张 `PersonCard`；4 段 `TestimonyBlock`；难度 4，`featured: false`。
- 案卷总数 **216 → 217**；一览表、批次记录、顶部规模数字、下一篇 `caseId`（218）同步。

### 2026-11-23 — Workers Observability 采样降到 10%

- `wrangler.jsonc`：`observability` 保持 `enabled: true`，新增 `head_sampling_rate: 0.1`，Workers Logs 头部采样降到 10%，减少观测数据量与开销；`/weekly/`、404/旧链接跳转这些走 Worker 的路由仍可查日志，只是按比例抽样。
- 不涉其他配置：`assets.directory`、`compatibility_date`、`compatibility_flags` 均未动。
- 验证：`astro build` + `pagefind` 构建通过，`dist/server/wrangler.json` 中实际输出 `observability.head_sampling_rate: 0.1`、`assets.directory` 仍为 `../client`；`dist/` 未提交（`.gitignore`）。

### 2026-11-23 — 新案卷 216

- 新增案卷 **1 篇**（caseId 216）：《钟停在七点四十八，人死在九点四十八》，`types` 为 `时间诡计` + `文书诡计`，场景为收购季最后一夜的南疆乡办棉花收购站。
- 核心机制：站里的挂钟、交接班本与磅单都按本地习惯走新疆时间（比北京时间慢两小时），撞倒停摆的钟与死者手机的通话记录因此差了整两小时；承包人的 19:31 小票只对错误的死亡时间成立，真实死亡时间为 21:48。与 196 均时差、209 闰月均为不同的时间机制变体。
- 3 道 frontmatter 选择题 + 5 题 `DeductionQuestions`；7 条物证（含 2 条红鲱鱼）；6 张 `PersonCard`；4 段 `TestimonyBlock`；难度 4，`featured: false`。
- 案卷总数 **215 → 216**；一览表、批次记录、顶部规模数字、下一篇 `caseId`（217）同步。

### 2026-11-23 — 补齐 favicon.ico

- 从现有 `favicon.svg` 生成 `public/favicon.ico`，使直接请求 `/favicon.ico` 的浏览器不再遇到 404；页面仍使用 SVG 图标。

### 2026-11-23 — 修复 RSS 在 Chrome 中的显示

- `/rss.xml` 引用同源 CSS，在严格 CSP 下显示标题、摘要和案卷列表，不依赖 Chrome 内置 XML 查看器或 XSLT。RSS 2.0 内容和安全响应头均不变。

### 2026-11-23 — 首页继续推理卡片

- 没有推理中的案卷时隐藏「继续推理」卡片；有阅读进度时仍显示案卷标题与链接。

### 2026-11-23 — 修复线上构建版本号始终为 dev

- Cloudflare Workers Builds 提供 `WORKERS_CI_COMMIT_SHA`，但 Astro 在 workerd 中预渲染时读不到构建进程的环境变量。现在在 `astro.config.mjs` 中解析版本号（`BUILD_ID` → `WORKERS_CI_COMMIT_SHA` → `CF_PAGES_COMMIT_SHA` → `GITHUB_SHA` → 本地 Git 提交 → `dev`），再由 Vite 注入构建产物。
- `/version.json` 和页面的 `data-build` 使用同一个构建版本号；独立 App 检测到两个非空版本号不一致时仍提示更新。

### 2026-11-23 — 严格 CSP（SSR 与预渲染）

- 移除生产环境 `script-src` / `style-src` 的 `unsafe-inline`；主题、别名跳转、搜索与案卷进度脚本外置，组件脚本与样式禁止内联。保留旧进度键迁移、HSTS、分享图 30 天缓存与所有预渲染路由；仅开发环境允许 Astro/Vite 内联注入。
- 新增 `pnpm verify:csp`，检查构建 HTML 与静态/SSR 策略一致性。

### 2026-11-23 — 静态路由预渲染，减少 Worker 调用

- 首页、`/archive/`、`/search/`、`/cases/`、`/clues/`、`/about/`、`/rss.xml`、`/version.json` 加 `export const prerender = true`，改由静态资源直接返回、不再调用 Worker；`/weekly/` 和 404 保持 SSR（原因见「部署 → 路由与静态资源」）。sitemap、RSS、Pagefind 索引（309 页）与改动前一致。
- `public/_headers` 的 `/*` 增加与 middleware 相同的 CSP，此前已预渲染的案卷/线索详情页也补齐了 CSP。
- `BaseLayout` 增加 tuilis.com 内联跳转兜底，用于不经 middleware 的静态页；推荐再加免费 Redirect Rule，实现边缘 301。

### 2026-11-23 — RSS 订阅入口正式启用

- 首页 `NewsletterBox` 移除禁用的邮箱表单，保留原有视觉风格，改为 RSS 链接、只读可复制地址与中文使用说明；无新增脚本，兼容现有 CSP。站点已回退英文切换，因此沿用简体中文界面。
- 复用现有 `@astrojs/rss` 与共享布局中的自动发现标签；`/rss.xml` 移除 40 篇上限，覆盖全部案卷，链接基于 `astro.config.mjs` 的 `site` 生成绝对地址。保持「新案卷」订阅定位，不混入推理技巧文章，摘要仍不含谜底。

### 2026-11-23 — 分享图 JPEG 优化与缓存

- 重新生成 OG（quality 75）和海报（quality 70），统一 mozjpeg、渐进式 JPEG 与 4:2:0，清理 11 张已无文档的线索 OG。
- 图片缓存延长至 30 天；加强 `verify:og`，检查缺失海报和孤立 OG 图片。

### 2026-11-23 — Astro 7 与 Cloudflare 工具链升级

- Astro 6.4.8 → 7.4.13、Cloudflare 适配器 13.7.0 → 14.4.9、MDX 6.0.3 → 8.1.6、Wrangler 4.103.0 → 4.166.0（仍为 v4）；同步更新 Sitemap、Pagefind、两套 Fontsource 字体、Astro Check 和 Prettier。
- 显式保留原有的 `unified()` Markdown/MDX 渲染与 `compressHTML: true` 空白处理，避免升级默认值改变现有内容；保留 SSR、预渲染和 Workers Static Assets，不启用额外 Cloudflare 服务。

### 2026-11-23 — 首页主按钮对比度

- 首页「开始推理」使用独立的 `--color-on-accent` 浅纸色文字令牌，避免亮色主题的正文色覆盖深红按钮文字；保留现有强调色及其他用途不变。深浅主题的普通/键盘焦点状态文字对比度均为 6.26:1，悬停（含焦点叠加）为 8.04:1，满足 WCAG AA。

### 2026-10-10 — 新案卷订阅（RSS）+ 本周悬案页

- **新案卷订阅**：新增 `src/pages/rss.xml.js`（`@astrojs/rss`），按 `publishedAt` 倒序取最近 40 篇案卷，`description` 只用 frontmatter `summary`、不含正文与揭晓真相，防剧透；`BaseLayout` `<head>` 加 `<link rel="alternate" type="application/rss+xml">` 发现标签；首页 `NewsletterBox` 邮件表单仍保持占位（未接外部服务），旁边新增可用的「RSS 订阅新案卷更新」链接——这是路线图里"每周邮件案卷"的零后端替代方案
- **本周悬案**：新增 `src/pages/weekly.astro`（`/weekly/`），固定 URL、内容每周轮换，供外部分享（小红书/豆瓣等）长期引用同一地址，不用每周换链接。轮换池只取 `featured` 案卷，按 `caseId` 稳定排序，用「`Date.now()` 除以 7 天取整」的周序号对池长度取模决定当前展示哪一篇；`output: 'server'` 下该页默认非预渲染，每次请求服务端实时计算，始终反映当前周。页面独立设置 `ogTitle`/`ogImage`（复用该案的分享图）/`publishedTime`，外部预览卡片能看到当周案卷信息而非站点默认图
- 首页快速入口新增第四张卡片「本周悬案」，链接 `/weekly/`；`astro.config.mjs` sitemap `serialize()` 为 `/weekly/` 加规则（priority 0.8，changefreq weekly）
- `pnpm check` 0 errors；`pnpm build` 验证两条新路由实际渲染正确（`wrangler dev` 本地请求 `/rss.xml`、`/weekly/` 均 200，OG 标签与案卷分享图对应）

### 2026-07-04 — 站内搜索 + 结构化数据 + 访问统计接入 + 清理冗余 PNG

- **站内搜索（Pagefind）**：新增 `/search/` 页与导航入口；`pnpm build` 现为 `astro build && pagefind --site dist/client`（pagefind 在 dependencies，Cloudflare 构建环境可用）。只索引案卷/线索正文（详情页 `<article data-pagefind-body>`），`RevealAnswer` 加 `data-pagefind-ignore` **防剧透**——已解压索引片段实测：叙事/物证/证词可搜、真相区内容零收录。中文 UI 文案已本地化；支持 `?q=` 直达
- **结构化数据**：案卷/线索详情页 JSON-LD 由单 Article 扩为 `[Article, BreadcrumbList]`（首页→案卷/线索→标题）；首页新增 WebSite + SearchAction（指向 `/search/?q={search_term_string}`）；`BaseLayout` 的 `jsonLd` prop 支持数组
- **Cloudflare Web Analytics**：`siteConfig.ts` 新增 `cloudflareAnalyticsToken`（留空不输出）；`BaseLayout` 条件输出 beacon 脚本；middleware CSP 放行 `static.cloudflareinsights.com`（script-src）与 `cloudflareinsights.com`（connect-src），并加 `'wasm-unsafe-eval'` 供 Pagefind WebAssembly。**待办**：站长在仪表板开通后把 token 填入
- **删除冗余 OG PNG 副本**：全站只引用 `.jpg`，删除 251 个从未被引用的 `.png`（含 `og-default.png`），仓库/部署包减重约 11MB；生成脚本 `generate-share-images.mjs`、`export-og.mjs` 停产 PNG，`verify:og` 本就只查 jpg 无需改

### 2026-07-03 — SEO 修复：规范链接尾斜杠一致 + 删除页 301

针对 Google Search Console 报告的三类「无法编入索引」问题：

- **备用网页（有适当的规范标记）/ 网页会自动重定向**：根因是 canonical、内部链接、JSON-LD 全部用**无尾斜杠**地址（`/cases/foo`），而 sitemap 与 Cloudflare 实际返回 200 的是**有尾斜杠**目录式地址（`/cases/foo/`）——无尾斜杠版本会 301 到有尾斜杠版本，被 Google 判为重定向/重复页。
  - `BaseLayout.astro`：canonical 统一规范化为带尾斜杠（并把兜底 origin 修正为 `www.inferred.uk`）
  - 全站内部链接补尾斜杠：Header/Footer 导航、`CaseCard`、`RelatedCases`、案卷/线索详情页 prev/next 与「返回」链接、`clues/index`、首页 Hero/分区/继续推理/今日推荐/随机开案 JS、`archive` 标签筛选链接（`/archive/?type=…`）、案卷与线索 JSON-LD `url`
  - **localStorage 键（`inferred:progress:/cases/{slug}` 等）保持无尾斜杠不变**——那是存储键不是 URL，改了会丢用户进度
  - 结果：canonical = sitemap = 内部链接 = Cloudflare 200 地址，全部一致
- **未找到 (404)**：8 篇历史删除的线索（`locked-room-basics`、`hidden-passage-designs`、`psychological-misdirection`、`evidence-planting-methods`、`narrator-unreliability`、`fair-play-boundaries`、`edge-suspect-minimal-set`、`batch-technique-dedup`）在 `src/middleware.ts` 加 301，重定向到相关继任文章或 `/clues/`
- `pnpm check` 0 errors；构建验证 canonical/og:url/JSON-LD/内部链接均带尾斜杠且与 sitemap 吻合
- 后续：上线后到 GSC 对受影响页「验证修复」；新内容随索引重新抓取逐步转为「已编入索引」

### 2026-07-11 — 案卷扩充（151–155）

- 新增案卷 **5 篇**（caseId 151–155）：仪器/日志物证批次
  - 151 闸机空抬的那一次（地下停车场·空抬杆 + 岗亭键鼠静默伪造在岗）
  - 152 黎明跌穿的溶氧线（水族馆检疫池·溶氧/水位崩溃锚定排水时刻）
  - 153 没人按的那道黑场（剧场后台·灯光平板远程黑场掩护吊杆行凶）
  - 154 温探头挪到了隔壁缸（酱园·探头挪空缸伪造平稳曲线 + 搅拌电流）
  - 155 大风夜读零的风速仪（气象站·胶带固定转杯 vs 气压/超声波交叉校验）
- 每案 **3 道** frontmatter 选择题 + **5 题** `DeductionQuestions`；难度 4–5（155 为 5）；featured：151、154
- 案卷总数 **150 → 155**；线索总数不变 **89**；下一篇 `caseId` **156**

### 2026-07-15 — 案卷扩充（156–160）

- 新增案卷 **5 篇**（caseId 156–160）：行业记录仪批次
  - 156 棘轮只认四十七次（酒庄地窖·取样阀棘轮计数器 vs 品鉴日志不符，揭穿年份酒勾兑）
  - 157 胶口错了三天（缫丝厂·张力记录仪滚筒接纸胶点位置对不上走纸速度，纸带被调换）
  - 158 血泵算得比人诚实（血液透析中心·血泵转数记录 vs 护理时长缩水）
  - 159 两个高度，一句谎（跳伞俱乐部·AAD 开伞高度 vs 机载黑匣子舱门高度矛盾）
  - 160 多亮了两小时的灯（古籍修复室·紫外曝光记录仪 vs 工作日报缺口，揭穿孤本内页调换）
- 每案 **3 道** frontmatter 选择题 + **5 题** `DeductionQuestions`；难度 4–5；featured：156、159
- `pnpm check` 0 errors
- 案卷总数 **155 → 160**；线索总数不变 **89**；下一篇 `caseId` **161**

### 2026-07-21 — 案卷扩充（161–165）

- 新增案卷 **5 篇**（caseId 161–165）：行业记录仪批次二
  - 161 话筒亮着，人却不在（广播电台·播出自动化触发源标识 vs 主持人「全程直播」证词）
  - 162 壶是老的，窑是新的（紫砂陶艺坊·热电偶记录仪电窑曲线 vs 柴窑证书，揭穿仿古壶）
  - 163 气瓶比报告喘得更久（消防站·呼吸器气瓶压力记录仪 vs 出警报告缩短耗尽时间）
  - 164 项圈三周没歇过（马术俱乐部·心率/GPS 项圈云端记录 vs 训练日志，揭穿保险诈骗）
  - 165 推力表没让一成八（隧道盾构工地·主控系统推力记录仪 vs 项目日报「正常受控」）
- 每案 **3 道** frontmatter 选择题 + **5 题** `DeductionQuestions`；难度 4–5；featured：161、163
- `pnpm check` 0 errors；`pnpm og:export` + `pnpm verify:og` 通过（165 案全配图）
- 案卷总数 **160 → 165**；线索总数不变 **89**；下一篇 `caseId` **166**

### 2026-07-26 — 案卷扩充（166–170）

- 新增案卷 **5 篇**（caseId 166–170）：行业监测/日志批次三
  - 166 血库冰箱暖了十二分钟（中心血站·温度记录仪升温窗口 vs「门未开/停电」证词）
  - 167 芯片多洗了一次的那批床单（酒店洗衣房·RFID 二次全循环 vs 生产单只一轮）
  - 168 不是雷击的那次电压尖峰（变电站·SCADA 旁路合闸 vs 雷达远方雷击）
  - 169 跳过一道药浴的显影计时（胶片洗印厂·槽位停留 0 秒 vs 画格植入盗样）
  - 170 午夜走平的氧化还原电位（污水厂·ORP 走平 vs 加药泵电流，探头旁路）
- 每案 **3 道** frontmatter 选择题 + **5 题** `DeductionQuestions`；难度 4–5；featured：166、169
- `pnpm check` 0 errors；`pnpm og:export` + `pnpm verify:og` 通过（170 案全配图）
- 案卷总数 **165 → 170**；线索总数不变 **89**；下一篇 `caseId` **171**

### 2026-07-26 — 线索扩充（96–100）

- 新增线索 **5 篇**（order 96–100），与 166–170 行业监测批次配套：
  - 96 冷链温度记录仪：门开了多久
  - 97 RFID 二次循环：洗一遍给账看
  - 98 SCADA 与天气借口：尖峰从哪来
  - 99 工序计时被跳过：少走的那一步
  - 100 探头旁路与走平曲线：监测如何闭嘴
- 线索总数 **89 → 94**；一览表、批次记录、规模数字同步；下一线索 `order` **101**

### 2026-07-28 — 案卷扩充（171–173）

- 新增案卷 **3 篇**（caseId 171–173）：行业记录仪批次四
  - 171 联锁没拦住，报告拦住了（游乐园过山车·锁扣联锁传感器日志 vs 巡检报告「全部正常」）
  - 172 0.4秒，刹车片没瞒住（赛车维修站·ECU 黑匣子制动数据 vs 赛前检查表「检查合格」）
  - 173 机房热了三个钟头没人说（数据中心·温控系统云端记录 vs 巡检报告「温度正常」）
- 每案 **3 道** frontmatter 选择题 + **5 题** `DeductionQuestions`；难度 4–5；featured：171
- `pnpm check` 0 errors；`pnpm og:export` + `pnpm verify:og` 通过（173 案全配图）
- 案卷总数 **170 → 173**；线索总数不变 **94**；下一篇 `caseId` **174**
- 备注：本批次原计划编号 166–168，写作期间另一会话已并发把 166–170 推送至 `main`，编号冲突后重新分配为 171–173

### 2026-08-04 — 案卷扩充（174–178）

- 新增案卷 **5 篇**（caseId 174–178）：行业记录仪批次五
  - 174 地下水少了四成（高尔夫球场·灌溉控制器云端记录 vs 节水报告「下降 12%」，揭穿超采地下水）
  - 175 少烧了十五度（造纸厂·烘缸温度记录仪 vs 质检报告「全批次合格」，揭穿以次充好）
  - 176 省掉了一道结晶（巧克力工坊·调温机温度曲线 vs 工艺单「全程合规」，揭穿代可可脂掺假）
  - 177 九分钟，浅睡过去（医院手术室·麻醉机流量记录 vs 记录单「全程达标」，揭穿赶台次减浅麻醉）
  - 178 浮标记得那条近路（帆船俱乐部·GPS 航迹记录仪 vs 仲裁复核报告「航线合规」，揭穿决赛切标）
- 每案 **3 道** frontmatter 选择题 + **5 题** `DeductionQuestions`；难度 4–5；featured：174、177
- `pnpm check` 0 errors；`pnpm og:export` + `pnpm verify:og` 通过（178 案全配图）
- 案卷总数 **173 → 178**；线索总数不变 **94**；下一篇 `caseId` **179**

### 2026-08-11 — 案卷扩充（179–180）

- 新增案卷 **2 篇**（caseId 179–180）：行业记录仪批次六
  - 179 满座，报的却是十九人（影院·数字放映服务器日志 + 检票闸机记录 vs 票房结算表「特惠专场」，揭穿偷票房）
  - 180 另一双手，键盘认出来了（电竞俱乐部·反作弊系统设备指纹/击键特征 vs 赛后自查报告「均符合规定」，揭穿代打）
- 每案 **3 道** frontmatter 选择题 + **5 题** `DeductionQuestions`；难度 4–5；featured：179
- `pnpm check` 0 errors；`pnpm og:export` + `pnpm verify:og` 通过（180 案全配图）
- 案卷总数 **178 → 180**；线索总数不变 **94**；下一篇 `caseId` **181**

### 2026-08-18 — 案卷扩充（181–183）

- 新增案卷 **3 篇**（caseId 181–183）：行业记录仪批次七
  - 181 少烫了八度（果汁饮料工厂·巴氏杀菌记录仪 vs 出厂检验报告「全程达标」，揭穿杀菌不足）
  - 182 故障码，清不掉（汽车维修厂·OBD 诊断记录 vs 维修单「已更换」，揭穿刹车片维修造假）
  - 183 悄悄矮了五天的余氯（温泉水疗馆·循环水监测仪 vs 巡检记录「各项指标合格」，揭穿军团菌超标）
- 每案 **3 道** frontmatter 选择题 + **5 题** `DeductionQuestions`；难度 4–5；featured：181、183
- `pnpm check` 0 errors；`pnpm og:export` + `pnpm verify:og` 通过（183 案全配图）
- 案卷总数 **180 → 183**；线索总数不变 **94**；下一篇 `caseId` **184**

### 2026-09-23 — 案卷扩充（184–188）

- 新增案卷 **5 篇**（caseId 184–188）：行业记录仪批次八
  - 184 计价器多走了九公里（网约车车队·计价器/GPS 行车记录仪 vs 结算系统，揭穿克扣司机提成）
  - 185 出库之后，货还在架上（快递分拣中心·分拣系统扫描枪日志 vs 出库报告「无异常」，揭穿贵重包裹调包）
  - 186 渲染农场，账算多了（影视特效公司·渲染农场服务器日志 vs 结算报告，揭穿虚报渲染耗时）
  - 187 后台只认一千三百单（直播电商基地·平台后台成交数据 vs 战报，揭穿刷单骗取坑位费）
  - 188 远田，无人机没去过（农业植保公司·无人机飞控日志 vs 作业验收单「全部完成」，揭穿跳喷地块）
- 每案 **3 道** frontmatter 选择题 + **5 题** `DeductionQuestions`；难度 4–5；featured：184、188
- `pnpm check` 0 errors；`pnpm og:export` + `pnpm verify:og` 通过（188 案全配图）
- 案卷总数 **183 → 188**；线索总数不变 **94**；下一篇 `caseId` **189**

### 2026-10-10 — 每日悬案自动流水线上线，首篇产出（189）

- 新增 Routine「每日悬案：调研灵感 + 新增一案」：每天北京时间 08:45（UTC 00:45）自动触发，流程为 WebSearch 调研灵感（新型检测/鉴定设备动态或推理社区诡计趋势，严禁影射真实案件/真实人物）→ 查重最近 30–40 篇场景与诡计 → 按硬性规则写一篇 → `pnpm check`/`og:export`/`verify:og` 校验 → 更新 README → 直接合并推送 `main` → `PushNotification` 通知；任一环节不过关则跳过当天，不强行发布
- 首篇产出 **189 连续七小时，卫星没眨眼**（长途货运公司·深夜车队调度室·北斗卫星定位行驶记录仪 vs 运输日志「全程合规」，揭穿调度员篡改「已休息」状态掩盖司机超时驾驶）；灵感来自调研美国卡车行业电子记录仪（ELD）篡改瞒报疲劳驾驶的真实行业现象，仅借用其"记录仪 vs 人工报告"的抽象机制，剧情/人物/场景完全原创，场景本土化为国内强制安装的北斗行驶记录仪
- 每案 **3 道** frontmatter 选择题 + **5 题** `DeductionQuestions`；难度 5；featured：189
- `pnpm check` 0 errors；`pnpm og:export` + `pnpm verify:og` 通过（189 案全配图）
- 案卷总数 **188 → 189**；线索总数不变 **94**；下一篇 `caseId` **190**

### 2026-10-11 — 每日悬案自动流水线第二篇（190）

- 产出 **190 为什么迟了十三个小时才按**（远洋货轮·夜航驾驶台·VDR 航程数据记录仪环形缓存覆写 vs 数据完整性确认书「全程完整保存」，揭穿大副故意延迟触发保护程序任由录音被覆写毁证）；灵感来自调研航空黑匣子（CVR）行业监管动态——尼日利亚海事调查局谴责航空公司/飞行员覆写飞行记录器数据、美国延长驾驶舱语音记录器保存时长的新规，提炼出"环形缓存按固定周期自动覆写、延迟触发保护程序即可毁证"这一抽象机制，场景改写为国际海事组织（IMO）强制要求货轮安装的 VDR，剧情/人物完全原创
- 每案 **3 道** frontmatter 选择题 + **5 题** `DeductionQuestions`；难度 5；featured：190
- `pnpm check` 0 errors；`pnpm og:export` + `pnpm verify:og` 通过（190 案全配图）
- 案卷总数 **189 → 190**；线索总数不变 **94**；下一篇 `caseId` **191**

### 2026-10-12 — 每日悬案自动流水线第三篇（191）

- 产出 **191 阈值调高了，裂缝没停过**（大桥管理处·深夜监测中心·桁架节点应变传感器原始记录 vs 桥梁安全评估报告「各项指标正常」，揭穿维护主管私自上调报警阈值掩盖结构持续超标以避免大修封桥）；灵感来自调研桥梁结构健康监测（SHMS）行业动态——传感器故障导致异常数据降低诊断可靠性的学术报道、印度强制要求国道桥梁安装实时监测传感器的政策新闻，提炼出"独立传感器网络记录 vs 人为上调报警阈值使其沉默"这一抽象机制，剧情/人物/场景完全原创
- 每案 **3 道** frontmatter 选择题 + **5 题** `DeductionQuestions`；难度 5；featured：191
- `pnpm check` 0 errors；`pnpm og:export` + `pnpm verify:og` 通过（191 案全配图）
- 案卷总数 **190 → 191**；线索总数不变 **94**；下一篇 `caseId` **192**

### 2026-10-13 — 每日悬案自动流水线第四篇（192）· 风格多样化修正

- 用户反馈："一段时间内，同种风格类型不要这么集中。多去最新案件和悬疑故事中找灵感。"——复查 caseId 177–191（共 15 篇）的 `types` 标签，确认全部集中于"独立设备/传感器日志 vs 人工伪造报告"同一诡计家族（文书诡计/时间线诡计），已连续 15 篇未切换机制类型，触发风格多样化修正
- 产出 **192 那张脸，是被教出来的**（司法心理鉴定所·深夜档案室·心理误导/证词矛盾），主动放弃设备日志类机制，改用心理学诡计：心理咨询师借「记忆恢复」辅导对目击证人反复暗示，将模糊记忆置换成无辜者特征，构陷无辜嫌疑人、保护真凶脱罪；灵感来自调研悬疑剧《狩谎》引入心理学元素的创作趋势，提炼出"真实目击记忆模糊残缺 vs 被暗示植入的记忆反而细节过度精确"这一抽象心理学机制，剧情/人物/场景完全原创
- 每案 **3 道** frontmatter 选择题 + **5 题** `DeductionQuestions`；难度 5；featured：192
- `pnpm check` 0 errors；`pnpm og:export` + `pnpm verify:og` 通过（192 案全配图）
- 案卷总数 **191 → 192**；线索总数不变 **94**；下一篇 `caseId` **193**
- 已在每日巡检 Routine 的流水线提示词中新增强制性风格集中检查步骤：若近期连续 3 篇以上共享同一诡计家族，必须主动切换类型，并扩大调研来源至悬疑小说/剧集/社群讨论趋势，不再局限于设备行业新闻

### 2026-10-14 — 每日悬案自动流水线第五篇（193）· 继续风格多样化

- 延续前一天的风格多样化修正：grep caseId 178–192（共 15 篇），确认昨天刚切换过一次机制类型（192 为心理误导），今天不回头用「独立设备日志 vs 人工报告」家族，也不重复心理暗示类，改用声学物理诡计
- 产出 **193 呼救声，比回声快了一步**（峡谷攀岩基地·深夜救援指挥站·声学诡计/不在场证明）：峡谷回声指纹（由地形与声速决定、无法人为更改的物理规律）与官方「呼救来自对岸悬崖」的定位记录矛盾，揭穿攀岩教练用扬声器播放录音伪造游客仍在对岸存活呼救的假象，掩盖其在近侧检修平台行凶的真实时间和地点；灵感来自调研阿加莎·克里斯蒂《蓝罐之谜》中以虚构声音线索误导证人与读者的经典手法，以及近年推理作品常见的"声学指纹/频谱测谎"题材，提炼出"声音物理传播规律不会作假，会作假的是人对声源方向和时间的转述"这一抽象机制，剧情/人物/场景完全原创
- 每案 **3 道** frontmatter 选择题 + **5 题** `DeductionQuestions`；难度 5；featured：193
- `pnpm check` 0 errors；`pnpm og:export` + `pnpm verify:og` 通过（193 案全配图）
- 案卷总数 **192 → 193**；线索总数不变 **94**；下一篇 `caseId` **194**

### 2026-10-15 — 每日悬案自动流水线第六篇（194）· 连续第三天切换诡计类型

- 延续风格多样化：grep caseId 179–193（共 15 篇），确认最近两天已分别切换为心理误导（192）和声学诡计（193），今天继续不回头用「独立设备日志 vs 人工报告」家族，也不重复前两天用过的机制，改用视觉/镜像类诡计
- 产出 **194 反射里站着的，从来不是他**（水族馆·夜间保育走廊·视觉诡计/证词矛盾）：观测走廊玻璃在特定灯光角度下的反射几何（只取决于光学规律，无法人为更改）与当年目击证人「清楚看到某人站在通道口」的证词矛盾，揭穿值班保育员当晚恰好站在目击者身后的反射盲区，被误认成通道里的无辜同事，借此嫁祸脱罪、掩盖自己才是推人致死的真凶；灵感来自经典推理文学中常见的镜面/反射视觉误导手法原理（本站早期 023、056 两案已用过左右镜像反转类诡计，本案改用反射几何盲区与证词叠加的全新结构，避免重复），剧情/人物/场景完全原创
- 每案 **3 道** frontmatter 选择题 + **5 题** `DeductionQuestions`；难度 5；featured：194
- `pnpm check` 0 errors；`pnpm og:export` + `pnpm verify:og` 通过（194 案全配图）
- 案卷总数 **193 → 194**；线索总数不变 **94**；下一篇 `caseId` **195**

### 2026-10-16 — 每日悬案自动流水线第七篇（195）· 适度回归设备记录类机制

- grep caseId 180–194（共 15 篇），确认最近三天已连续切换了心理误导（192）、声学诡计（193）、视觉诡计（194）三种不同机制，符合"中间穿插别的类型"的要求；今天适度回归本站招牌的"独立设备记录 vs 人工文书"家族，但采用全新手法变体，避免与 177–191 批次的阈值篡改/覆写/延迟触发等旧手法重复
- 产出 **195 证书是真的，电池却换了一块**（电池检测认证中心·深夜测试车间·物证推理/文书诡计）：独立云端测试记录（自动化测试台实时写入，实验室无权限修改）显示涉事批次电池过充测试不合格，而实验室签发的产品合格证书却记载全项通过，揭穿检测实验室主管为赶订单交付时限，私自将不合格批次的测试任务编号调换关联成另一合格批次的数据，让有安全隐患的电池顶着合格证书流入市场；灵感来自调研检测机构被曝提交伪造设备测试报告的海外监管通报，提炼出"独立测试数据不会认错批次编号，会认错的是人为建立的编号关联关系"这一抽象机制（区别于此前的阈值调高/覆写/延迟触发，本案是批次编号张冠李戴的新变体），剧情/人物/场景完全原创
- 每案 **3 道** frontmatter 选择题 + **5 题** `DeductionQuestions`；难度 5；featured：195
- `pnpm check` 0 errors；`pnpm og:export` + `pnpm verify:og` 通过（195 案全配图）
- 案卷总数 **194 → 195**；线索总数不变 **94**；下一篇 `caseId` **196**

### 2026-10-17 — 每日悬案自动流水线第八篇（196）· 首次纯时间知识诡计

- grep caseId 181–195（共 15 篇），确认 195 刚回归设备记录类机制（物证推理/文书诡计）仅 1 篇，不构成连续集中；为保持持续多样化，今天继续切换类型，选用此前从未使用过的"经典时间诡计"方向——不是记录仪 vs 报告的比对型诡计，而是纯粹依赖天文/计时知识本身的系统性偏差
- 产出 **196 慢了十四分钟的，不是日晷**（天文馆古代计时展区·深夜观星台·经典时间诡计/证词矛盾）：均时差（真太阳时与标准时间之间由地球公转轨道和地轴倾斜决定的天文常数，写在天文年历上，任何人无法篡改）与当年调查组未经修正直接采信的日晷目击证词时间矛盾，揭穿讲解员早已清楚这一天文知识盲点，利用十四分钟的系统性偏差为自己伪造了不在场窗口，掩盖推人致死的真相；灵感来自均时差（equation of time）这一真实天文现象——日晷与钟表之间最大可达约十六分钟的系统性时差，提炼出"时间测量工具本身存在的知识性偏差可以被人利用，而非记录装置被篡改"这一全新抽象机制，站内首次采用，剧情/人物/场景完全原创
- 每案 **3 道** frontmatter 选择题 + **5 题** `DeductionQuestions`；难度 5；featured：196
- `pnpm check` 0 errors；`pnpm og:export` + `pnpm verify:og` 通过（196 案全配图）
- 案卷总数 **195 → 196**；线索总数不变 **94**；下一篇 `caseId` **197**

### 2026-10-18 — 每日悬案自动流水线第九篇（197）· 首次方言同音字文字诡计

- grep caseId 182–196（共 15 篇），确认最近 5 天已连续切换了心理误导（192）、声学诡计（193）、视觉诡计（194）、设备记录（195）、经典时间诡计（196）五种不同机制，风格多样化持续健康运转；今天继续切换，选用站内从未使用过的"文字诡计"方向——利用方言同音字造成的书面记录误记
- 产出 **197 门禁不认同音字**（地方戏曲剧团·深夜后台天桥·文字诡计/身份伪装）：门禁刷卡系统（靠刷卡识别身份，不受口音影响）记录的真实进出轨迹，与交接班登记本（值班登记员凭口音代笔书写姓名）记载的签到姓名矛盾，揭穿后台技术主管利用自己姓氏「逄」与同事「庞晏」在当地方言中几乎同音的巧合，让登记员误记姓名，借此让自己脱离嫌疑范围、嫁祸无辜同事；灵感来自方言同音字导致书面误记这一语言学现象，提炼出"身份识别系统分为认人的（刷卡/生物识别）和认声音的（人工代笔记录），两者之间的鸿沟可以被同音姓氏利用"这一全新抽象机制，站内首次采用，剧情/人物/场景完全原创
- 每案 **3 道** frontmatter 选择题 + **5 题** `DeductionQuestions`；难度 5；featured：197
- `pnpm check` 0 errors；`pnpm og:export` + `pnpm verify:og` 通过（197 案全配图）
- 案卷总数 **196 → 197**；线索总数不变 **94**；下一篇 `caseId` **198**

### 2026-10-19 — 每日悬案自动流水线第十篇（198）· 首次本格密室诡计

- grep caseId 183–197（共 15 篇），确认最近 6 天已连续切换了心理误导（192）、声学诡计（193）、视觉诡计（194）、设备记录（195）、经典时间诡计（196）、文字诡计（197）六种不同机制，风格多样化持续健康运转；今天继续切换，选用站内近 50 篇内从未使用过的"本格密室"方向
- 产出 **198 那扇门，被卸下来又装了回去**（古建筑保护研究所·深夜修复工地厢房·密室诡计/物证误导）：门框铰链侧的异常木质磨损痕迹，与当年「反锁密室，排除他杀」的结案认定矛盾，揭穿修复工匠主管利用传统品字形暗销门轴可在不破坏门闩情况下整体拆卸的工艺知识，卸门行凶后再装回原位伪造密室；灵感来自传统木构建筑暗销门轴工艺原理，提炼出"反锁的只是门闩，不是整扇门；密室的破绽不在锁具，而在门框本身是否曾被拆卸"这一全新抽象机制，全部物证均为建筑工艺/物理痕迹类，不依赖任何电子记录装置，站内首次采用，剧情/人物/场景完全原创
- 每案 **3 道** frontmatter 选择题 + **5 题** `DeductionQuestions`；难度 5；featured：198
- `pnpm check` 0 errors；`pnpm og:export` + `pnpm verify:og` 通过（198 案全配图）
- 案卷总数 **197 → 198**；线索总数不变 **94**；下一篇 `caseId` **199**

### 2026-10-20 — 每日悬案自动流水线第十一篇（199）· 首次笔顺鉴定类临终留言

- grep caseId 184–198（共 15 篇），确认最近 7 天已连续切换了心理误导、声学诡计、视觉诡计、设备记录、经典时间诡计、文字诡计、密室诡计七种不同机制，风格多样化持续健康运转；今天继续切换，选用站内近 150 篇内从未使用过的笔顺鉴定类"临终留言"方向
- 产出 **199 他到底想刻哪个字**（篆刻书法工作室·深夜创作室·临终留言/物证误导）：汉字规范运刀笔顺（书写训练中固定的规范，不因刻痕残缺而改变）与当年仅凭刻痕外观做出的字形认定矛盾，揭穿真凶利用自己姓氏开头部首与无辜同学姓氏部首外观相近、但笔顺规律完全不同这一巧合，让临终刻痕被误判指向无辜者，自己则从未被纳入嫌疑范围；灵感来自书法篆刻领域"笔顺决定运刀方向"的工艺原理，提炼出"临终留言的破绽不在写了什么，而在落笔顺序"这一全新抽象机制，站内首次采用，剧情/人物/场景完全原创
- 每案 **3 道** frontmatter 选择题 + **5 题** `DeductionQuestions`；难度 5；featured：199
- `pnpm check` 0 errors；`pnpm og:export` + `pnpm verify:og` 通过（199 案全配图）
- 案卷总数 **198 → 199**；线索总数不变 **94**；下一篇 `caseId` **200**

### 2026-10-21 — 每日悬案自动流水线第十二篇（200）· 里程碑：第 200 篇案卷

- 站内案卷正式突破 **200 篇**。grep caseId 185–199（共 15 篇），确认最近 7 天已连续切换了七种不同诡计机制（心理误导、声学诡计、视觉诡计、设备记录、经典时间诡计、文字诡计、密室诡计、临终留言），风格多样化已稳定运转超过一周；本篇距上次设备记录类机制（195）已过去 4 篇，适度回归这一招牌家族，但采用全新手法变体
- 产出 **200 瓦斯躲过了十分钟一次的提问**（矿山通风调度中心·深夜井下监测站·物证推理/文书诡计）：独立瓦斯浓度传感器网络原始采样记录（设计采样周期 30 秒一次，矿方无权限修改）与矿方提交的安全生产日报矛盾，揭穿矿井安全主管私自将采样周期拉长至约 10 分钟一次，让瞬时性的瓦斯浓度超标峰值恰好落在两次采样之间被系统性漏采，以此掩盖瓦斯涌出风险、避免触发停产预警影响产量考核；手法区别于此前的阈值调高（191）、环形缓存覆写（190）、批次编号调换（195）、延迟触发保护程序（189）等变体，改用"拉长采样间隔导致漏采"这一全新抽象机制，剧情/人物/场景完全原创
- 每案 **3 道** frontmatter 选择题 + **5 题** `DeductionQuestions`；难度 5；featured：200
- `pnpm check` 0 errors；`pnpm og:export` + `pnpm verify:og` 通过（200 案全配图）
- 案卷总数 **199 → 200**；线索总数不变 **94**；下一篇 `caseId` **201**

### 2026-10-22 — 每日悬案自动流水线第十三篇（201）· 纯证词/动线逻辑不在场证明破解

- grep caseId 186–200（共 15 篇），确认 200 刚回归设备记录类机制仅 1 篇，不构成连续集中；为保持持续多样化，今天继续切换，选用纯证词/动线逻辑类的"不在场证明破解"——区别于 193 声学诡计里物理声学现象驱动的不在场破解，本篇完全不涉及任何电子设备、声学或视觉现象，纯靠步行耗时物理下限与证词时刻的逻辑矛盾
- 产出 **201 三分钟，走不完那段丛林路**（户外拓展训练基地·深夜丛林关卡休息站·不在场证明/证词矛盾）：丛林唯一路径的实测步行耗时下限（无捷径，不会因任何人的说法而改变）与关卡监督员编造的目击时刻矛盾，揭穿其在学员通过绳索桥时离岗破坏防护装置致其坠落受伤，再编造一个早于步行耗时下限、物理上不可能发生的目击时刻，企图证明自己全程在岗；提炼出"证词的破绽不在说了什么，而在时间点是否超出了物理可能性"这一全新抽象机制，核心推理完全依赖人工手写记录与路径实测数据，不借助任何录音/录像/传感器设备，剧情/人物/场景完全原创
- 每案 **3 道** frontmatter 选择题 + **5 题** `DeductionQuestions`；难度 5；featured：201
- `pnpm check` 0 errors；`pnpm og:export` + `pnpm verify:og` 通过（201 案全配图）
- 案卷总数 **200 → 201**；线索总数不变 **94**；下一篇 `caseId` **202**

### 2026-10-23 — 每日悬案自动流水线第十四篇（202）· 首次纯文本叙事层面诡计

- grep caseId 188–201（共 14 篇），确认风格多样化已连续运转超过十天；今天选用 Routine 建议清单中此前唯一未尝试过的方向——"叙述性诡计/视角误导"。考虑到本站固定的物证清单+推理问答结构不适合纯粹"误导读者"式的元叙事手法，改为可嵌入物证框架的变体：诡计发生在文本内容本身的虚实边界上，而非物理证据或声学/视觉现象
- 产出 **202 写得太准的，从来不是虚构**（推理小说出版社·深夜审稿室·叙述性诡计/物证误导）：投稿作家手稿里一段「虚构情节」精确复刻了三周前一起死亡事件中从未对外公开的现场细节，揭穿作家把自己亲身经历的真实作案过程当作小说素材写了出来，利用「手稿内容理所当然是虚构创作」这一默认叙事前提隐藏真相；提炼出"诡计运作在读者如何解读一份文本，而非物理证据本身"这一全新抽象机制，站内首次采用，剧情/人物/场景完全原创
- 每案 **3 道** frontmatter 选择题 + **5 题** `DeductionQuestions`；难度 5；featured：202
- `pnpm check` 0 errors；`pnpm og:export` + `pnpm verify:og` 通过（202 案全配图）
- 案卷总数 **201 → 202**；线索总数不变 **94**；下一篇 `caseId` **203**

### 2026-10-24 — 每日悬案自动流水线第十五篇（203）· 首次纯标识物身份伪装

- grep caseId 189–202（共 14 篇），确认风格多样化已连续运转超过十二天；今天补齐 Routine 建议清单中最后一个未以主机制形式尝试过的方向——"身份伪装/身份误认"（此前 180、197 均只作为次要标签出现，197 用的是方言同音辅助身份冒用）。为避免与 197 的戏曲剧团场景重叠，改用全新场景与手法
- 产出 **203 二号还在，人已经走了**（击剑俱乐部·深夜训练馆更衣室·身份伪装/物证误导）：护具检修记录按编号布条登记而非真实姓名、编号布条挂在公共衣架上不与具体人绑定，与独立的人工考勤登记（按真实姓名签到签退）矛盾，揭穿助教借用已离场同事留下的编号布条冒充其完成检修，实则动手破坏致运动员受伤；提炼出"外部标识物（编号/工牌/布条）只认标识不认人，能被任何人临时借用"这一全新抽象机制，与 197 的方言同音身份冒用在手法上完全不同，剧情/人物/场景完全原创
- 每案 **3 道** frontmatter 选择题 + **5 题** `DeductionQuestions`；难度 5；featured：203
- `pnpm check` 0 errors；`pnpm og:export` + `pnpm verify:og` 通过（203 案全配图）
- 案卷总数 **202 → 203**；线索总数不变 **94**；下一篇 `caseId` **204**

### 2026-10-25 ～ 2026-10-31 — 每日巡检暂停

- 应用户要求，暂停"每日悬案：调研灵感 + 新增一案" Routine（trigger_id: `trig_019BGB1oMbuyYfnw9568yJoZ`），期间未产出新案卷
- 已设置一次性自唤醒提醒，于 11 月 1 日自动重新启用该 Routine 并通知用户

### 2026-11-02 — 每日悬案自动流水线第十六篇（204）· 暂停恢复后首篇

- grep caseId 190–203（共 14 篇），确认风格多样化已完整轮换过 Routine 建议清单中的全部类型；距上次设备记录类机制（200）已过去 3 篇（192→201/202 的多样化期间），适度回归这一招牌家族，采用全新手法变体
- 产出 **204 传感器关了，裂缝没停**（风电场运维中心·深夜叶片监测站·物证推理/文书诡计）：风机叶片双传感器冗余系统中 A 号传感器持续报警后被维护主管远程禁用，系统随后仅依据仍显示正常的 B 号传感器生成「结构健康」报告，揭穿其为避免停机检修影响发电量考核而私自掐断报警传感器，掩盖叶片结构持续超标直至疲劳断裂飞出伤人；手法区别于此前的阈值调高（191）、环形缓存覆写（190）、批次编号调换（195）、延迟触发（189）、采样周期拉长（200）等变体，改用"冗余传感器之一被禁用、只留另一个正常读数说话"这一全新抽象机制，剧情/人物/场景完全原创
- 每案 **3 道** frontmatter 选择题 + **5 题** `DeductionQuestions`；难度 5；featured：204
- `pnpm check` 0 errors；`pnpm og:export` + `pnpm verify:og` 通过（204 案全配图）
- 案卷总数 **203 → 204**；线索总数不变 **94**；下一篇 `caseId` **205**

### 2026-11-03 — 每日悬案自动流水线第十七篇（205）· 心理误导新变体

- grep caseId 191–204（共 14 篇），确认 204 刚回归设备记录类机制仅 1 篇，不构成连续集中；今天继续切换类型，重新选用"心理误导"方向，但换用与 192（记忆恢复暗示植入）完全不同的心理学机制——利用魔术设计本身量化测试出的"注意力转移盲区窗口"
- 产出 **205 十八秒的盲区，藏进去的是人**（魔术俱乐部·深夜后台排练厅·心理误导/不在场证明）：魔术设计手册记载的「长绸飞牌」把戏 18 秒注意力转移窗口（经多次排练测试验证的量化设计参数，不会因证词改变）与在场人员「没注意到任何人离开」的证词矛盾，揭穿助理魔术师利用这套把戏本身设计好的注意力盲区离开排练位置行凶，再借助"大家当时确实都没注意到"这个真实但被利用的心理学现象脱罪；提炼出"注意力转移窗口本是魔术行业的专业工艺参数，却可以被用来给自己制造一段无人知晓的空白"这一全新抽象机制，与 192 的记忆植入机制完全不同，剧情/人物/场景完全原创
- 每案 **3 道** frontmatter 选择题 + **5 题** `DeductionQuestions`；难度 5；featured：205
- `pnpm check` 0 errors；`pnpm og:export` + `pnpm verify:og` 通过（205 案全配图）
- 案卷总数 **204 → 205**；线索总数不变 **94**；下一篇 `caseId` **206**

### 2026-11-04 — 每日悬案自动流水线第十八篇（206）· 声学诡计新变体

- grep caseId 192–205（共 14 篇），确认风格多样化持续运转；今天重新选用"声学诡计"方向，但换用与 193（峡谷回声指纹/传播延迟计算）完全不同的物理机制——录音棚内由房间几何结构决定的驻波死点（某些频率下声音会在特定位置被完全抵消）
- 产出 **206 那个角落，声音从来传不出去**（专业录音棚·深夜混音室·声学诡计/证词矛盾）：录音棚专业声学测绘报告记载的驻波死点位置与控制室「全程没有听到任何异常」的证词矛盾，揭穿制作人利用自己深知的声学死点在该位置对歌手加害，证人的「没听到」从头到尾都是真话，只是没人想到那个角落本来就传不出声音；提炼出"驻波死点是建筑声学的客观物理现象，可以被用来给凶手制造一段连声音都抵达不了的空间"这一全新抽象机制，与 193 的回声延迟计算机制完全不同，剧情/人物/场景完全原创
- 每案 **3 道** frontmatter 选择题 + **5 题** `DeductionQuestions`；难度 5；featured：206
- `pnpm check` 0 errors；`pnpm og:export` + `pnpm verify:og` 通过（206 案全配图）
- 案卷总数 **205 → 206**；线索总数不变 **94**；下一篇 `caseId` **207**

### 2026-11-05 — 每日悬案自动流水线第十九篇（207）· 视觉诡计新变体

- grep caseId 193–206（共 14 篇），确认风格多样化持续运转；今天重新选用"视觉诡计"方向，但换用与 194（玻璃反射盲区）完全不同的光学机制——展厅本身设计的强制透视（两个实际相距很远的位置在固定观测点会产生视觉空间重叠）
- 产出 **207「安全位置」根本不在那儿**（光影艺术馆·深夜强制透视展厅·视觉诡计/物证误导）：展厅强制透视设计的技术图纸记载的视觉错位范围与讲解员「清楚看到安全观景台」的证词矛盾，揭穿技术总监利用自己深知的强制透视原理引导受害人站在悬空平台边缘、却让证人从固定观测点看成了安全区域；提炼出"强制透视是建筑/展陈设计的客观光学现象，可以被用来让两个实际相距很远的位置在证人眼里变成同一个地方"这一全新抽象机制，与 194 的镜面反射盲区机制完全不同，剧情/人物/场景完全原创
- 每案 **3 道** frontmatter 选择题 + **5 题** `DeductionQuestions`；难度 5；featured：207
- `pnpm check` 0 errors；`pnpm og:export` + `pnpm verify:og` 通过（207 案全配图）
- 案卷总数 **206 → 207**；线索总数不变 **94**；下一篇 `caseId` **208**

### 2026-11-06 — 每日悬案自动流水线第二十篇（208）· 设备记录新变体：基线污染

- grep caseId 194–207（共 14 篇），确认最近 3 篇（205/206/207）持续切换类型，设备记录类机制上次出现在 204（4 篇前），适度回归，采用全新手法变体
- 产出 **208 基线动了，伤就看不见了**（索道缆车运营公司·深夜缆索检修站·物证推理/文书诡计）：钢缆张力监测系统的基线值被人为重新设定到已损伤的状态，与「偏差正常，钢缆状态良好」的评估报告矛盾，揭穿维护主管为避免停运更换钢缆影响旅游旺季收入，私自污染衡量损伤的参照点本身；手法区别于此前的阈值调高（191）、环形缓存覆写（190）、批次编号调换（195）、采样周期拉长（200）、冗余传感器禁用（204）等变体，改用"参照基线本身被篡改，让所有后续的偏差计算都建立在被污染的零点上"这一全新抽象机制，剧情/人物/场景完全原创
- 每案 **3 道** frontmatter 选择题 + **5 题** `DeductionQuestions`；难度 5；featured：208
- `pnpm check` 0 errors；`pnpm og:export` + `pnpm verify:og` 通过（208 案全配图）
- 案卷总数 **207 → 208**；线索总数不变 **94**；下一篇 `caseId` **209**

### 2026-11-07 — 每日悬案自动流水线第二十一篇（209）· 历法闰月新变体

- grep caseId 195–208（共 14 篇），确认风格多样化持续运转；今天重新选用"经典时间诡计"方向，但换用与 196（均时差/日晷）完全不同的历法机制——农历闰月被故意漏算导致的公历日期换算错误
- 产出 **209 闰月被漏算，日子就提前了**（历法研究所·深夜历算室·经典时间诡计/物证误导）：国家天文台官方历书记载的闰六月（公开权威历法事实，任何人无法篡改）与合伙人提交的、忽略闰月简化换算出的「到期日提醒」函件矛盾，揭穿其故意用会算错的换算方法让对方误以为提前违约，激化合伙分红纠纷致人受伤；提炼出"历法闰月是写在官方历书上的客观事实，可以被人故意用简化算法绕过来制造一个月的时间差"这一全新抽象机制，与 196 的天文均时差机制完全不同，剧情/人物/场景完全原创
- 每案 **3 道** frontmatter 选择题 + **5 题** `DeductionQuestions`；难度 5；featured：209
- `pnpm check` 0 errors；`pnpm og:export` + `pnpm verify:og` 通过（209 案全配图）
- 案卷总数 **208 → 209**；线索总数不变 **94**；下一篇 `caseId` **210**

### 2026-11-08 — 每日悬案自动流水线第二十二篇（210）· 里程碑：第 210 篇案卷 · 文字诡计新变体

- 站内案卷正式突破 **210 篇**。grep caseId 196–209（共 14 篇），确认风格多样化持续运转；今天重新选用"文字诡计"方向，但换用与 197（方言同音字误记）完全不同的语言学机制——古汉语句读歧义（一句无标点的手写文本，依据不同的断句方式可以读出两种截然相反的归属结果）
- 产出 **210 断句点歪了，家产就偏了**（古籍文献研究所·深夜文献研究室·文字诡计/物证误导）：一份无标点的手写遗嘱原稿，依据古汉语虚词使用规范应断句为财产归幼子一方，而当年公证处采用的断句却让财产归了大房，揭穿大房一方亲属利用这个对自己有利但不符合文献学规范的断句长期获益，在死者准备纠正断句时将其杀害；提炼出"古汉语句读有文献学规范、不是任意解读，断句位置本身可以被人用来反转财产归属"这一全新抽象机制，与 197 的方言同音字误记完全不同，剧情/人物/场景完全原创
- 每案 **3 道** frontmatter 选择题 + **5 题** `DeductionQuestions`；难度 5；featured：210
- `pnpm check` 0 errors；`pnpm og:export` + `pnpm verify:og` 通过（210 案全配图）
- 案卷总数 **209 → 210**；线索总数不变 **94**；下一篇 `caseId` **211**

### 2026-11-09 — 每日悬案自动流水线第二十三篇（211）· 密室诡计新变体

- grep caseId 197–210（共 14 篇），确认风格多样化持续运转；今天重新选用"密室诡计"方向，但换用与 198（传统暗销门轴可拆卸）完全不同的本格机制——冰块延迟落锁（预先放置的冰块暂时卡住门闩，待其完全融化后门才真正反锁，形成密室是"延迟形成"而非案发当时就存在）
- 产出 **211 冰化之前，那扇门根本没锁上**（冰雕艺术馆·深夜冰雕展厅·密室诡计/物证误导）：门闩凹槽内的异常水渍痕迹与当年「反锁密室，排除他杀」的结案认定矛盾，揭穿雕刻师用提前切好、精确计算融化时间的冰块卡住门闩，制造密室假象后从容离开，待冰块完全融化门才真正落锁；提炼出"密室的破绽不在门闩反锁与否，而在门闩落下的那一刻，到底是不是案发时刻"这一全新抽象机制，核心物证依赖温控系统记录换算的物理融化时间，不依赖任何可拆卸构件，与 198 的门轴拆卸完全不同，剧情/人物/场景完全原创
- 每案 **3 道** frontmatter 选择题 + **5 题** `DeductionQuestions`；难度 5；featured：211
- `pnpm check` 0 errors；`pnpm og:export` + `pnpm verify:og` 通过（211 案全配图）
- 案卷总数 **210 → 211**；线索总数不变 **94**；下一篇 `caseId` **212**

### 2026-11-09 — 标签归一化（`types` 词表）

- 起因：`types` 是自由文本，全站累积 **135 个不同标签**（「密室」「密室诡计」「假密室」「本格密室」并存；夹杂塞耶斯式/硬汉派等作家流派、敲诈/保险诈骗等动机、监控等场景词），首页入口与档案页筛选因此大量漏项（点「密室」只能筛出 9 篇，实际同类 22 篇），相关案卷评分也因同义标签对不上而失准
- 归并为 **21 个规范标签**（见上文「标签词表」）：同义变体合并；流派/动机/场景类标签移除；新增 `仪器记录` 标签标识「独立仪器记录 vs 人工报告」招牌机制家族（caseId 151–191、195/200/204/208 共 45 篇，加上早期的 108，合计 46 篇；原先被泛泛标成 `物证推理`），以便风格集中检查直接 grep；原「时间线诡计」「经典时间诡计」等并入 `时间诡计`，首页入口同步改名
- 改动 **166 篇**案卷 frontmatter（只改 `types` 块，正文零改动）；`content.config.ts` 新增 `CASE_TYPES` 并用 `z.enum` 校验，今后写出词表之外的标签会让 `pnpm check` 报错
- 遗留：25 篇早期案卷因流派标签被移除后只剩 1 个标签，可后续酌情补第二标签
- 验证：`pnpm check` 0 errors；`pnpm build` 通过；本地 dev 实测档案页 211 张卡片、筛选标签恰为 21 个，首页 6 个类型入口均有对应案卷

### 2026-11-10 — 每日悬案自动流水线第二十四篇（212）· 高海拔烧水与封闭山屋

- 产出 **212 烧开一锅水，要五十分钟**（垭口山屋·封路的暴风雪夜·暴风雪山庄/自然现象）：山屋墙上的《高海拔炊事须知》写明本屋海拔约 4900 米、水约 84℃ 即沸、融雪烧开一锅需约 50 分钟，而摄影师邬峻称自己 23:10 起火、23:35 前就端出热汤；管理员 22:50 见到冷灶、灶上无锅。热汤只能是事先做好、装保温壶带上山的，所谓厨房不在场时间是编造的，那二十多分钟他正在后侧杂物间行凶。红鲱鱼：队医樊雪（安全分歧）、学员卞澈（欠培训费、借过对讲机），均有可核实行踪
- 刻意与近期案卷拉开结构：清晨发现尸体，封闭环境，不再沿用「深夜 + 复核三周前旧案的研究员被灭口」骨架；标签仅用 `暴风雪山庄` + `自然现象`，不再填 `物证误导`；核心物证是自然规律（海拔—沸点—耗时）而非独立仪器记录，避开 `仪器记录` 家族
- 每案 **3 道** frontmatter 选择题 + **5 题** `DeductionQuestions`；难度 5；featured：212
- `pnpm check` 0 errors；`pnpm og:export` + `pnpm verify:og` 通过（212 案全配图）
- 案卷总数 **211 → 212**；线索总数不变 **94**；下一篇 `caseId` **213**

### 2026-11-11 — 每日悬案自动流水线第二十五篇（213）· 校对符号里的临终留言

- 产出 **213 校对了一辈子，他死前改了一行字**（县志办公室·付印前一天的清晨校样室·临终留言/证词矛盾）：终审校对钟敛死前在样张末页的编纂责任栏里，把「禹成」划去、在「宓明」下面点了一排小点。警方按外行直觉扣押了被加点的宓明；而办公室统一执行的《校样标记约定》写明「划去＝该处应删，不应存在」「下加连续小点＝原文无误，保留不动」，死者是在替宓明洗清并指认被划去者。真凶是私下收取五十四万元、在志书人物篇临时加塞十一个入志名额的编务主管禹成。红鲱鱼：宓明（送货签收单+门卫同证）、曲弥（审读会签到册+三名同席者），均有可核实行踪
- 机制为「专业约定符号 vs 外行直觉读法」的反转，规则以案内《校样标记约定》给出，不引用真实标准；刻意与近期案卷拉开：非独立仪器记录，非时间/历法，非「复核旧案的研究员被灭口」骨架，场景为清晨而非深夜
- 每案 **3 道** frontmatter 选择题 + **5 题** `DeductionQuestions`；难度 5；featured：213
- `pnpm check` 0 errors；`pnpm og:export` + `pnpm verify:og` 通过（213 案全配图）
- 案卷总数 **212 → 213**；线索总数不变 **94**；下一篇 `caseId` **214**

### 2026-11-12 — 每日悬案自动流水线第二十六篇（214）· 口语里的「ta」与笔录里的「他」

- 产出 **214 证人只说了一个 tā**（临江老年公寓·周日午休时的楼梯平台·叙述性诡计/动线推理）：退休公证员汤槐在主楼梯被人从身后推下，失明的蔺婆婆只听见、闻到了「ta」：脚步轻、玉器叩扶手一声脆响、栀子味花露水。书记员速记底稿写的是拼音 ta，正式笔录整理时统一写成「他」，警方据此只查男性、先行扣押水电工巴强。真凶是伪造蔺婆婆授权书与遗嘱签名的行政社工隋玉兰：扶手上的玉石微粒与崩口玉镯一致，保洁洪婶看见她 13:12 往员工梯走、13:38 才回，推翻了「一直在办公室」。红鲱鱼：巴强（屋顶工单+保安同证）、郁敏（院长办公室会议+三名家属同证），均有可核实行踪
- 机制为「汉语口语他/她同音，笔录整理时默认写成他，把嫌疑范围无端缩小一半」，属中文语境独有的叙述性诡计；刻意与近期案卷拉开：非仪器记录、非时间/历法、非密室，场景为白天而非深夜，且不是「复核旧案的研究员被灭口」骨架
- 每案 **3 道** frontmatter 选择题 + **5 题** `DeductionQuestions`；难度 5；featured：214
- `pnpm check` 0 errors；`pnpm og:export` + `pnpm verify:og` 通过（214 案全配图）
- 案卷总数 **213 → 214**；线索总数不变 **94**；下一篇 `caseId` **215**

### 2026-11-13 — 每日悬案自动流水线第二十七篇（215）· 延迟发作与倒推窗口

- 产出 **215 发作在晚宴之后，下手在晚宴之前**（海岛婚庆庄园·婚礼前一天的彩排日·医药毒理/不在场证明）：新娘的父亲蒲震在彩排晚宴后 21:20 因延迟型 α-半乳糖过敏身亡，所有人盯着晚宴与主厨。诊疗卡写明含哺乳动物成分的食物通常延迟约 3–6 小时发作，倒推窗口 15:20–18:20 只有 16:30 的下午茶，午餐与晚宴都在窗口之外。真凶是虚增婚庆预算四十二万元的婚礼策划师戈蓉：点心盒封条被庄园办公室胶带重贴、残渣检出牛油与明胶、客房冰箱有同款牛油酥，服务生看见她亲手捧盒入亭。红鲱鱼：郦昂（只出早餐与晚宴，留样送检无致敏成分）、关屹（16:00–20:50 在大陆取婚戒，船票与船员同证），均有可核实证据
- 机制为「症状出现的时刻不等于致病食物入口的时刻」，医学滞后期倒推，不是仪器记录比对；刻意与近期案卷拉开：不是时间/历法/文字类，场景为白天海岛而非深夜，非「复核旧案的研究员被灭口」骨架；诊疗卡的 3–6 小时为案内设定（检索资料显示不同来源给出 2–8 小时区间，窗口外的午餐与晚宴在该区间内同样被排除）
- 每案 **3 道** frontmatter 选择题 + **5 题** `DeductionQuestions`；难度 5；featured：215
- `pnpm check` 0 errors；`pnpm og:export` + `pnpm verify:og` 通过（215 案全配图）
- 案卷总数 **214 → 215**；线索总数不变 **94**；下一篇 `caseId` **216**

### 2026-11-23 — HTML 响应补齐 HSTS 安全头

- **问题**：`public/_headers` 声明的 `Strict-Transport-Security` 只作用于静态资源；首页、列表页等 SSR 的 HTML 响应由 `src/middleware.ts` 设安全头，其中缺 HSTS，线上 `curl -I https://inferred.uk/` 看不到该头
- **修复**：`src/middleware.ts` 的 `SECURITY_HEADERS` 新增 `Strict-Transport-Security: max-age=31536000; includeSubDomains; preload`，与 `_headers` 取值一致；无新增 Cloudflare 资源，免费额度内

### 2026-06-26 — 案卷扩充（146–150）+ 线索（91–95）

- 新增案卷 **5 篇**（caseId 146–150）：工业与日常物证批次
  - 146 纬纱梭多数了一拍（纺织厂·机械停梭位 vs 电子产量覆写）
  - 147 半夜沉下去的蜂箱秤（养蜂场·物联网秤骤降与账面差额）
  - 148 色带重叠的那一分钟（打字机修理店·色带叠印伪造遗嘱时间）
  - 149 四号道没清过的冰（溜冰馆·清冰车 GPS 跳过与旧冰纹）
  - 150 救生艇点名少了一名（邮轮·重复姓名掩盖缺员）
- 新增线索 **5 篇**（order 91–95），与案卷诡计配套
- 每案 **3 道** frontmatter 选择题 + **5 题** `DeductionQuestions`；难度 4–5（150 为 5）
- 案卷总数 **145 → 150**；线索总数 **84 → 89**；下一篇 `caseId` **151**

### 2026-06-29 — 案卷扩充（141–145）

- 新增案卷 **5 篇**（caseId 141–145）：场景/物证扩展批次
  - 141 反扣的那只快挂（攀岩馆·确保失效物证 + 镁粉掌纹/前台系统时间）
  - 142 夜班印错的那一令纸（印刷厂·偷印防伪票证，机器计数/墨辊温度揭穿停机）
  - 143 温室里那粒早开的花粉（植物园·昙类花粉夜间时钟锁定死亡时间）
  - 144 多走了一趟的缆车（滑雪场·缆车空载计数 + 电机日志/唯一钥匙）
  - 145 芯片读出另一只狗（宠物医院·倒卖管制药 + 火化焚尸，宠物芯片身份不符）
- 每案 **3 道** frontmatter 选择题 + **5 题** `DeductionQuestions`；难度 3–4
- `pnpm check` 0 errors；`og:export` + `verify:og` 通过（145 案全配图）
- 案卷总数 **140 → 145**；一览表、批次记录、规模数字、下一篇 `caseId`（146）同步

### 2026-06-28 — 裸域名 522 解决

- `https://inferred.uk`（不带 www）恢复正常访问，先前的 Error 522 已解决
- README 域名状态表、当前待办、「域名与部署现状」详解同步更新为已解决；保留一段"若再次出现"的修复备忘

### 2026-06-28 — 修复「新内容不上线」（真实根因：连错 Git 仓库）

- **现象**：121–140 案卷推送到 `main` 后，线上 `www.inferred.uk` 长期只到旧版本
- **真实根因**：Cloudflare Worker `inferred` 的「构建」连接的 Git 仓库是 **`sheephess9527/quiz-app`**，而所有内容都 push 到 **`sheephess9527/inferred.uk`**——两个仓库不一致，Cloudflare 一直在构建错误的仓库
- **解决**：站长在仪表板删除 quiz-app 连接、重新连接到 `inferred.uk`，触发构建后 121–140 一次性上线，档案馆数量恢复为 140
- **澄清**：部署命令本身一直正确（`pnpm dlx wrangler deploy`）；此前 README 误判为 `versions upload` 问题，已更正为以「Git 仓库连接」为首要排查项
- 沙箱网络策略禁止访问 `api.cloudflare.com`，仪表板改动均由站长执行

### 2026-06-28 — 案卷扩充（136–140）

- 新增案卷 **5 篇**（caseId 136–140）：仪器/机械物证批次
  - 136 星图差了一帧（天文台·星轨天然时钟 vs 篡改日志）
  - 137 没有上浮记录的潜水表（潜水电脑表深度曲线揭穿伪造溺亡）
  - 138 敲了十三下的钟（古董钟表店·拨钟伪造时间线，多敲一下露馅）
  - 139 没有人跑的那一棒（马拉松·计时芯片随号码布替跑）
  - 140 太轻的那只骨灰盒（殡仪馆·骨灰重量与植入物批号揭穿遗体调换）
- 每案 **3 道** frontmatter 选择题 + **5 题** `DeductionQuestions`；难度 3–4
- `pnpm check` 0 errors；`pnpm og:export` + `verify:og` 通过（140 案全配图）
- 案卷总数 **135 → 140**；一览表、批次记录、顶部规模数字、下一篇 `caseId`（141）同步

### 2026-06-28 — README 接手文档强化

- 面向「其他 AI / 其他账号首次接手」补全上下文：
  - 新增「🚀 快速接手」节（部署分支说明、上手三步、最常踩坑：caseId/3 题/中文角括号/禁加粗、域名现状表、待办清单、铁律）
  - 「域名跳转」扩写为「域名与部署现状」：规范域名 `www.inferred.uk`、tuilis 跳转、**裸域名 `inferred.uk` 522 根因与 Cloudflare 仪表板修复步骤**、搜索引擎 sitemap 提交地址
- 同步规模数字 **135**、下一篇 `caseId` 从 **136** 起

### 2026-06-24 — 案卷扩充（131–135）

- 新增案卷 **5 篇**（caseId 131–135）：停尸柜登记、码头铅封、校车刷卡、怀表链机械延时、药房批次调换
- 每案 3 道 `questions` + 5 题 `DeductionQuestions`；难度 4–5；约 40% `featured`（131/132/134）
- 案卷总数 **130 → 135**

### 2026-06-24 — 案卷 121–130 发布收尾

- 合并 `website-optimization-review` 分支：新增案卷 **121–130**（剧本杀馆 / 花市 / 律所 / 木屋 / 录音棚 / 博物馆 / 茶馆 / 拍卖鉴定 / 机场 / 养老院）
- 补跑 `pnpm og:export`：121–130 分享图与海报
- 修复 `the-clock-that-stopped-at-seven-forty-three` 残留 `**` 星号
- README：规模 **120 → 130**，案卷一览表补全 121–130，`caseId` 下一篇从 **131** 起

### 2026-06-22 — 线索全面质量审校（第二轮）

**删除低质量/重复文章**（共 8 篇，线索总数 92 → 84）：

| order | 文件 | 原因 |
|-------|------|------|
| 9 | `locked-room-basics.md` | 内容完全覆盖于 order 2，「隐藏通道型」已并入 |
| 31 | `hidden-passage-designs.md` | 与 order 19 高度重复 |
| 33 | `psychological-misdirection.md` | 全为单句列表，无实质内容 |
| 34 | `evidence-planting-methods.md` | 极度简化且与 order 42 重叠 |
| 35 | `narrator-unreliability.md` | 全库最短，无独立价值 |
| 36 | `fair-play-boundaries.md` | 重复 order 8 与 order 17 |
| 91 | `edge-suspect-minimal-set.md` | 用户请求删除 |
| 92 | `batch-technique-dedup.md` | 用户请求删除 |

**全面重写结构不完整的旧文章**（共 7 篇）：

| order | 文件 | 改动 |
|-------|------|------|
| 2 | `five-types-of-locked-room.md` | 合并 order 9「隐藏通道型」，改为标准四节结构，新增「五、怎么用」与结尾句 |
| 11 | `dying-message-tricks.md` | 从 7 条单行列表扩充为四节深度分析（指向/读法/真假遗言/公平线索），新增「五、怎么用」 |
| 12 | `daily-detail-inference.md` | 从 2 个无编号节扩充为四节，新增细节与谎言关系分析、气氛陷阱辨别节、「五、怎么用」 |
| 18 | `light-shadow-clues.md` | 从 3 个迷你节扩充为四节（霓虹/燃烧/舞台灯/光时间表），新增「五、怎么用」与结尾句 |
| 20 | `femme-fatale-or-herring.md` | 扩充为四节，新增物证优先原则节与「五、怎么用」 |
| 29 | `bridge-card-tricks.md` | 从 6 条单行列表扩充为四节（术语双关/时间证明/计分操控/临终线索），标题更新 |
| 32 | `false-alibi-techniques.md` | 从「八种制造方法」列表改写为读者视角「四个破绽方向」（时间可信度/证人可靠性/物理可能性/结构完整性），标题更新 |

**修复近期文章（order 79、81–90）可读性问题**：

- 核心问题：每句话有 4–7 处粗体标记，阅读时视线无法休息
- 修复方式：每条要点只保留最关键的 1 个粗体词，将说明性内容改为自然散句

---

### 2026-06-22 — 线索文章优化：清除混入英文、扩充短文

**清除混入英文词汇**（共 14 个文件，20 处替换）：

| 原词 | 替换为 | 涉及文件 |
|------|--------|----------|
| `alibi` | `不在场证明` | `woven-alibi-networks`、`pinning-the-evidence-board`、`ink-drying-clocks`、`pulley-chain-escapes`、`postmark-time-traps`、`from-classics-to-cases`、`splice-spectrum-lies`、`false-alibi-techniques` |
| `shortcut` | `捷径` | `expert-jargon-traps` |
| `briefly` | `短暂` | `auction-estate-identity` |
| `physically` | `亲自` | `auction-estate-identity` |
| `ticker` | `字幕条` | `splice-spectrum-lies` |
| `brochure` | `宣传册` | `tatami-arithmetic` |
| `noir` | `硬汉派`（光影篇）/ `黑色电影`（蛇蝎美人篇、硬汉派谎言篇） | `light-shadow-clues`、`femme-fatale-or-herring`、`hardboiled-lie-tells` |

**扩充内容严重不足的三篇线索文章**：

- **`mechanical-delay-tricks.md`**（order 28）：原为 5 条无结构列表（515 字节）→ 扩充为标准四节正文 + `五、怎么用` + 结尾金句（含冰块融化、定时灯、延迟录音、定时发送四类机制详解）
- **`word-play-mysteries.md`**（order 30）：原为 5 条无结构列表（697 字节）→ 扩充为双关语、倒读、首字母、谐音四节深度解析 + `五、怎么用` + 结尾金句
- **`modern-honkaku-trends.md`**（order 37）：原为 3 条单句列表（515 字节）→ 扩充为心理深度、社会议题、叙述实验三大趋势详析 + 不变底线节 + `五、怎么用` + 结尾金句

### 2026-06-22 — 线索扩充（073–092）

- 新增线索 **20 篇**（order 73–92）：折痕翻页、音程时钟、视差对准、碎屑方向、印泥湿度、层间电梯、棋钟读秒、雨量筒、镜面雾气、流通记录、边缘岗位、备用钥匙、手工账对日志、耗材撕标、班组胶带、现场热力图、改派单、持钥配偶、最小子集、批次去重
- 线索总数 **72 → 92**；README 线索一览表同步更新

### 2026-06-22 — 案卷扩充（111–120）

- 新增案卷 **10 篇**（caseId 111–120）：日常边缘角色批次，凶手为实习整理员、检票员、讲解员、早班伙计、复印员、电梯检修员、棋钟记录员、气象志愿者、外包保洁员、夜班上架员
- 每案 **5 道** frontmatter 选择题 + **5 题** `DeductionQuestions`；难度 4–5；约 30% `featured`
- 案卷总数 **110 → 120**；README 一览表与批次记录同步

### 2026-06-22 — 案卷扩充（106–110）

- 新增案卷 **5 篇**（caseId 106–110）：红鲱鱼证人批次，凶手均为日常边缘角色（夜班保洁、书记员、设备供应商、临时邮差、保险估价员）
- 每案 **5 道** frontmatter 选择题 + **5 题** `DeductionQuestions`；难度 4–5
- 案卷总数 **105 → 110**；README 一览表与批次记录同步

### 2026-06-22 — 回退中英文切换功能（完整）

- 已完整移除 `EN / 中` 语言切换按钮及全部相关改动，恢复至纯中文界面（对应 `0db07e9`）
- **回退文件**（共 28 个）：
  - `src/components/Header.astro`：移除 `lang-toggle` 按钮与 `.header-controls` 包裹层，恢复单独主题切换按钮
  - `src/layouts/BaseLayout.astro`：移除语言偏好初始化内联脚本
  - `src/styles/global.css`：移除 `.i18n-zh` / `.i18n-en` 工具类及 `[data-lang="en"]` 联动规则
  - `src/components/Footer.astro`、`CaseMeta.astro`：移除 i18n spans，恢复纯中文标签
  - `src/pages/index.astro`：恢复纯中文 Hero / 玩法说明 / 案件类型
  - `src/pages/cases/index.astro`、`archive.astro`、`clues/index.astro`、`clues/[slug].astro`、`cases/[slug].astro`：恢复纯中文页面标题与导航
  - `src/pages/404.astro`、`about.astro`：恢复纯中文页面
  - `src/components/CaseCard.astro`、`RelatedCases.astro`、`RevealAnswer.astro`、`DifficultyVote.astro`、`NewsletterBox.astro`、`UpdatePrompt.astro`、`HintSystem.astro`、`CaseSummary.astro`、`EvidenceList.astro`、`ShareBar.astro`、`DeductionQuestions.astro`、`ArchiveFilter.astro`、`CaseList.astro`：移除所有 i18n spans 与 `t()` 辅助函数
- 操作：先 `git revert` 合并提交，再 `git checkout 0db07e9 --` 补全首批残留文件，两步合计提交 `299893e` + `46570ba`

### 2026-06-22 — 中英文界面切换（已回退）

- **`EN / 中` 切换按钮**：Header 右上角（主题切换旁）新增语言切换按钮；点击后 `<html>` 增删 `data-lang="en"` 属性，触发全站 CSS 联动；偏好存入 `localStorage['inferred:lang']`，刷新自动恢复
- **首帧无闪烁**：`BaseLayout.astro` 新增内联初始化脚本（与主题初始化同级），在首次渲染前从 localStorage 读取语言偏好并应用到 `<html>`
- **全局 i18n 工具类**（`global.css`）：
  - `.i18n-zh`（默认显示）/ `.i18n-en`（默认隐藏）
  - `[data-lang="en"] .i18n-zh { display: none }` / `[data-lang="en"] .i18n-en { display: inline }`
- **已翻译区域**：
  - `Header.astro`：导航标签（案卷/Cases、线索/Clues、档案馆/Archive、关于/About）——EN 模式下原英文副标签升为主字号，中文降为小字副标签
  - `Footer.astro`：导航链接、口号（中英互换顺序）、版权声明
  - `CaseMeta.astro`：字段标签（案卷编号/Case、状态/Status、难度/Difficulty、类型/Type、推理时间/Est. Time、线索数量/Clues）；EN 模式下隐藏 `· 未解/已解` 等中文状态，保留英文主标（UNSOLVED/SOLVED/ACTIVE/CLOSED）
  - `src/pages/index.astro`：Hero 标题/副标题/按钮、快速入口卡片标签、介绍段落、精选案卷/玩法说明/案件类型三个分区的标题与描述
- **案卷正文不翻译**：MDX 侦探故事内容保持中文，语言切换仅影响 UI 框架层

### 2026-06-21 — 修复合并回退：恢复成绩海报 + 结案报告

- **回归根因**：Astro 6 安全合并（`6024389`）解决冲突时对 4 个文件误用 `--theirs`（取了 feature 分支旧版），静默覆盖了 main 主线上的较新实现：
  - `ShareBar.astro`：丢失 canvas 成绩条功能（`733b5f1` 起实现），已从 stash `c6ab30d` 恢复「canvas + 安全修复」合并版
  - `CaseSummary.astro`：退化为 Frankenstein 版——调用了未定义的 `esc()`、缺 `DeductionDetail` 接口与 `details` 字段，会在渲染答题详情时抛 `ReferenceError`；已恢复完整自洽版（含 `VALID_VERDICTS` 安全校验）
  - `README.md`：丢失 6 个章节（开发注意事项 + 5 条更新日志），已恢复
  - `astro.config.mjs`：经核对完整无损（sitemap serialize 逻辑齐全）
- **教训**：二进制/大文件冲突可用 `--theirs/--ours`，但**源码冲突必须逐块手动合并**，`--theirs` 会整文件覆盖、静默丢功能。Astro `<script>` 不做类型检查，`pnpm build` 通过 ≠ 运行时正常，回退不会报错。

### 2026-06-21 — 安全加固 + Astro 6 升级

- **Astro 5 → 6**（`astro@6.4.8`）+ **`@astrojs/cloudflare@13`**（修复多项 CVE）
  - `astro.config.mjs` 新增 `output: 'server'`（Astro 6 SSR 必填）
  - `wrangler.jsonc` 去除 `main` 字段（`@cloudflare/vite-plugin@1.42` 改由 adapter 自动注入）
  - `src/pages/cases/[slug].astro`、`clues/[slug].astro` 加 `export const prerender = true`（否则 SSR 模式忽略 `getStaticPaths`，详情页白屏）
- **HTTP 安全响应头**（`src/middleware.ts`）：CSP（`img-src 'self' data: blob:` 放行 canvas 海报）、`X-Frame-Options: DENY`、`X-Content-Type-Options`、`Referrer-Policy`、`Permissions-Policy`
- **XSS 修复**：`ShareBar.astro` / `CaseSummary.astro` 的 `innerHTML` 改为 `replaceChildren` + `textContent`；`verdict` 白名单校验

### 2026-06-21 — 分享海报叠加成绩

- **成绩海报**：`ShareBar` 点击「朋友圈」/「小红书」时，先读 `localStorage['inferred:reveal:deduction:/cases/{slug}']`（揭晓答案时写入）；若有判断题成绩（`evaluated > 0`），则用 Canvas 在原静态海报底部叠加渐变遮罩 + 成绩文字（"全部命中 · N 题全对" 或 "推断命中 X/N 题"）+ 邀请语，导出 `image/jpeg` data URL 替换原图；下载文件名改为 `inferred-score.jpg`
- **降级**：Canvas 失败或用户尚未揭晓时，沿用静态 `/share/cases/{slug}.jpg`
- **缓存**：`_scoredSrc` 变量缓存首次生成结果，同一页面内第二次点击无需重复绘制
- **纯客户端**：不需要服务端，无额外网络请求

### 2026-06-21 — 首页快速入口 + Prettier

- **首页三入口**：Hero 正下方新增 `<section class="quickstart">` 横排卡片组，三张卡片全由客户端 JS 驱动：
  - **继续推理**（accent 边框）：读取 localStorage `inferred:progress:/cases/{slug}` = `'reading'` 的记录，找到则显示标题并链接，否则隐藏（`hidden` 属性）
  - **今日推荐**：`Math.floor(Date.now() / 86400000) % caseIndex.length` 取每日固定推荐，刷新不换（同一天同一本）
  - **随机开案**（`<button>`）：点击跳转 `caseIndex` 中随机案卷
  - `caseIndex`（`slug` + `title` 数组）通过 `define:vars` 从服务端注入，无额外请求
- **Prettier 格式化**：新增 `.prettierrc`（`prettier-plugin-astro`）和 `.prettierignore`；`package.json` 加 `format` 脚本；对全部 `src/**` 已做一次统一格式化

### 2026-06-21 — SEO 收录强化

- **搜索引擎站点验证**：新增 `src/siteConfig.ts` 集中管理 Google / Bing / 百度验证码；`BaseLayout` 按需输出 `google-site-verification` / `msvalidate.01` / `baidu-site-verification` 三个 `<meta>`，字段留空则不输出。拿到验证码填入对应字段提交即可
- **sitemap 加权**：`astro.config.mjs` 为 `@astrojs/sitemap` 配置 `serialize`，按页面类型输出 `lastmod` / `changefreq` / `priority`：
  - 首页 1.0、列表/档案/线索目录页 0.9（daily）
  - 案卷详情：精选 `featured` 0.8、普通 0.7（monthly）
  - 线索详情 0.6、其余静态页 0.5
  - 案卷/线索 `lastmod` 取各自 frontmatter `publishedAt`（构建时用轻量正则读取，失败安全降级）
- **类型安全**：`changefreq` 使用 `@astrojs/sitemap` 重导出的 `ChangeFreqEnum` 枚举成员（非字符串字面量），`pnpm check` 0 error
- **实测**：构建后 `sitemap-0.xml` 仍含全部 177 条 URL，各条目带正确的 lastmod / changefreq / priority

> 收录操作：Google Search Console 添加网域 → DNS 加 TXT 验证 → 提交 `sitemap-index.xml` → 用「网址检查」对首页与精选案卷「请求编入索引」。Bing/百度同理，验证码填入 `src/siteConfig.ts`。

### 2026-06-21 — 交互优化与状态修复

- **`DetectiveNotes` 选项可见性**：每个选项前新增 12px 圆形 radio 指示器（空心→填充红 `#c05555`），选中项同时加粗边框、浅玫瑰色背景，揭晓后绿色/琥珀色反馈；彻底解决「看不出自己选了什么」问题
- **Astro 作用域 CSS 陷阱修复**：`<style>` 编译后选择器带 `[data-astro-cid-xxx]` 属性限定，`innerHTML` 注入的元素没有此属性，导致动态按钮样式静默失效；改为 `<style is:global>` 后所有 `deduction__` 样式正常应用（类名足够唯一，全局无冲突）
- **`CaseSummary` 逐题详情**：`DetectiveNotes` 揭晓时将每题 `{ q, selectedText, answerText, verdict }` 写入 `localStorage` 的 `details[]`；`CaseSummary` 读取后渲染 ✓/✗/— 列表，显示「你选：X」和「正确：Y」，让复盘一目了然
- **状态文案统一**：`[slug].astro` 页眉初始渲染改为中文「未解/已解」（原为英文），JS 同步函数与之对齐：`推理中 / 已结案 / 已解 / 未解` 四态均使用中文，全站状态标签一致
- **`CaseMeta` 无效代码移除**：`inferred:case-solved` 监听器中移除了针对 `[data-progress-badge]` 的更新逻辑（该选择器在案卷详情页不存在），消除静默无效操作

### 2026-06-21 — 推理判断交互化 + 案件总结

- **`DetectiveNotes` 重构**：自由文本笔记改为案卷专属选择题；揭晓后自动对比答案，显示「✓ 推断正确」/ 「✗ 推断有误」/ 「← 正确答案」badge，并在组件内显示得分横幅（perfect / good / low 三级）
- **`CaseSummary` 新增组件**：揭晓后 800ms 淡入，汇总「物证识别」与「推理判断」两项评分，按综合表现显示四级点评文案
- **`EvidenceList` 评分写入**：揭晓时记录 `{ marked, total, correct, evaluated }` 至 `localStorage`，供 `CaseSummary` 读取
- **content schema 扩展**：`src/content.config.ts` 新增可选字段 `questions`（含 `q` / `choices` / `answer`）
- **`[slug].astro` 注入机制**：`is:inline define:vars` 将 frontmatter `questions` 注入 `window.__inferredDeductionItems`，组件优先读取页面注入值，回退通用三题
- **全库 100 篇案卷**均已在 frontmatter 补写 3 道专属推理选择题（Q1 嫌疑人 / Q2 手法物证 / Q3 真相方向），选项使用案件内真实人名与物证，含迷惑性干扰项

### 2026-06-21 — 线索扩充（053–072）

- 新增线索 **20 篇**（order 53–72）：监控循环、邮戳时间、声响掩护、墨水干涸、冷热密室、钥匙仪式、地理痕迹、拍卖身份、滑轮动线、食温时钟、叙述省略、数字拼接、红鲱鱼审计、互锁 alibi、术语陷阱、物证板、揭晓前重读、误导层次、古典转化、连读去重
- 线索总数 **52 → 72**；README 线索一览表同步更新

### 2026-06-21 — 全站质量修复（001–100 统一标准）

- **001–055** 共 55 篇扩充：5–6 人物、4 段证词、红鲱鱼物证（与 056–100 同标准）
- 全库 100 篇去除 `**` 加粗（物证板不再显示星号）
- 档案馆进度筛选：未解 / 推理中 / 已结案 / 已解（读 `localStorage`）
- `ShareBar` 复制优先 `navigator.clipboard`，保留兼容回退
- 维护脚本：`strip-asterisks.mjs`、`audit-site.mjs`（审计应为 0 issue）

### 2026-06-21 — 案卷质量与状态显示

- **056–100 共 45 篇**内容扩充（`e648432`）：每篇 5–6 人物、4 段矛盾证词、红鲱鱼物证、去除全文 `**`
- 修复读者进度状态：`CaseMeta` / 详情页眉 / `CaseCard` 正确显示 **未解 → 推理中 → 已结案**
- `CaseMeta` 新增必填 `slug` prop，与 `localStorage` 键 `inferred:progress:/cases/{slug}` 对齐

### 2026-06-20 — 内容与文档

- 新增案卷 **091–100**（`6bcb3a4`）
- 三对近邻案卷差异化（`b023f7b`）：052/088、041/066、039/063
- 新增案卷 **071–090**（`f6ecfd9`）、**061–070**（`c2cad64`）、**056–060**（`89324a6`）
- README 重写：案卷规则、发布流程、完整目录、审计备忘（`2c33abb`）

### 2026-06-20 — 分享与资源

- 修复分享海报加载失败：`_routes.json` 通配符不匹配 `/share/cases/slug.jpg` 双段路径
- `ShareBar.astro`：海报 URL 改相对路径；增加加载失败降级
- 新增「复制图文」、分享海报（Logo + QR）、`generate-share-posters.mjs`
- PWA 图标替换为雷达眼 logo（`e3226da`）

### 2026-06-20 — UI / 构建

- Footer 精简（去除与 Header 重复的品牌块）
- About 页优化（移除重复 coda、调整字号）
- 清理构建期临时/孤儿组件：`ProgressDashboard`、`DetectiveDesk`、`DetectiveDeskToggle`、`TextToNote`、`lib/progress.ts`、`lib/notes.ts`
- 修复 `ShareBar.astro` 合并冲突残留与 script 语法损坏导致的构建失败

### 2026-06-19 — 早期扩展

- 案卷扩至 034+；线索 order 重排为 1–37，后增至 52
- 删除 3 篇重复线索；首页 featured 限制为 10 篇
- `CaseCard` 弹性高度；档案馆卡片对齐
- 移除微信分享全屏引导层
- 修复 `pnpm-workspace.yaml` 导致 Cloudflare monorepo 误判
- Cloudflare 部署命令改为 `pnpm dlx wrangler versions upload`
- About 页补充项目起源（为女儿糖糖而建）

---

## 路线图（v1 之后）

用户提交推理 · 推理评分 · 排行榜 · ~~每周邮件案卷~~（**已改为免费 RSS 订阅**，见上方「新案卷订阅」）· 会员高难案件 · PDF 导出 · 系列案件。

---

本项目所有人物与案件均属虚构，与任何真实事件无关。