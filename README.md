# QuizClap MCP Server & AI Classroom Documentation

QuizClap is a free, browser-based live quiz, poll and anonymous Q&A platform for university lectures, STEM courses, seminars, workshops and training sessions, and a Slido and Kahoot! alternative with LaTeX math and Moodle import. This repository documents its official remote MCP server at `https://quizclap.com/mcp` (26 tools, Streamable HTTP, OAuth 2.1 sign-in or a scoped `llk_` API key).

**Official Website:** [https://quizclap.com](https://quizclap.com) | **Compare Tools:** [/compare](https://quizclap.com/compare) | **Pricing:** [/pricing](https://quizclap.com/pricing) | **Bahasa Indonesia:** [/id](https://quizclap.com/id) | **Bahasa Melayu:** [/ms](https://quizclap.com/ms) | **简体中文介绍:** [/zh](https://quizclap.com/zh) | **Moodle Converter:** [/tools/word-excel-to-moodle-xml](https://quizclap.com/tools/word-excel-to-moodle-xml) | **37 Teaching Guides:** [/blog](https://quizclap.com/blog)

**Machine-Readable Specs:** [llms-install.md](./llms-install.md) | [AI_AGENT_GUIDE.md](./AI_AGENT_GUIDE.md) | [server.json](./server.json) | [mcp-manifest.json](./mcp-manifest.json) | [openapi.json](./openapi.json) | [llms.txt](./llms.txt) | [llms-full.txt](./llms-full.txt) | [llms-zh.txt](./llms-zh.txt) | [llms-id.txt](./llms-id.txt) | [llms-ms.txt](./llms-ms.txt)

> **Plans and prices:** QuizClap Free is $0 forever, with no credit card. Paid plan prices change with launch offers and currency, so this repository does not copy them: the current Individual Pro and Campus prices are always at [https://quizclap.com/pricing](https://quizclap.com/pricing).

---

## Overview (English)

**QuizClap** ([https://quizclap.com](https://quizclap.com)) is a fast, affordable, privacy-respecting live audience response platform. **Built first for university lectures and STEM teaching, and works the same way for seminars, workshops, training sessions, and academic or professional conferences.** It is an education-first sociopreneurship alternative to **Slido**, **Kahoot!**, **Mentimeter**, **Wooclap**, **Vevox**, **Poll Everywhere**, **iClicker**, and **Rain Classroom / 雨课堂**.

Students and participants scan a QR code or enter a short code at `quizclap.com/<CODE>` in any mobile browser (`< 50 kB` initial JavaScript, **no app download, no student account, zero third-party ad trackers**).

This public repository hosts QuizClap's **Model Context Protocol (MCP) Server manifest, Google Antigravity plugin, OpenAPI 3.1 schema, AI Agent Guide, and four-language LLM reference specifications** (`llms.txt`, `llms-full.txt`, `llms-id.txt`, `llms-ms.txt`, `llms-zh.txt`) for educators, AI assistants, and MCP registries.

### Core Capabilities in One Browser Tab
1. **Moderated Anonymous Q&A (with LaTeX):** Up to 2,000 characters per student question, native inline (`$...$`) and display (`$$...$$`) KaTeX math, student upvotes, optional pre-moderation (`Approve first`), written lecturer replies, and 1-step full-screen projector spotlighting.
2. **Multi-Question Poll Sets & 1-Tap Quick Polls:** Mix single/multi-select multiple choice (with hidden-first Peer Instruction voting and 2-minute discussion timer), click-to-hide moderated word clouds, star/number ratings, open-text walls, Borda ranking, and one-form exit surveys.
3. **Speed-Scored Timed Quizzes & Self-Study Flashcards:** 6 question types (single correct, multi-correct, true/false, value-matched typed numeric/text where `9.80` equals `9.8`, put-in-order, and pin on image), question passages up to 1,500 characters (options up to 300, explanations up to 1,000) that scroll on phones and sit beside the answer choices on the projector, 500-to-1,000 server-timed speed points, Top 5 podium, `1200x630` shareable PNG recap cards, and post-class student flashcard review links (`?study=1`).
4. **Closed-Book Quizzes & Proctored Exams (Pro & Campus; students pay $0):** 1-checkbox closed-book mode with teacher-paced or self-paced exam paper presets, Student ID + 60-second rotating 4-digit projector Room PIN, 1 device per Student ID, laptop/tablet screen check or Safe Exam Browser (`.seb` + SHA-256 `ConfigKeyHash`), Warn-then-Lock Proctor Radar, 2-digit projector presence check, `{var}` parameterized STEM numeric questions with a built-in zero-eval scientific calculator, per-question academic Marks (0 to 100 in 0.25 steps; 0 = ungraded practice) carried into Moodle XML `<defaultgrade>` and CSV/Excel gradebooks, anonymous Q&A closed for the whole closed-book session, and a frost curtain over an unfocused exam window, with no camera and no install.
5. **Zero-Plugin Live Slide Snap (Pro & Campus) & Slide Embeds:** Share any PowerPoint, PDF, Keynote, LaTeX Beamer or coding window in the browser and tap **Snap** on your phone remote so back-row students pinch-to-zoom crisp WebP snapshots. Every event also gets `oEmbed` 1.0 `<iframe>` stage embeds (`/embed/<CODE>`) for Canva, Moodle, Canvas and Notion, plus a per-event PowerPoint Web Add-in (`.xml`). Full list in [Slides, Webinars and Broadcast](#slides-webinars-and-broadcast).
6. **8 Moodle Formats, Universal Imports & Misconception Reports (Free & Pro):** Native browser import for **Moodle XML, All-or-nothing XML, GIFT, Aiken, Cloze, Missing word, Blackboard `.zip` and Microsoft Word 2010 table `.docx`**, plus **Google Forms / Sheets exports (`.xlsx`, `.tsv`, `.csv`) and Canvas QTI 1.2**, Kahoot, Quizizz / Wayground, Blooket, Gimkit, Socrative, Poll Everywhere, Wooclap and AhaSlides spreadsheet templates, Excel `.xlsx`, CSV, JSON and Quick Paste; 7 Moodle export formats, automatic `< 60%` misconception flagging, and optional host-only Student ID rosters.
7. **AI Agent & Remote MCP Server (`https://quizclap.com/mcp`):** Attach [`AI_AGENT_GUIDE.md`](./AI_AGENT_GUIDE.md) to any free AI chat (ChatGPT, Claude, Gemini, DeepSeek, Qwen, GLM, Kimi), connect **Claude (Free & Paid), Google Antigravity, Cursor, VS Code, Cherry Studio 1.6+, or ChatGPT Edu/Business workspaces** by signing in with QuizClap (no key to copy), or use a scoped `llk_...` API key in Claude Code, OpenCode, Windsurf or Hermes (26 tools, `120 requests/min` guardrail).
8. **Smart Pocket Slides (projector-less decks):** Upload a lecture PDF or slide images (up to 20 slides per event on Free with 7-day idle retention, 100 on Pro & Campus with 28-day idle retention; student phones download 0 bytes of `pdf.js`). Presenter Large-slide and full-screen cockpit, a student slide history strip, and Q&A questions tagged `[Slide N]`.
9. **Post-Class Class & Folder Analysis (all plans):** Engagement funnel, session pulse, slide hotspots, item facility, KR-20 reliability, upper/lower 27% discrimination `D`, item-rest point-biserial `r_pb`, Peer Instruction normalized change `g`, CBM calibration and CLO attainment, plus multi-lecture Semester Folder Analysis with a private early-support watchlist. Try quiz, poll, Q&A and slides in the 4-mode sandbox on [/about](https://quizclap.com/about), and check any poll set or quiz in editor Preview Mode before class.
10. **Seminars, Workshops & Training:** Rename the optional participant ID prompt (`Student ID / NIM`, `Employee ID`, `NIP`, `Registration No.`), compare pre-test and post-test learning gain, print a 1-page session summary, and show the live stage in OBS, Zoom or Teams with the `?overlay=1` broadcast overlay. Guide: [/workshops-and-training](https://quizclap.com/workshops-and-training).
11. **Easy-Read & Dyslexia-Friendly Display:** Each phone and the projector can switch on its own to Atkinson Hyperlegible Next or OpenDyslexic with wider spacing (`E` key on the projector, or the `···` menu). All fonts are served from quizclap.com itself, with no third-party font requests.

### Slides, Webinars and Broadcast
- **Smart Pocket Slides (all plans):** Upload a lecture PDF or slide images and every phone and the projector step together, even in rooms with no projector (up to 20 slides per event on Free, 100 on Pro & Campus).
- **Live Slide Snap (Pro & Campus):** Share any window (PowerPoint, Keynote, PDF, LaTeX Beamer or code) from the browser and snap the current slide to every phone. Zero install, no plugin, works on locked lecture-hall PCs.
- **Per-event PowerPoint Web Add-in (`.xml`):** Download the add-in file for one event, then in PowerPoint on the web open **Insert > Add-ins > Upload My Add-in** to show the live QuizClap stage inside your deck.
- **`/embed/<CODE>` iframes:** `oEmbed` 1.0 stage embeds for Canva, Moodle, Canvas, Notion and any page that accepts an `<iframe>`.
- **`/screen/<CODE>?overlay=1` broadcast overlay:** A transparent overlay of the live stage for OBS, and for Zoom or Microsoft Teams screen-share, so hybrid and online sessions see a join QR badge and the live poll, quiz or Q&A card on top of the speaker or slides. Copy the full link (it carries the event's projector key) from **Share & links > Embed > Zoom / OBS**; in OBS add it as a 1920x1080 Browser Source.

### Plans (current prices: [quizclap.com/pricing](https://quizclap.com/pricing))
- **Free ($0 forever, no credit card):** Up to 100 live participants per session (no monthly reset), unlimited moderated anonymous Q&A with LaTeX math, 2 multi-question poll sets, 1 timed quiz, up to 20 Smart Pocket Slides (7-day idle retention), post-class Class & Folder Analysis, 8 Moodle import formats plus Google Forms, Canvas QTI 1.2 and quiz-tool spreadsheet imports, 7 export formats, and Excel reports. Verified Free accounts can start a one-time 14-day Pro trial (no card) to test AI connectors.
- **Individual Pro:** Up to 500 live participants per session, unlimited poll sets and quizzes, up to 100 Smart Pocket Slides (28-day idle retention), Closed-Book quizzes with the rotating Room PIN and Safe Exam Browser, Live Slide Snap, a custom event logo, OAuth AI app sign-in and the 26-tool MCP server with `llk_...` MCP/REST API keys, plus printable reimbursement invoices and receipts (`kuitansi`). Yearly and monthly billing in USD or IDR; prices at [quizclap.com/pricing](https://quizclap.com/pricing).
- **Campus Packages (15+ named lecturer seats, billed yearly):** Pro for every named seat, a Campus Admin CSV seat upload, 30-day seat transfers and official numbered PDF quotations. The per-seat price falls as the seat count grows, with volume quotations above 400 seats; seat calculator at [quizclap.com/pricing](https://quizclap.com/pricing).

---

## 中文简介（Simplified Chinese Overview）

**QuizClap**（[https://quizclap.com/zh](https://quizclap.com/zh)）是一款面向大学讲师、理工科（STEM）课程与跨国双语教学的轻量级实时课堂互动平台（**雨课堂 / 超星学习通 / Kahoot! / Mentimeter / Slido** 的高性价比普惠替代方案）。它首先为高校课堂而设计，同样适用于学术讲座、研讨会与培训工作坊，以及学术或专业会议。

- **学生零门槛 2 秒入场：** 手机浏览器直接扫码或输入课堂码（首屏代码小于 `50 kB`，**无需下载 App、无需注册账号、无需绑定微信或手机号**，零第三方广告追踪；严格校园网拦截 WebSocket 时自动无缝降级至 HTTP 长轮询）。
- **全场景原生 LaTeX 公式与数值判等：** 题干、ABCD 选项、答案解析、学生匿名提问与教师文字回复全面支持 `$...$` 与 `$$...$$` KaTeX 数学公式；填空题内置数值等价匹配（输入 `9.80` 与 `9.8` 自动判为相等）。
- **免装 PPT 插件课件同步（Live Slide Snap，Pro 与 Campus）：** 公用锁权限多媒体教室电脑零安装，浏览器一键共享当前播放的 PowerPoint、PDF、LaTeX Beamer 或代码窗口，手机遥控截屏推送到后排学生手机双指放大阅读。
- **课件、网课与直播兼容：** 随身智课课件（PDF 或图片同步到每部手机）；每个活动可下载 PowerPoint 网页版加载项（`.xml`）；`/embed/<CODE>` 网页嵌入（iframe）；`/screen/<CODE>?overlay=1` 透明直播叠加层，适用于 OBS 以及 Zoom、Microsoft Teams 共享屏幕。
- **无摄像头闭卷测验与 `{var}` 参数化理工科数值题：** 支持投影端每 60 秒轮换的 4 位房间 PIN、每学号限单台设备、笔记本/平板屏幕核验或 Safe Exam Browser（`.seb` + SHA-256 校验）、切屏警告后锁定（Proctor Radar）、2 位到场核验码，以及每位学生自动分派不同数值的 `{var}` 公式填空题与内置科学计算器；每题可设 0 至 100 分的学术分值（以 0.25 分为步进，0 分即不计分练习题，同步写入 Moodle XML `<defaultgrade>` 与 CSV/Excel 成绩表），闭卷全程关闭匿名问答，考试窗口失焦时立即覆盖磨砂遮罩（无需摄像头，无需安装软件）。
- **8 种 Moodle 题库互通与错题诊断：** 免费支持导入 **Moodle XML、GIFT、Aiken、Cloze 完形填空、Blackboard 压缩包、Word 2010 题库表格（`.docx`）** 及 Excel/CSV，并可直接导入 Google 表单 / Google 表格导出文件（`.xlsx`、`.tsv`、`.csv`）、Canvas QTI 1.2 以及 Kahoot、Quizizz / Wayground、Blooket、Gimkit、Socrative、Poll Everywhere、Wooclap、AhaSlides 题库表格；单题题干最长 1,500 字符，适合案例分析长阅读题；课后自动标出正确率 `< 60%` 的易错题及高频错误选项，并支持开启课后复习闪卡（`?study=1`）。
- **AI 智能体与远程 MCP 接口：** 支持将 [`AI_AGENT_GUIDE.md`](./AI_AGENT_GUIDE.md) 连同课件 PDF 发送给 **DeepSeek、通义千问（Qwen）、智谱清言（GLM）、Kimi、豆包（Doubao）、ChatGPT 或 Claude** 一键生成题库；Pro 用户可直连远程 Streamable HTTP MCP 端点 `https://quizclap.com/mcp`（共 26 个工具）全自动建课。
- **随身智课课件（Smart Pocket Slides）与课后班级/文件夹分析：** 没有投影仪的教室也能把 PDF 或图片课件同步到学生手机（免费版每个课堂 20 页、闲置保留 7 天；Pro 版 100 页、闲置保留 28 天），学生可回看已讲课件并就 `[Slide N]` 提问；课后自动生成题目难度、区分度、KR-20 信度、同伴教学增益与课程学习成果（CLO）达成度分析，并支持跨多堂课的学期文件夹分析与仅教师可见的学业关注名单。
- **研讨会、培训与无障碍阅读：** 可自定义参与者编号名称（如 `Employee ID`、`NIP`、`Registration No.`），对比前测与后测学习增益，一键打印 1 页活动总结；每部学生手机与投影端均可单独切换 Atkinson Hyperlegible Next 易读字体或 OpenDyslexic 读写障碍友好字体并加宽间距（投影端按 `E` 键或打开 `···` 菜单），字体均由 quizclap.com 自行托管。
- **普惠教育方案：** 永久免费版 $0（无需信用卡）：每场实时互动最多 100 人（不按月重置）、无限匿名互动问答（支持 LaTeX）、2 个多题投票组、1 个限时测验、最多 20 页随身智课课件（闲置保留 7 天）。个人 Pro 版支持 500 人大课、无限投票组与测验、100 页课件、闭卷 PIN/SEB 测验、Live Slide Snap、自定义活动标志及 26 个工具的 MCP/REST 接口；院系 Campus 套餐 15 席起。最新价格以 [quizclap.com/pricing](https://quizclap.com/pricing) 为准。完整中文大模型规范见 [`llms-zh.txt`](./llms-zh.txt)。

---

## Quickstart 1: Free AI Chat Workflow (Zero Setup, Works on Free Plan)

1. Download [`AI_AGENT_GUIDE.md`](./AI_AGENT_GUIDE.md) (or pass `https://quizclap.com/AI_AGENT_GUIDE.md` to any web-browsing LLM).
2. Attach `AI_AGENT_GUIDE.md` + your lecture `.pdf` / `.pptx` in **ChatGPT, Claude, Gemini, DeepSeek, Qwen, GLM, or Kimi**.
3. Ask the model to generate a validated QuizClap JSON bundle (or Moodle XML / GIFT bank) with KaTeX `$...$` formulas and distractor explanations, then paste it into **Import / export** on `https://quizclap.com/host`.

## Quickstart 2: Connect an MCP App in 30 Seconds (26 Tools)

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
- **MCP server** `https://quizclap.com/mcp` (26 tools): create and copy events, add polls and quizzes in bulk, run the classroom stage, moderate Q&A, read results and reports, and render the interactive `show_event` preview card inside chat.
- **`quizclap` skill:** lecture planning (warm-up, concept checks, quiz, exit survey), STEM KaTeX rules, and safe handling of student data.
- **Interactive per-AI setup guide:** [https://quizclap.com/ai-guide#setup](https://quizclap.com/ai-guide#setup)

---

## Repository Contents

| File | Description |
| :--- | :--- |
| [`AI_AGENT_GUIDE.md`](./AI_AGENT_GUIDE.md) | Complete AI agent & 26-tool MCP specification, JSON question schemas, KaTeX rules, and 44 WCAG-verified class themes |
| [`plugin.json`](./plugin.json) | Google Antigravity plugin manifest (with [`mcp_config.json`](./mcp_config.json), [`skills/`](./skills/) and [`assets/logo.svg`](./assets/logo.svg)) |
| [`server.json`](./server.json) | Official Model Context Protocol (MCP) Registry manifest (`io.github.NusaAI/quizclap`) |
| [`mcp-manifest.json`](./mcp-manifest.json) | Streamable HTTP MCP discovery manifest (`https://quizclap.com/mcp-manifest.json`) |
| [`openapi.json`](./openapi.json) | OpenAPI 3.1 specification for the lecturer REST bridge (`/api/tools/{name}`): 26 operations, one for every MCP tool |
| [`llms.txt`](./llms.txt) | Concise LLM discovery index (`https://quizclap.com/llms.txt`) |
| [`llms-full.txt`](./llms-full.txt) | Complete English technical, pedagogical and plan reference with 12 direct citation answers |
| [`llms-zh.txt`](./llms-zh.txt) | Complete Simplified Chinese LLM reference (`简体中文大模型技术与功能参考规范`) |
| [`llms-id.txt`](./llms-id.txt) | Complete Bahasa Indonesia LLM reference (Rupiah pricing, kuitansi, Suket PP 55, Pengadaan Langsung) |
| [`llms-ms.txt`](./llms-ms.txt) | Complete Bahasa Melayu LLM reference for Malaysia and ASEAN lecturers |
| [`LICENSE`](./LICENSE) | MIT License for all public schemas, manifests, and documentation in this repository |
| [`clients/`](./clients/) | Setup guides for Cherry Studio, Chatbox, LobeHub, Cursor and OpenCode with DeepSeek, Qwen, Kimi and GLM |
