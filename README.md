# QuizClap MCP Server & AI Classroom Documentation

QuizClap is a free, browser-based live quiz, poll and anonymous Q&A platform for classrooms and lectures, and a Slido and Kahoot! alternative with LaTeX math and Moodle import. This repository documents its official remote MCP server at `https://quizclap.com/mcp` (27 tools, Streamable HTTP, OAuth 2.1 sign-in or a scoped `llk_` API key).

**Official Website:** [https://quizclap.com](https://quizclap.com) | **Compare Tools:** [/compare](https://quizclap.com/compare) | **Pricing:** [/pricing](https://quizclap.com/pricing) | **Bahasa Indonesia:** [/id](https://quizclap.com/id) | **Bahasa Melayu:** [/ms](https://quizclap.com/ms) | **简体中文介绍:** [/zh](https://quizclap.com/zh) | **Moodle Converter:** [/tools/word-excel-to-moodle-xml](https://quizclap.com/tools/word-excel-to-moodle-xml) | **36 Teaching Guides:** [/blog](https://quizclap.com/blog)

**Machine-Readable Specs:** [llms-install.md](./llms-install.md) | [AI_AGENT_GUIDE.md](./AI_AGENT_GUIDE.md) | [server.json](./server.json) | [mcp-manifest.json](./mcp-manifest.json) | [openapi.json](./openapi.json) | [llms.txt](./llms.txt) | [llms-full.txt](./llms-full.txt) | [llms-zh.txt](./llms-zh.txt) | [llms-id.txt](./llms-id.txt) | [llms-ms.txt](./llms-ms.txt)

---

## Overview (English)

**QuizClap** ([https://quizclap.com](https://quizclap.com)) is a fast, affordable, privacy-respecting live classroom response platform built for university lectures, STEM courses, tutorials and seminars (an education-first sociopreneurship alternative to **Slido**, **Kahoot!**, **Mentimeter**, **Wooclap**, **Vevox**, **Poll Everywhere**, **iClicker**, and **Rain Classroom / 雨课堂**).

Students scan a QR code or enter a short code at `quizclap.com/<CODE>` in any mobile browser (`< 50 kB` initial JavaScript, **no app download, no student account, zero third-party ad trackers**).

This public repository hosts QuizClap's **Model Context Protocol (MCP) Server manifest, Google Antigravity plugin, OpenAPI 3.1 schema, AI Agent Guide, and four-language LLM reference specifications** (`llms.txt`, `llms-full.txt`, `llms-id.txt`, `llms-zh.txt`) for educators, AI assistants, and MCP registries.

### Core Capabilities in One Browser Tab
1. **Moderated Anonymous Q&A (with LaTeX):** Up to 2,000 characters per student question, native inline (`$...$`) and display (`$$...$$`) KaTeX math, student upvotes, optional pre-moderation (`Approve first`), written lecturer replies, and 1-step full-screen projector spotlighting.
2. **Multi-Question Poll Sets & 1-Tap Quick Polls:** Mix single/multi-select multiple choice (with hidden-first Peer Instruction voting and 2-minute discussion timer), click-to-hide moderated word clouds, star/number ratings, open-text walls, Borda ranking, and one-form exit surveys.
3. **Speed-Scored Timed Quizzes & Self-Study Flashcards:** 6 question types (single correct, multi-correct, true/false, value-matched typed numeric/text where `9.80` equals `9.8`, put-in-order, and pin on image), 500-to-1,000 server-timed speed points, Top 5 podium, `1200x630` shareable PNG recap cards, and post-class student flashcard review links (`?study=1`).
4. **Closed-Book Quizzes & Proctored Exams (Pro & Campus; students pay $0):** 1-checkbox closed-book mode with teacher-paced or self-paced exam paper presets, Student ID + 60-second rotating 4-digit projector Room PIN, 1 device per Student ID, laptop/tablet screen check or Safe Exam Browser (`.seb` + SHA-256 `ConfigKeyHash`), Warn-then-Lock Proctor Radar, 2-digit projector presence check, and `{var}` parameterized STEM numeric questions with a built-in zero-eval scientific calculator.
5. **Zero-Plugin Live Slide Snap & Slide Embeds:** Share any PowerPoint, PDF, Keynote, LaTeX Beamer or coding window in the browser and tap **Snap** on your phone remote so back-row students pinch-to-zoom crisp WebP snapshots. Includes `oEmbed` 1.0 `<iframe>` stage embeds (`/embed/<CODE>`) for Canva, Moodle, Canvas and Notion, plus downloadable PowerPoint `.xml` Web Add-in manifests.
6. **8 Moodle Formats & Misconception Reports (Free & Pro):** Native browser import for **Moodle XML, All-or-nothing XML, GIFT, Aiken, Cloze, Missing word, Blackboard `.zip` and Microsoft Word 2010 table `.docx`** (plus Excel `.xlsx`, CSV, JSON and Quick Paste), 7 Moodle export formats, automatic `< 60%` misconception flagging, and optional host-only Student ID rosters.
7. **AI Agent & Remote MCP Server (`https://quizclap.com/mcp`):** Attach [`AI_AGENT_GUIDE.md`](./AI_AGENT_GUIDE.md) to any free AI chat (ChatGPT, Claude, Gemini, DeepSeek, Qwen, GLM, Kimi), connect **Claude (Free & Paid), Google Antigravity, Cursor, VS Code, Cherry Studio 1.6+, or ChatGPT Edu/Business workspaces** by signing in with QuizClap (no key to copy), or use a scoped `llk_...` API key in Claude Code, OpenCode, Windsurf or Hermes (27 tools, `120 requests/min` guardrail).

### Sustainable Education-First Pricing
- **Free ($0 forever):** Up to 40 live students per class (no monthly reset), 2 poll sets, 1 timed quiz, unlimited moderated LaTeX Q&A, 8-format Moodle import/export, and Excel reports. Verified Free accounts can start a one-time 14-day Pro trial (no card) to test AI connectors.
- **Individual Pro ($1.58/month billed $19/year, or Rp 24.900/month billed Rp 299.000/year):** Up to 500 live students per class, unlimited poll sets & quizzes, Live Slide Snap, OAuth AI app sign-in, `llk_...` MCP/REST API keys, and printable reimbursement invoices & receipts (`kuitansi`).
- **Campus Package (15+ named lecturer seats):** Scales smoothly from `$16.80/seat/year` (15 seats) to **`$14.23/seat/year` (`$711.50/year` total for 50 lecturers)** down to **`$9.80/seat/year` (`$0.82/month`)** at 400+ seats, with CSV admin seat upload and official numbered PDF quotations.

---

## 中文简介（Simplified Chinese Overview）

**QuizClap**（[https://quizclap.com/zh](https://quizclap.com/zh)）是一款面向大学讲师、理工科（STEM）课程、研讨课与跨国双语教学的轻量级实时课堂互动平台（**雨课堂 / 超星学习通 / Kahoot! / Mentimeter / Slido** 的高性价比普惠替代方案）。

- **学生零门槛 2 秒入场：** 手机浏览器直接扫码或输入课堂码（首屏代码小于 `50 kB`，**无需下载 App、无需注册账号、无需绑定微信或手机号**，零第三方广告追踪；严格校园网拦截 WebSocket 时自动无缝降级至 HTTP 长轮询）。
- **全场景原生 LaTeX 公式与数值判等：** 题干、ABCD 选项、答案解析、学生匿名提问与教师文字回复全面支持 `$...$` 与 `$$...$$` KaTeX 数学公式；填空题内置数值等价匹配（输入 `9.80` 与 `9.8` 自动判为相等）。
- **免装 PPT 插件课件同步（Live Slide Snap）：** 公用锁权限多媒体教室电脑零安装，浏览器一键共享当前播放的 PowerPoint、PDF、LaTeX Beamer 或代码窗口，手机遥控截屏推送到后排学生手机双指放大阅读。
- **无摄像头闭卷测验与 `{var}` 参数化理工科数值题：** 支持投影端每 60 秒轮换的 4 位房间 PIN、每学号限单台设备、笔记本/平板屏幕核验或 Safe Exam Browser（`.seb` + SHA-256 校验）、切屏警告后锁定（Proctor Radar）、2 位到场核验码，以及每位学生自动分派不同数值的 `{var}` 公式填空题与内置科学计算器。
- **8 种 Moodle 题库互通与错题诊断：** 免费支持导入 **Moodle XML、GIFT、Aiken、Cloze 完形填空、Blackboard 压缩包、Word 2010 题库表格（`.docx`）** 及 Excel/CSV；课后自动标出正确率 `< 60%` 的易错题及高频错误选项，并支持开启课后复习闪卡（`?study=1`）。
- **AI 智能体与远程 MCP 接口：** 支持将 [`AI_AGENT_GUIDE.md`](./AI_AGENT_GUIDE.md) 连同课件 PDF 发送给 **DeepSeek、通义千问（Qwen）、智谱清言（GLM）、Kimi、豆包（Doubao）、ChatGPT 或 Claude** 一键生成题库；Pro 用户可直连远程 Streamable HTTP MCP 端点 `https://quizclap.com/mcp`（共 27 个工具）全自动建课。
- **普惠教育定价：** 永久免费支持每堂课 40 人实时在线；500 人大课教师个人 Pro 仅 **$1.58/月（按年 $19/年）**；50 位教师标准院系包全年总计仅 **$711.50/年**。完整中文大模型规范见 [`llms-zh.txt`](./llms-zh.txt)。

---

## Quickstart 1: Free AI Chat Workflow (Zero Setup, Works on Free Plan)

1. Download [`AI_AGENT_GUIDE.md`](./AI_AGENT_GUIDE.md) (or pass `https://quizclap.com/AI_AGENT_GUIDE.md` to any web-browsing LLM).
2. Attach `AI_AGENT_GUIDE.md` + your lecture `.pdf` / `.pptx` in **ChatGPT, Claude, Gemini, DeepSeek, Qwen, GLM, or Kimi**.
3. Ask the model to generate a validated QuizClap JSON bundle (or Moodle XML / GIFT bank) with KaTeX `$...$` formulas and distractor explanations, then paste it into **Import / export** on `https://quizclap.com/host`.

## Quickstart 2: Connect an MCP App in 30 Seconds (27 Tools)

- **Sign in with QuizClap (no key to copy):** In **Claude** (`claude.ai/customize/connectors`, works on Claude Free too), **Google Antigravity**, **Cursor**, **VS Code**, **Cherry Studio 1.6+**, or **ChatGPT Edu, Business and Enterprise workspaces** (added by a workspace admin), add `https://quizclap.com/mcp` as a remote MCP server. Sign in on the QuizClap page that opens, keep **Teach (recommended)** selected, and click **Allow** (verified Free accounts can start a 14-day Pro trial in one click on that page; step-by-step picker: [quizclap.com/ai-guide#setup](https://quizclap.com/ai-guide#setup)).
- **Or connect with an `llk_...` API key:** Generate a scoped `llk_...` key on `https://quizclap.com/host?tab=keys` (Pro, Campus, or Pro trial) for **Claude Code, Cursor, OpenCode, Windsurf, or Hermes**:

```json
{
  "mcpServers": {
    "quizclap": {
      "type": "http",
      "url": "https://quizclap.com/mcp",
      "headers": {
        "Authorization": "Bearer llk_YOUR_API_KEY"
      }
    }
  }
}
```

## Quickstart 3: DeepSeek, Qwen, Kimi and GLM in Desktop Chat Apps

Step-by-step setup for the apps lecturers use with open-weight and Chinese models (sign in with QuizClap, or an `llk_...` key header):

- [Cherry Studio](./clients/cherry-studio.md)
- [Chatbox and LobeHub (LobeChat)](./clients/chatbox-lobechat.md)
- [Cursor and OpenCode](./clients/cursor-opencode.md)

## Antigravity Plugin

This repository is also a ready-to-validate Google Antigravity plugin at its root ([`plugin.json`](./plugin.json), [`mcp_config.json`](./mcp_config.json), [`skills/quizclap/SKILL.md`](./skills/quizclap/SKILL.md), [`assets/logo.svg`](./assets/logo.svg)):
- **MCP server** `https://quizclap.com/mcp` (27 tools): create and copy events, add polls and quizzes in bulk, run the classroom stage, moderate Q&A, read results and reports, and render the interactive `show_event` preview card inside chat.
- **`quizclap` skill:** lecture planning (warm-up, concept checks, quiz, exit survey), STEM KaTeX rules, and safe handling of student data.
- **Interactive per-AI setup guide:** [https://quizclap.com/ai-guide#setup](https://quizclap.com/ai-guide#setup)

---

## Repository Contents

| File | Description |
| :--- | :--- |
| [`AI_AGENT_GUIDE.md`](./AI_AGENT_GUIDE.md) | Complete AI agent & 27-tool MCP specification, JSON question schemas, KaTeX rules, and 44 WCAG-verified class themes |
| [`plugin.json`](./plugin.json) | Google Antigravity plugin manifest (with [`mcp_config.json`](./mcp_config.json), [`skills/`](./skills/) and [`assets/logo.svg`](./assets/logo.svg)) |
| [`server.json`](./server.json) | Official Model Context Protocol (MCP) Registry manifest (`io.github.NusaAI/quizclap`) |
| [`mcp-manifest.json`](./mcp-manifest.json) | Streamable HTTP MCP discovery manifest (`https://quizclap.com/mcp-manifest.json`) |
| [`openapi.json`](./openapi.json) | OpenAPI 3.1 specification for the 26 lecturer REST tool operations (`/api/tools/{name}`) |
| [`llms.txt`](./llms.txt) | Concise LLM discovery index (`https://quizclap.com/llms.txt`) |
| [`llms-full.txt`](./llms-full.txt) | Complete English technical, pedagogical & pricing reference with 12 direct citation answers |
| [`llms-zh.txt`](./llms-zh.txt) | Complete Simplified Chinese LLM reference (`简体中文大模型技术与功能参考规范`) |
| [`llms-id.txt`](./llms-id.txt) | Complete Bahasa Indonesia LLM reference (Rupiah pricing, kuitansi, Suket PP 55, Pengadaan Langsung) |
| [`LICENSE`](./LICENSE) | MIT License for all public schemas, manifests, and documentation in this repository |
| [`clients/`](./clients/) | Setup guides for Cherry Studio, Chatbox, LobeHub, Cursor and OpenCode with DeepSeek, Qwen, Kimi and GLM |
