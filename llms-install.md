# Installing the QuizClap MCP server

QuizClap is a remote MCP server. Nothing to clone, build or run locally.

1. Add a remote MCP server with the URL `https://quizclap.com/mcp` and transport Streamable HTTP. In Cline, open MCP Servers, Remote Servers, enter the name `quizclap` and the URL, choose Streamable HTTP, then Add Server.
2. If the app supports MCP sign-in (OAuth 2.1), sign in with a QuizClap lecturer account and pick Read only, Teach or Full. No key is needed.
3. Otherwise, create a scoped API key at https://quizclap.com/host?tab=keys and send it as a header:

    {
      "mcpServers": {
        "quizclap": {
          "type": "streamableHttp",
          "url": "https://quizclap.com/mcp",
          "headers": { "Authorization": "Bearer llk_YOUR_API_KEY" }
        }
      }
    }

4. Check: call `list_events`. A new account returns an empty list.

AI connections come with Pro or Campus. A Free lecturer with a verified email can start a 14-day Pro trial on the sign-in page (once per lecturer, no card). When it ends, AI connections pause until the lecturer upgrades; nothing is deleted.
