# QuizClap in Chatbox and LobeHub (LobeChat)

Chatbox and LobeHub are chat apps that work with DeepSeek, Qwen, Kimi, GLM and many other models. Both can connect to a remote MCP server such as QuizClap.

You need:

- a QuizClap account on the Individual Pro or Campus plan (new accounts can start a free 14-day Pro trial on https://quizclap.com/host);
- a model that supports tool calling (function calling). On 3 December 2026 the DeepSeek API listed `deepseek-flash` and `deepseek-v4-pro`; for Qwen, Kimi and GLM pick the current model their console marks as supporting tool or function calls.

For the API key way, make a key first: on https://quizclap.com/host open **My events**, then **AI & API keys**, choose a scope (`teach` suits most lecturers), name it and press **Make a new key**. It starts with `llk_` and is shown only once.

## Chatbox (version 1.14 or later)

Open **Settings**, then **MCP**, then **Add Server**, and add a remote server:

- **Name:** `quizclap`
- **URL:** `https://quizclap.com/mcp`

If your Chatbox version shows a sign-in step for remote servers, use it: sign in to QuizClap in the browser and approve (Teach is the default access level). Otherwise add the header `Authorization` with the value `Bearer llk_your_key_here`.

Then enable the server in the chat and choose a model with tool calling.

## LobeHub (LobeChat)

Open **Settings**, then **Skills** (called Plugins in older versions), then **Add Custom MCP Skill**:

- **MCP type:** Streamable HTTP
- **Name:** `quizclap`
- **Endpoint URL:** `https://quizclap.com/mcp`
- **Authentication:** choose OAuth sign-in when it is offered. With a key, choose the option that sends `Authorization: Bearer <key>` and paste your `llk_` key.

Press **Test connection**. It should list the QuizClap tools (`list_events`, `create_event`, `show_event` and more).

## Try it

```text
Use QuizClap. Create PHYS101-W03 "Week 3: Projectile motion" for 2026-12-10 with a warm-up poll,
one concept check and a 5-question quiz with LaTeX. Do not launch anything. Then show me the event.
```

## Good to know

- Field names move between app versions. What matters is: Streamable HTTP, the URL `https://quizclap.com/mcp`, and either the QuizClap sign-in or the `Authorization: Bearer llk_...` header.
- A key in an app's settings can be read by anyone who uses that computer. Make a separate key for each app and press **Revoke** on the host page when you stop using one.
- 403 means the account is on the Free plan; the free way (attach https://quizclap.com/AI_AGENT_GUIDE.md to any chat and import the result) still works.
