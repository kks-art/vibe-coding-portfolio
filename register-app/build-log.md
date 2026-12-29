# register-app Build Log

- **项目目录**：`C:\Users\Lenovo\register`（由 `C:\Users\Lenovo\todo-app` 迁移）
- **源码仓库**：<https://github.com/kks-art/register>（私有）
- **源码分支**：`feat/accounting-auth-skeleton`
- **日期**：2026-12-24（初版）；2026-12-29 补充线上部署与验收
- **技术栈**：Next.js 16.5.3（App Router，Cache Components + Partial Prefetching）+ React 19.3.1 + TypeScript + Tailwind CSS 4.3.3
- **环境**：Node v20.19.4 / npm 10.8.2
- **原始 PRD**：[PRD.md](./PRD.md)

## 需求（原始提示）

> 参考这份 prd 把 Next.js 骨架 + 邮箱密码登录 + 第一次提交 做出来

完整功能、边界和验收标准见 [PRD.md](./PRD.md)。

## 构建过程

### 1. 项目骨架与邮箱密码登录

- 把原待办示例替换为记账本骨架：`/login` 登录/注册、`/` 主页、`/stats` 统计页，中文界面并适配手机浏览器。
- 未登录访问 `/`、`/stats` 时，`proxy.ts` 做 Cookie 存在性乐观检查并跳转 `/login`；页面、Server Action 和数据查询里再通过 `requireUser()` 做真正的会话校验。
- 用 Node 内置能力实现认证，不引入新依赖：
  - 密码使用 `scrypt` + 随机盐哈希，不保存明文；
  - 会话使用 `HttpOnly`、`SameSite=Lax` Cookie，有效期 30 天；
  - 会话 token 只把 SHA-256 哈希写入本地数据文件，退出时同时删除服务端会话与 Cookie。
- 本地数据通过 JSON 文件保存，`data/` 已加入 `.gitignore`，不会提交到 Git。
- 提交：`11c23a1 feat: 搭建记账本骨架并实现邮箱密码登录`。

### 2. 记录数据层与校验

- 抽出统一数据目录配置 `lib/data-dir.ts`，支持 `ACCOUNTING_DATA_DIR`（兼容 `AUTH_DATA_DIR`）。
- 金额改为整数「分」保存，避免浮点误差；校验规则：
  - 必填、必须是数字、必须大于 0、最多 2 位小数、上限 99,999,999.99 元；
  - 拒绝空值、`0`、负数、文字和超过 2 位小数的输入。
- 日期使用本地 `datetime-local` 格式并校验真实日期，备注选填且限制 200 个字符。
- 固定分类：餐饮、交通、购物、娱乐、工资、其他。
- `lib/record-store.ts` 按 `userId` 过滤记录，写入时用进程内队列串行化，并通过临时文件 + rename 原子写入。
- 提交：`660344b feat: 添加记账数据层与金额日期校验`。

### 3. 记一笔与记录列表

- 主页接入真实数据：本月概览卡片、记一笔表单、记录列表。
- 记一笔表单包含类型（支出/收入）、金额、分类、日期时间、备注；保存成功后表单重置，并立即刷新列表和统计。
- 记录列表按日期倒序（同时间按创建时间倒序）；支持按月份、类型、分类筛选，以及按备注关键词搜索。
- 修复了表单成功后再次校验失败时输入被清空的问题，详见根目录 [`ai-bugs.md`](../ai-bugs.md)。
- 提交：`3554d95 feat: 实现记一笔与记录列表筛选搜索`。

### 4. 本月统计页

- 统计页接入当前用户记录，展示本月总收入、本月总支出、本月结余。
- 本月支出按固定分类汇总，用 CSS `conic-gradient` 绘制环形占比图，并展示图例、金额和百分比。
- 没有支出记录时展示空状态提示。
- 提交：`74770d5 feat: 添加本月统计与支出分类占比图`。

### 5. 文档与 GitHub 分步推送

- 更新 `README.md`，记录功能、页面、数据存储和本地运行说明。
- 提交：`b33b0af docs: 更新记账功能与数据存储说明`。
- 创建 GitHub 私有仓库 `kks-art/register`，设置远程 `origin`，按功能分步推送至分支 `feat/accounting-auth-skeleton`。
- 当前环境直连 `github.com` 超时/重置，推送时临时使用 `git -c http.curloptResolve=...` 与 `gh auth git-credential`，未写入长期配置；每次推送后都核对本地与远程 SHA 一致。
- 项目整体从 `C:\Users\Lenovo\todo-app` 迁移到 `C:\Users\Lenovo\register`。

## 验证

- `npx tsc --noEmit`：通过。
- `npm run lint`：通过。
- `npm run build`：通过；`/`、`/login`、`/stats` 均为 Partial Prerender，Proxy 正常生成。
- 在 Chrome 中实测（桌面及 390×844 手机视口）：
  - 未登录访问 `/`、`/stats` 自动跳转 `/login`；
  - 注册后自动登录，刷新保持登录，退出后服务端会话和 Cookie 失效；
  - 非法邮箱、短密码、两次密码不一致、重复邮箱、错误密码均有提示；
  - 验收数据：餐饮 20、交通 10、餐饮 30、工资 1000 → 列表 4 条按日期倒序；
  - 统计页：收入 1000、支出 60、结余 940；餐饮 83.3%、交通 16.7%；
  - 月份/类型/分类筛选和备注搜索正常，刷新后数据保留；
  - 账号 B 看不到账号 A 的记录，统计为 0；
  - 金额输入空值、`0`、`-5`、`abc` 被拒绝且不写入记录；
  - 390px 手机视口无横向溢出。
