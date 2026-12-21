<p align="center"><img src="assets/logo.png" width="96" height="96" alt="Pochi"></p>

# Pochi MCP 伺服器

[English](README.md) | 繁體中文

在AI對話裡排程、發布Instagram、Threads、Facebook、YouTube與TikTok貼文(TikTok存成草稿)，查看貼文成效。

[Pochi](https://pochi.icery.tw)是給創作者和小品牌的社群工具。透過Pochi的遠端MCP伺服器，Claude、ChatGPT和其他支援MCP的AI可以直接在對話裡操作你的Pochi帳號。

這個repo**只放連線設定和安裝說明**。伺服器由Pochi代管，網址是`https://pochi.icery.tw/mcp`,不用在自己電腦上安裝或執行任何程式。

## 可以做什麼

- 幫你寫好、排程或立刻發布Instagram、Threads、Facebook粉絲專頁、YouTube貼文，一次一篇或一整批都可以。TikTok照平台規定存成草稿，由你在Pochi裡自己發布。
- 發文前先檢查:帳號有沒有連好、圖片影片的格式和大小、這個月還剩多少排程名額。
- 透過安全上傳連結傳圖片影片，或從公開網址匯入。
- 用Pochi從你過去貼文學到的語氣寫文案和hashtag。
- 查看貼文成效、比較貼文、把成效匯出成CSV,以及看成效總覽。
- 查看自動回覆流程和成效，也能把一段描述變成自動回覆流程草稿。

**一定先經過你確認。** 發文、改動排程中的貼文、下架、刪除，AI都不會偷偷做:AI會給你一個確認連結，你在Pochi頁面上按下確認才會執行。如果你自己在Pochi設定裡開了「AI預先授權」,新排程的貼文可以在你設定的每日上限和平台範圍內免確認。

## 需要什麼

- Pochi帳號，方案是**Starter或Pro**。透過Icery.tw用Google登入。
- 先在Pochi裡連好你的社群帳號(AI沒辦法替你連)。
- 支援遠端伺服器(Streamable HTTP)和OAuth的MCP客戶端。

登入用OAuth 2.1 + PKCE,不需要API金鑰。社群帳號的權杖加密存在Pochi伺服器，不會交給AI。

## 連線資料

| | |
|---|---|
| 伺服器網址 | `https://pochi.icery.tw/mcp` |
| 傳輸方式 | Streamable HTTP |
| 登入 | OAuth 2.1 + PKCE(支援動態註冊和CIMD) |
| MCP Registry名稱 | `tw.icery.pochi/pochi` |

通用設定(大部分讀`mcp.json`的工具都能用，見[mcp.json](mcp.json)):

```json
{
  "mcpServers": {
    "pochi": {
      "url": "https://pochi.icery.tw/mcp"
    }
  }
}
```

## 安裝

有截圖和一鍵加入按鈕的完整教學在 **https://pochi.icery.tw/guides/ai**。

### Claude(網頁、桌面、手機)

Pochi已經在Claude的連接器目錄裡:打開「自訂 > 連接器」,搜尋Pochi,按「連接」。在網頁版加好，桌面和手機App也會有。

### ChatGPT

Business、Enterprise、Edu方案:由管理員在「Plugins」新增自訂MCP伺服器，填上面的網址、選OAuth。

### Claude Code

```bash
claude mcp add --transport http pochi https://pochi.icery.tw/mcp
```

接著在Claude Code輸入`/mcp`,選**pochi**,在瀏覽器登入。

### Codex CLI

```bash
codex mcp add pochi --url https://pochi.icery.tw/mcp
codex mcp login pochi
```

### VS Code(GitHub Copilot)

按[加入VS Code](https://vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522pochi%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fpochi.icery.tw%252Fmcp%2522%257D),再選「Install」。第一次用到Pochi的工具時會打開瀏覽器讓你登入。

### Grok Build(原Cursor)

從市集安裝Pochi外掛、用[教學頁](https://pochi.icery.tw/guides/ai)的一鍵加入，或把上面的通用設定加進`~/.cursor/mcp.json`。接著在Customize頁面找到**pochi**登入。

### Kiro

按[加入Kiro](https://kiro.dev/launch/mcp/add?name=pochi&config=%7B%22url%22%3A%22https%3A%2F%2Fpochi.icery.tw%2Fmcp%22%7D),再到Kiro裡確認。

### Goose

用[教學頁](https://pochi.icery.tw/guides/ai)的一鍵加入，或新增遠端擴充(Streamable HTTP)填上面的網址。

### Antigravity CLI

```bash
agy mcp add pochi https://pochi.icery.tw/mcp
```

接著執行`agy`,輸入`/mcp`,選**pochi**再選「Authenticate」。

### Gemini CLI

```bash
gemini extensions install https://github.com/pochi-tw/pochi-mcp
```

### Cline

打開「MCP Servers > Remote Servers」,新增`https://pochi.icery.tw/mcp`(Streamable HTTP)並登入。詳見[llms-install.md](llms-install.md)。

### Perplexity

Pro、Max、Enterprise方案:「Plugins > Add custom > Add MCP connector」,貼上網址、選OAuth。

## 這個repo裡的檔案

| 檔案 | 給誰用 |
|---|---|
| [`mcp.json`](mcp.json) | 通用MCP設定、Grok Build外掛 |
| [`.cursor-plugin/plugin.json`](.cursor-plugin/plugin.json) | Grok Build市集 |
| [`gemini-extension.json`](gemini-extension.json) | Gemini CLI擴充功能 |
| [`server.json`](server.json) | 官方MCP Registry登記(`tw.icery.pochi/pochi`) |
| [`llms-install.md`](llms-install.md) | Cline和其他會自己安裝伺服器的AI |
| [`lhm.plugin.json`](lhm.plugin.json) | LobeHub市集 |
| [`assets/`](assets) | Logo(SVG,以及400×400 PNG) |

## 說明與政策

- 教學:https://pochi.icery.tw/guides/ai
- 隱私權政策:https://pochi.icery.tw/privacy
- 服務條款:https://pochi.icery.tw/terms
- 營運者與聯絡方式:https://pochi.icery.tw/company

設定有問題請開[Issue](https://github.com/pochi-tw/pochi-mcp/issues)。

## 授權與商標

這裡的設定檔和說明文件採[MIT授權](LICENSE)。MIT授權**不包含**Pochi的名稱和標誌:「Pochi」、Pochi標誌與「Icery.tw」是創創工作室(Chuang Chuang Studio)的商標，詳見[TRADEMARKS.md](TRADEMARKS.md)。
