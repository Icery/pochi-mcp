<p align="center"><img src="assets/logo.png" width="96" height="96" alt="Pochi"></p>

# Pochi MCP server

English | [繁體中文](README.zh-TW.md)

Schedule and publish posts to Instagram, Threads, Facebook, YouTube and TikTok (TikTok as drafts) from your AI, and see how they perform.

[Pochi](https://pochi.icery.tw) is a social media tool for creators and small brands. Its remote MCP server lets Claude, ChatGPT and other MCP clients work with your Pochi account in conversation.

This repository holds **connection settings and install instructions only**. The server is hosted by Pochi at `https://pochi.icery.tw/mcp`; there is nothing to build or run locally.

## What it can do

- Draft, schedule or publish posts to Instagram, Threads, Facebook and YouTube, one post or a whole batch at once. TikTok posts are saved as drafts that you finish in Pochi, as TikTok requires.
- Check a post before it goes out: connected accounts, media format and size, schedule limits.
- Upload media through a secure link, or import it from a public URL.
- Write captions and hashtags in the style Pochi learned from your past posts.
- Review post insights, compare posts, export insights as CSV, and see an analytics overview.
- See your auto-reply flows and how they perform, and turn a description into an auto-reply flow draft.

**Your confirmation comes first.** Publishing, changing scheduled posts, taking posts down and deleting are never done silently. Your AI gives you a confirmation link, and nothing happens until you approve it on a Pochi page. If you turn on AI pre-authorization in Pochi settings yourself, new scheduled posts can skip that step within the daily limit and platforms you choose.

## Requirements

- A Pochi account on the **Starter or Pro** plan. You sign in with Google through Icery.tw.
- Your social accounts connected in Pochi first. The AI cannot connect them for you.
- An MCP client that supports remote servers (Streamable HTTP) with OAuth.

Sign-in uses OAuth 2.1 with PKCE. No API key is needed, and your social account tokens stay on Pochi's servers, encrypted; they are never sent to the AI.

## Connection details

| | |
|---|---|
| Server URL | `https://pochi.icery.tw/mcp` |
| Transport | Streamable HTTP |
| Auth | OAuth 2.1 + PKCE (dynamic client registration and client ID metadata documents) |
| MCP Registry name | `tw.icery.pochi/pochi` |

Generic config, used by most clients that read an `mcp.json` ([mcp.json](mcp.json)):

```json
{
  "mcpServers": {
    "pochi": {
      "url": "https://pochi.icery.tw/mcp"
    }
  }
}
```

## Install

The full guide with screenshots and one-click buttons is at **https://pochi.icery.tw/guides/ai**.

### Claude (web, desktop, mobile)

Pochi is in Claude's connector directory: open **Customize > Connectors**, search for Pochi and click **Connect**. Adding it on the web also adds it to the desktop and mobile apps.

### ChatGPT

On Business, Enterprise or Edu, an admin adds a custom MCP server in **Plugins** with the server URL above and OAuth.

### Claude Code

```bash
claude mcp add --transport http pochi https://pochi.icery.tw/mcp
```

Then type `/mcp` in Claude Code, pick **pochi** and sign in in the browser.

### Codex CLI

```bash
codex mcp add pochi --url https://pochi.icery.tw/mcp
codex mcp login pochi
```

### VS Code (GitHub Copilot)

[Add to VS Code](https://vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522pochi%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fpochi.icery.tw%252Fmcp%2522%257D), then choose **Install**. The first time a Pochi tool is used, your browser opens to sign in.

### Grok Build (formerly Cursor)

Install the Pochi plugin from the marketplace, use the one-click button on the [guide](https://pochi.icery.tw/guides/ai), or add the generic config above to `~/.cursor/mcp.json`. Then find **pochi** on the Customize page and sign in.

### Kiro

[Add to Kiro](https://kiro.dev/launch/mcp/add?name=pochi&config=%7B%22url%22%3A%22https%3A%2F%2Fpochi.icery.tw%2Fmcp%22%7D), then confirm in Kiro.

### Goose

Use the one-click button on the [guide](https://pochi.icery.tw/guides/ai), or add a remote extension (Streamable HTTP) with the server URL above.

### Antigravity CLI

```bash
agy mcp add pochi https://pochi.icery.tw/mcp
```

Then run `agy`, type `/mcp`, pick **pochi** and choose **Authenticate**.

### Gemini CLI

```bash
gemini extensions install https://github.com/pochi-tw/pochi-mcp
```

### Cline

Open **MCP Servers > Remote Servers**, add `https://pochi.icery.tw/mcp` as a Streamable HTTP server and sign in. See [llms-install.md](llms-install.md).

### Perplexity

On Pro, Max or Enterprise: **Plugins > Add custom > Add MCP connector**, paste the server URL and choose OAuth.

## Files in this repository

| File | Used by |
|---|---|
| [`mcp.json`](mcp.json) | Generic MCP client config, Grok Build plugin |
| [`.cursor-plugin/plugin.json`](.cursor-plugin/plugin.json) | Grok Build marketplace |
| [`gemini-extension.json`](gemini-extension.json) | Gemini CLI extension |
| [`server.json`](server.json) | Official MCP Registry entry (`tw.icery.pochi/pochi`) |
| [`llms-install.md`](llms-install.md) | Cline and other agents that install servers themselves |
| [`lhm.plugin.json`](lhm.plugin.json) | LobeHub marketplace |
| [`assets/`](assets) | Logo (SVG, and PNG 400×400) |

## Support and policies

- Guide: https://pochi.icery.tw/guides/ai
- Privacy policy: https://pochi.icery.tw/privacy
- Terms of service: https://pochi.icery.tw/terms
- Operator and contact: https://pochi.icery.tw/company

Report problems with these settings in [Issues](https://github.com/pochi-tw/pochi-mcp/issues).

## License and trademarks

The configuration files and documentation here are under the [MIT license](LICENSE). That license does **not** cover the Pochi name or logo: "Pochi", the Pochi logo and "Icery.tw" are trademarks of Chuang Chuang Studio (創創工作室). See [TRADEMARKS.md](TRADEMARKS.md).