- 说明：浏览器端到端流程在 `npm run dev` 下验证；`npm run build` 通过，未单独用 `npm run start` 做浏览器实测。

## 线上部署与验收

### 从本地 JSON 迁移到托管数据库

- 不再使用本地磁盘 JSON 存储，改用腾讯云 CloudBase PostgreSQL 17.11（上海，环境 `distinct-swan-d7gad7bwp9f1fb496`）。
- 在 `public` schema 建表：`users`、`sessions`、`records`；服务端通过 CloudBase HTTPS REST API（PostgREST 风格）和 `CLOUDBASE_API_KEY` 读写，避免容器只读磁盘问题。
- 本地 2 个真实账号和 3 条记录已迁移进库，测试账号已清理。
- 提交：`63c3308 feat: 将存储迁移到 CloudBase PostgreSQL`。

### 云托管部署

- 因没有 Vercel 账号，最终选择部署到腾讯云 CloudBase 云托管（容器型服务 `register-app`）。
- Next.js 开启 `output: "standalone"`，新增多阶段 `Dockerfile`（Node 22 Alpine，`HOSTNAME=0.0.0.0`、`PORT=3000`）和 `.dockerignore`；运行时的 `CLOUDBASE_ENV_ID`、`CLOUDBASE_API_KEY` 配置在 CloudBase 服务环境中，不写入镜像或 Git。
- 环境首次部署前需调用 `tcbr.InitializeCloudRunResource` 初始化云托管资源；后续用 `tcb cloudrun deploy` 上传源码，由云端构建镜像并发布。
- 修复容器 UTC 时区导致默认时间慢 8 小时的问题：默认日期和月份按 `Asia/Shanghai` 计算，可用 `APP_TIME_ZONE` 覆盖。
- 提交：`9952c84 feat: 添加 CloudBase 云托管部署配置`。

### 线上地址与验收

- 线上地址：<https://register-app-372146-10-1437158917.sh.run.tcloudbase.com>
- 结构检查：`/login` 返回 200；未登录访问 `/`、`/stats` 返回 307 并跳转 `/login`。
- 线上注册成功后能进入主页并写入记录；数据实际落入 CloudBase PostgreSQL，本地 `data/` 文件不再被读写。
- 线上默认日期时间按上海时区显示；测试账号已清理，数据库保留 2 个真实账号和 3 条记录。
- 安全注意：首次云构建上传包曾包含 `.env.local`（位于账号私有构建空间，最终镜像被 `.dockerignore` 排除）；后续部署改为只上传不含 `.env*`、`data/` 的干净源码临时目录。建议上线后轮换一次 CloudBase API Key。

## 变更文件

| 文件 | 说明 |
| --- | --- |
| `app/login/*`、`app/actions/auth.ts`、`lib/auth*.ts`、`proxy.ts` | 登录/注册、会话与路由保护 |
| `lib/record-validation.ts`、`lib/record-types.ts`、`lib/record-store.ts`、`lib/record-stats.ts`、`lib/data-dir.ts` | 记录校验、存储与统计计算 |
| `app/actions/records.ts`、`app/components/record-form.tsx`、`app/components/summary-card.tsx` | 记一笔 Server Action、表单与概览卡片 |
| `app/page.tsx`、`app/stats/page.tsx` | 主页与统计页 |
| `lib/cloudbase-rest.ts` | CloudBase PostgreSQL REST API 访问层 |
| `Dockerfile`、`.dockerignore`、`cloudbaserc.json`、`next.config.ts` | CloudBase 云托管构建与部署配置 |
| `lib/record-validation.ts` | 金额/日期校验与上海时区处理 |
| `README.md` | 功能、存储与运行说明 |
| `data/` | 迁移前的本地历史数据（已忽略，不提交） |

## 运行方式

```bash
cd C:\Users\Lenovo\register
npm run dev
```

打开 <http://localhost:3000> 即可。

线上版本运行在 CloudBase 云托管，数据存放在 CloudBase PostgreSQL；本地运行前需在 `.env.local` 配置 `CLOUDBASE_ENV_ID` 与 `CLOUDBASE_API_KEY`。

## 线上部署与验收（2026-12-29）

- 平台：腾讯云 CloudBase 云托管（服务 `register-app`），地址：https://register-app-372146-10-1437158917.sh.run.tcloudbase.com
- 数据：CloudBase PostgreSQL（users / sessions / records）
- 环境变量：CLOUDBASE_ENV_ID、CLOUDBASE_API_KEY 配置在云托管，未入 Git
- 线上验证（桌面 + 手机浏览器）：
  - 注册/登录正常，未登录访问 /、/stats 自动跳 /login
  - 记 4 笔（餐饮 20、交通 10、餐饮 30、工资 1000）→ 列表倒序 4 条
  - 统计页：收入 1000、支出 60、结余 940；餐饮 83.3%、交通 16.7%
  - 账号 B 看不到账号 A 的记录
  - 暂未发现漏洞缺陷
