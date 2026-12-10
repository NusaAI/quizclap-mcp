# QuizClap in Cherry Studio (DeepSeek, Qwen, Kimi, GLM)

Cherry Studio is a free desktop chat app for Windows, macOS and Linux that talks to many model providers, including DeepSeek, Alibaba Qwen (Tongyi), Moonshot Kimi and Zhipu GLM. With the QuizClap MCP server connected, the model you pick can build your class, check it and read the results for you.

You need:

- a QuizClap account on the Individual Pro or Campus plan (new accounts can start a free 14-day Pro trial on https://quizclap.com/host);
- Cherry Studio with a model provider set up, and a model that supports tool calling (function calling).

## 1. Add the server

Open **Settings**, then **MCP**, then **MCP Servers**, then **Add**.

- **Type:** Streamable HTTP (not SSE, not stdio)
- **URL:** `https://quizclap.com/mcp`

Then pick one way to sign in.

### Way A: sign in with QuizClap (recommended)

Leave the headers empty and save. When Cherry Studio connects, it opens a QuizClap sign-in page in your browser. Sign in, check the access level (Teach is the default: it can build and run classes but cannot delete them) and approve. Nothing secret is stored in Cherry Studio's settings, and you can disconnect it any time from **AI & API keys** on https://quizclap.com/host.

Browser sign-in for remote servers needs a recent Cherry Studio. If your version shows no sign-in page, update it or use Way B.

### Way B: an API key

1. On https://quizclap.com/host open **My events**, then **AI & API keys**. Choose a scope (`teach` is right for most lecturers), name the key "Cherry Studio" and press **Make a new key**. The key starts with `llk_` and is shown only once.
2. In the server's **Headers** field add one line:

   ```text
   Authorization=Bearer llk_your_key_here
   ```

Or use **Add**, then **Import from JSON**:

```json
{
  "mcpServers": {
    "quizclap": {
      "type": "streamableHttp",
      "baseUrl": "https://quizclap.com/mcp",
      "headers": { "Authorization": "Bearer llk_your_key_here" }
    }
  }
}
```

Cherry Studio's **Export as JSON** writes headers out unmasked, so remove the key before you share an exported file.

## 2. Turn it on for your assistant

Open the assistant or agent you use for teaching, enable the `quizclap` server in its MCP settings, and choose a model with tool calling. Model names change often: on 3 December 2026 the DeepSeek API listed `deepseek-flash` and `deepseek-v4-pro`; for Qwen, Kimi and GLM pick the current model their console marks as supporting tool or function calls.

## 3. Try it

```text
Use QuizClap. List my events, then create BIO101-W05 "Week 5: Enzymes" for next Monday with a
warm-up poll, two concept checks and a 6-question quiz on the attached slides. Do not launch
anything. Then show me the event.
```

After class:

```text
Show the results of BIO101-W05 and write three concept-check questions on what most students got wrong.
```

## Troubleshooting

- **401 or "sign in again":** the key was revoked or mistyped, or the sign-in expired. Make a new key, or remove and add the server again.
- **403:** the account is on the Free plan. Connectors need Pro, Campus or a Pro trial. The free way still works: download https://quizclap.com/AI_AGENT_GUIDE.md, attach it with your slides in any chat, and import the result on the host page.
- **429:** too many calls in a minute. Wait for the time in the message and try again.
- **The model never calls a tool:** the chosen model has no tool calling, or the server is not enabled for that assistant.

The full tool list and every field are in https://quizclap.com/AI_AGENT_GUIDE.md.
