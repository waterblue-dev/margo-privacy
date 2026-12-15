# 侧问 (Margo) 隐私政策 / Privacy Policy

**生效日期 / Effective Date:** 2026-12-15  
**联系邮箱 / Contact:** Margo@digitstandard.com

---

## 中文版本

### 1. 概述
「侧问 (Margo)」是一款**纯本地优先（Local-First）**的浏览器扩展程序，用于在 Gemini、ChatGPT 和 Claude 网页端提供划词暂存提问、层叠卡片深挖与本地侧问历史管理。我们高度重视您的隐私，**不运营任何后端服务器，不收集、不存储、不传输、不出售您的任何个人数据或对话内容**。

### 2. 数据如何存储与处理
- **本地存储（`chrome.storage.local`）**：您的所有侧问问题、划选摘录、回答记录、界面设置、自定义快捷键以及您自行填写的 API Key，**仅保存在您本机浏览器本地存储中**。卸载扩展或手动删除记录后，数据将立即从本地移除。
- **网络请求去向**：
  - 当您在 **API Key 模式** 下主动点击「回答」或「测试连接」时，扩展仅将您当前的侧问提示词由本机浏览器直接发送至**您自行配置的官方或兼容 AI API 接口地址**（例如 OpenAI、Google Gemini API、Anthropic、DeepSeek 等）。
  - 当您在 **Gemini 网页免 Key 模式** 下主动点击「回答」时，扩展仅在 `https://gemini.google.com` 同源环境下使用您当前已登录的浏览器会话发起独立对话请求，不向任何第三方服务器转发您的 Cookie 或令牌。
- **零追踪与零分析**：本扩展不包含任何第三方统计分析（Analytics）、广告 SDK、崩溃上报或远程代码加载（Remote Code）。

### 3. 权限使用说明
- `storage` / `unlimitedStorage`：用于在本机持久保存您的侧问记录、设置偏好、快捷键配置与本地历史库，避免长对话归档超出默认配额导致数据丢失。
- `host_permissions`（`gemini.google.com`、`chatgpt.com`、`chat.openai.com`、`claude.ai`）：仅用于在受支持的 AI 对话页面注入侧问浮窗、侧边抽屉、恢复正文划词下划线，以及在您点击「融入主对话」时回填输入框。
- `host_permissions`（官方 AI API 域名）与 `optional_host_permissions`：仅用于用户主动发起 API Key 模式的本地直连流式请求。

### 4. 数据控制权
您随时可以在「侧问 · 本地历史库」中查看、检索、删除单条或全部历史记录，或以 Markdown / JSON 格式完整导出并自行保管。

### 5. 独立声明
「侧问 (Margo)」是一款独立开发的第三方浏览器扩展，与 Google (Gemini)、OpenAI (ChatGPT) 或 Anthropic (Claude) 无任何官方隶属或背书关系。如有隐私或使用问题，请联系：`Margo@digitstandard.com`。

---

## English Version

### 1. Overview
**Margo (侧问)** is a **100% local-first** browser extension designed to enhance reading and follow-up questioning on Gemini, ChatGPT, and Claude web interfaces. **We do not operate any backend servers, and we do not collect, transmit, track, or sell any of your personal data, API keys, or conversation content.**

### 2. Local Storage & Network Requests
- **Local-Only Storage (`chrome.storage.local`)**: All side-questions, highlighted excerpts, answers, preferences, custom shortcuts, and user-supplied API keys are stored **strictly locally in your browser**.
- **Direct Network Calls Only Upon User Action**:
  - In **API Key Mode**, requests are sent directly from your browser to the official or compatible AI API endpoint you configured (e.g., OpenAI, Google AI Studio, Anthropic, DeepSeek, or your chosen endpoint) solely when you click "Answer" or "Test Connection".
  - In **Gemini Web Session Mode** (optional on `gemini.google.com`), requests are made same-origin directly to `gemini.google.com` using your active browser session. No credentials, cookies, or tokens are ever sent to any third-party server.
- **No Analytics / No Remote Code**: This extension contains zero telemetry, zero ads, and zero remotely hosted code.

### 3. Permissions Justification
- `storage` & `unlimitedStorage`: Persists your local Margo notes, history archive, and settings locally without hitting small quota limits.
- `host_permissions` (AI chat domains): Injects the Margo UI, restores highlights, extracts selected context upon user request, and inserts merged summaries into the main input box when requested.
- `host_permissions` (official AI API domains) & `optional_host_permissions`: Enables direct browser-to-API streaming requests when using API Key Mode.

### 4. Contact & Disclaimer
Margo (侧问) is an independent third-party tool and is not affiliated with, endorsed by, or sponsored by Google, OpenAI, or Anthropic. For any privacy inquiries, contact `Margo@digitstandard.com`.
