# QuizClap in Cursor and OpenCode

Cursor and OpenCode are coding tools, but many lecturers use them as a general agent with DeepSeek, Qwen, Kimi or GLM models. Both connect to QuizClap's remote MCP server at `https://quizclap.com/mcp`.

You need a QuizClap account on the Individual Pro or Campus plan (new accounts can start a free 14-day Pro trial on https://quizclap.com/host). For the API key way, make a key on the host page under **My events**, then **AI & API keys** (it starts with `llk_` and is shown only once), and save it in your environment as `QUIZCLAP_API_KEY`. Never paste it into a chat.

## Cursor

`~/.cursor/mcp.json` (or `.cursor/mcp.json` in one project).

Sign in with QuizClap (Cursor opens the browser sign-in the first time it connects):

```json
{
  "mcpServers": {
    "quizclap": { "url": "https://quizclap.com/mcp" }
  }
}
```

With an API key (Cursor reads `${env:NAME}`):

```json
{
  "mcpServers": {
    "quizclap": {
      "url": "https://quizclap.com/mcp",
      "headers": { "Authorization": "Bearer ${env:QUIZCLAP_API_KEY}" }
    }
  }
}
```

To use DeepSeek, Qwen, Kimi or GLM in Cursor, add the provider's OpenAI-compatible base URL and key under **Settings**, then **Models**, and pick a model with tool calling.

## OpenCode

OpenCode signs in to remote MCP servers with OAuth on its own. In `opencode.json`:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "quizclap": { "type": "remote", "url": "https://quizclap.com/mcp" }
  }
}
```

With an API key instead (OpenCode reads `{env:NAME}`, without a dollar sign):

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "quizclap": {
      "type": "remote",
      "url": "https://quizclap.com/mcp",
      "oauth": false,
      "headers": { "Authorization": "Bearer {env:QUIZCLAP_API_KEY}" }
    }
  }
}
```

Or in one command:

```bash
opencode mcp add quizclap --url https://quizclap.com/mcp --header 'Authorization=Bearer {env:QUIZCLAP_API_KEY}'
```

OpenCode works with DeepSeek, Qwen (Alibaba Cloud Model Studio), Moonshot Kimi and Zhipu GLM as providers: run `opencode auth login`, pick the provider, then choose a model with tool calling. On 3 December 2026 the DeepSeek API listed `deepseek-flash` and `deepseek-v4-pro`.

## Try it

```text
Use the quizclap MCP server. List my events and copy last week's class to CHEM201-W06 for
2026-12-12, then add a 6-question quiz on the attached notes. Do not launch anything.
Show me the event when you are done.
```

The full tool list and every field are in https://quizclap.com/AI_AGENT_GUIDE.md.
