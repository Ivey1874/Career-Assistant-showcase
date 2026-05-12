# 衍申 Yanshen · 求职陪伴 AI 工具

> 给求职者用的 Chrome 扩展 + Web 工作台，覆盖岗位采集、智能填表、投递追踪、面经复盘。

[![Website](https://img.shields.io/badge/Website-getyanshen.com-7FA587?style=flat-square)](https://getyanshen.com)
[![Chrome Extension](https://img.shields.io/badge/Chrome%20Extension-Under%20Review-yellow?style=flat-square)](#)

本仓库仅作工程实现展示，源代码闭源。

---

## 目录

- 一、功能概览
- 二、系统架构
- 三、数据模型
- 四、AI 服务
- 五、代码组织
- 六、工程实现要点
- 七、安全设计
- 八、关于本项目

---

## 一、功能概览

| 端 | 功能 | 实现要点 |
|---|---|---|
| 扩展 | 一键标记岗位 | content script 抓取页面文本，background 调用 AI 富化 |
| 扩展 | 单字段辅助填表 | content script 检测表单字段，调用 AI 生成候选 |
| 扩展 | 批量辅助填表 | 一次 AI 调用返回多字段建议 |
| 扩展 | 同步到 Web | postMessage 桥接到 Web `/sync` 页 |
| Web | 投递进度表 | 9 档状态、自定义添加、Excel / JSON 导入导出 |
| Web | 投递总览卡片 | 综合已标记岗位生成下一步建议（文本形式） |
| Web | 日历日程 | 面试日程管理、备考资源 |
| Web | 面经记录 | 面经文本输入 + AI STAR 总结 |
| Web | 简历管理 | 上传、解析为结构化 JSON、多维评估 |

投递状态：未投递 / 已投递 / 已测评 / 一面 / 二面 / 三面 / HR 面 / 谈薪 / Offer。

---

## 二、系统架构

```
┌─────────────┐  postMessage  ┌─────────────┐
│ Chrome 扩展 │ ────────────▶ │  Web 工作台 │
└──────┬──────┘               └──────┬──────┘
       │                             │
       │      ┌───────────────┐      │
       ├─────▶│ Supabase DB   │◀─────┤    业务数据通道
       │      │   (+ RLS)     │      │
       │      └───────────────┘      │
       │                             │
       │      ┌───────────────┐      │
       └─────▶│ Edge Function │◀─────┘    AI 调用通道
              │   ai-proxy    │
              └───────┬───────┘
                      │
                      ▼
                ┌──────────┐
                │  OpenAI  │
                └──────────┘
```

业务数据通道与 AI 调用通道分离：业务数据走 Supabase 直连，AI 调用统一通过 Edge Function 网关转发至 OpenAI。OpenAI API Key 仅存放在 Edge Function Secrets，客户端不持有。

### 技术栈

- **Web 前端**：Next.js 16（App Router）+ React 19 + Tailwind CSS v4
- **Chrome 扩展**：Manifest V3 + Vite 多入口 + React + TypeScript
- **后端**：Supabase（PostgreSQL + Auth + Storage + Edge Functions）
- **AI**：Edge Function（Deno）中转 OpenAI API
- **部署**：Vercel + Chrome Web Store + Supabase
- **域名 / 邮件**：Cloudflare DNS + Cloudflare Email Routing + Resend SMTP

---

## 三、数据模型

7 张表，全部启用 Row-Level Security 按 `auth.uid()` 隔离用户数据。

| 表 | 用途 | 关键字段 |
|---|---|---|
| `profiles` | 用户档案（auth.users 触发器自动创建） | id, display_name, avatar_url |
| `jobs` | 岗位卡 | source_id, status, company_name, role_name, page_text, AI 富化字段 |
| `calendar_events` | 面试日程 | event_date, start_time, link, suggestions, todos |
| `interview_logs` | 面经记录 | content, ai_summary, status, stage |
| `resumes` | 简历文件 + 解析结果 | file_path, parsed_json |
| `resume_analyses` | 简历多维评估 | completeness_score, competitiveness_score, skill_match_score |
| `analytics_events` | 用户行为埋点 | event, meta |

`jobs` 表上有 `(user_id, source_id)` 唯一索引，支持插件多次同步的幂等 upsert。`handle_new_user` 触发器配置 `SET search_path = public`，避免 SECURITY DEFINER 函数下的 schema 查找问题。

---

## 四、AI 服务

`ai-proxy` Edge Function 单入口、按 action 字段路由，目前共 9 个 action：

| Action | 调用端 | 输入 | 输出 |
|---|---|---|---|
| `enrich_job` | 扩展 | JD 原文、URL、标题 | 公司、岗位、地点、关键词等结构化字段 |
| `resume_parse` | Web | 简历文本 | 结构化 ResumeJson |
| `resume_analyze` | Web | ResumeJson | 完整度 / 竞争力 / 技能匹配三维分 |
| `resume_recommend` | Web | ResumeJson | 推荐方向建议 |
| `interview_summarize` | Web | 面经原文、公司、岗位、阶段 | STAR 结构化总结 |
| `assist_field` | 扩展 | 单字段上下文 + ResumeJson | 候选填写建议（含原文引文） |
| `assist_bulk_fill` | 扩展 | 多字段 + ResumeJson + 页面 URL | 多字段建议 |
| `jobs_overview` | Web | 已标记岗位列表 | 综合建议（约 300-350 字结构化文本） |
| `resume_job_dual` | Web | 简历分析 + 岗位 JD | 双向匹配建议 |

### Prompt 设计要点

- **引文校验**：`assist_field` / `assist_bulk_fill` 的 AI 输出必须附带 `sourceExcerpt` 字段，声明该建议引自简历哪段；后端做子串校验，未在简历原文中找到的输出会被丢弃。该约束用于约束模型不生成简历中不存在的内容。
- **保留原文**：`interview_summarize` 的 prompt 要求保留用户原话，仅做结构化重组，不允许模型对内容进行二次润色。
- **结构化输出**：`jobs_overview` 输出固定为两段（约 100-130 字观察 + 3-4 条具体建议），总长约 300-350 字。
- **调用节流**：投递总览卡片在前端有缓存层（key `yanshen_jobs_overview_v1`，TTL 1 小时），仅当 `jobs.length - cached.jobsCount >= 3` 时才触发重新生成，控制 token 消耗。

---

## 五、代码组织

```
career-assistant/
├── src/                                # Chrome 扩展
│   ├── background.ts                   # Service Worker
│   ├── content/assist.ts               # 表单字段检测
│   ├── sidepanel/ui/App.tsx            # 侧边栏 UI
│   ├── shared/
│   │   ├── ai.ts                       # AI 调用客户端
│   │   ├── storage.ts                  # chrome.storage 封装
│   │   └── types.ts                    # 共享类型
│   └── export/                         # PDF / Excel 导出
├── web/
│   ├── src/app/
│   │   ├── (app)/                      # 登录后工作区（auth guard）
│   │   │   ├── progress/page.tsx
│   │   │   ├── calendar/page.tsx
│   │   │   └── interview-log/page.tsx
│   │   ├── sync/page.tsx               # 插件 → Web 同步桥
│   │   └── legal/                      # 用户协议 / 隐私政策
│   ├── components/                     # UI 组件
│   └── lib/
│       ├── supabase.ts                 # Supabase 客户端
│       ├── store.tsx                   # Context + useReducer
│       └── api.ts                      # 查询封装
├── supabase/
│   ├── migrations/00_initial_schema.sql
│   └── functions/ai-proxy/index.ts     # AI 网关
└── public/manifest.json
```

设计要点：

- 扩展三层分离：background（调度）、content（页面交互）、sidepanel（UI）
- `src/shared/types.ts` 中的核心类型同时被扩展和 Web 端引用，保证两端数据契约一致
- Web 端状态管理用 React Context + useReducer，未引入 Redux
- 数据库迁移使用单文件幂等 SQL，可重复执行

---

## 六、工程实现要点

记录开发过程中处理过的几个具体问题。

### 6.1 postMessage 时序

扩展触发同步时打开 Web `/sync` 页并立即 postMessage，但页面 React 组件尚未挂载，消息会丢失。

处理方式：

- 监听 `chrome.tabs.onUpdated`，等 `status === 'complete'` 后再发送
- 注入端配 10 次轮询重试兜底（每 300ms 一次）
- `/sync` 用 `useRef` 标记首次有效消息已处理，丢弃后续重试副本，避免重复写入触发唯一索引冲突

### 6.2 supabase-js Navigator Lock 竞争

`/sync` 使用扩展传来的 token 调 `setSession` 时，AppProvider 也在调 `getSession`，两边抢同一把 Navigator Lock，报错 `Lock "auth-token" was released because another request stole it`。

处理方式：对 `setSession` 做 4 次退避重试，仅对 "stole" 类错误重试，间隔 250 / 500 / 750ms 递增。

### 6.3 慢网下 UPDATE 挂死

跨境慢网下 `supabase.from('jobs').update(...)` 偶尔会一直 pending，spinner 转 30s+ 无错误反馈。

处理方式：

- 每个 UPDATE 用 `Promise.race` 套 8 秒超时
- 对 `update_timeout` / `Lock stole` / `fetch failed` 等可恢复错误重试 3 次
- 最终失败抛出 `update_timeout`，至少给用户可见反馈

### 6.4 空行同步覆盖

早期同步逻辑遇到已存在的 source_id 直接跳过，但用户上次同步失败留下的空行也会被跳过，永远没机会被 AI 重新富化。

处理方式：将同步拆分为 toInsert（新 source_id）与 toUpdate（已存在 source_id）。对已存在行执行 update，但只更新 AI 富化字段（url、title、page_text、captured_at、AI 抽取结果），用户手动编辑的 status / notes / applied_at 不动。

### 6.5 loadUserData 阻塞跳转

`/sync` 完成同步后 `await loadUserData()` 再 `router.push('/progress')`，但 loadUserData 在慢网下偶尔会挂住，导致页面停留在"同步完成"不跳转。

处理方式：将 loadUserData 改为 fire-and-forget，跳转使用 setTimeout 强制触发：

```ts
loadUserData().catch(err => console.warn("loadUserData failed:", err));
setTimeout(() => router.push("/progress"), 500);
```

---

## 七、安全设计

| 风险 | 处理方式 |
|---|---|
| OpenAI Key 泄露 | Key 仅存在 Edge Function Secrets，客户端不持有 |
| 跨域 postMessage 注入 | `event.origin` 同源校验 + 同源 executeScript 注入 |
| 用户数据越权访问 | 所有表启用 RLS，按 `auth.uid()` 行级隔离 |
| JWT 过期 | 扩展端存 refresh_token，supabase-js 自动刷新 |
| 简历 PII 泄露 | 简历存 Supabase Storage 私有 bucket，下载需 signed URL |
| 认证邮件可信度 | Cloudflare Email Routing + Resend SMTP，配 DKIM / SPF / DMARC |
| 重复同步 | `useRef` 单次处理 + `(user_id, source_id)` 唯一索引 |

---

## 八、关于本项目

- 作者：汪煜炜
- 开发模式：以 Claude Code 为主要编程协作工具完成全栈开发
- 状态：Web 端已上线 [getyanshen.com](https://getyanshen.com)；Chrome 扩展提交 Web Store 审核中
- 代码可见性：本仓库仅作架构展示，源代码闭源
- 联系：ivyw1874@163.com

如需查看具体模块实现，可邮件预约沟通。
