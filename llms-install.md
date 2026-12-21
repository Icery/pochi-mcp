# Installing the Pochi MCP server

Instructions for AI agents (such as Cline) that set up MCP servers for a user.

Pochi is a **hosted remote MCP server**. There is nothing to clone, build or run, and no API key.

## Steps

1. Add a remote MCP server with these settings:

   ```json
   {
     "mcpServers": {
       "pochi": {
         "type": "streamableHttp",
         "url": "https://pochi.icery.tw/mcp"
       }
     }
   }
   ```

   In Cline, the same can be done in the UI: **MCP Servers > Remote Servers**, name `pochi`, URL `https://pochi.icery.tw/mcp`, transport Streamable HTTP.

2. Connect. The server answers with an OAuth challenge; the client registers itself (dynamic client registration) and opens the user's browser.

3. Ask the user to sign in with their Pochi account (Google sign-in through Icery.tw) and allow access. Do not ask the user for a password or token in chat.

4. After sign-in, list the tools. A good first call is `get_plan_usage`, which shows the account's plan, schedule slots and current time.

## Notes for the agent

- The user needs a Pochi **Starter or Pro** plan, with their social accounts already connected at https://pochi.icery.tw. If a tool says the plan does not include AI use, tell the user to upgrade; do not retry.
- Publishing, deleting or changing anything public returns an `approvalUrl`. Give it to the user and wait: nothing is published until they confirm on the Pochi page.
- Times are ISO 8601 with an offset; a time without an offset is read as Asia/Taipei.

More: https://pochi.icery.tw/guides/ai
