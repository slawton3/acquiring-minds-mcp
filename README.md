# Acquiring Minds MCP

Use Research Desk to search [Acquiring Minds](https://acquiringminds.co/) interviews from Claude, Codex, or another MCP client. Compare how buyers financed acquisitions, then open the passages behind each figure.

[Connection guide](https://acquiring-minds-mcp.seanlawton3.workers.dev/connect) · [MCP Registry entry](https://registry.modelcontextprotocol.io/v0.1/servers/dev.workers.seanlawton3.research-desk%2Fresearch-desk/versions/latest)

## Connect

Copy this **server URL** into your app. Research Desk hosts the server, so you can skip cloning the repository or installing dependencies.

```text
https://acquiring-minds-mcp.seanlawton3.workers.dev/mcp
```

Choose your app below. When the browser opens, sign in or create a Research Desk account. Check the app name and return address before selecting **Allow read access**.

### Claude

1. Open **Settings → Connectors → + Add → Add custom connector**.
2. Paste the server URL, select **Continue**, and name it `Research Desk`.
3. Choose **OAuth** and **Automatic registration (DCR)** if prompted. Select **Add**, then **Connect**.

If your workspace manages connectors, an owner may need to add Research Desk first.

### Codex

In the desktop app, open **Settings → MCP servers → Add server**. Name it `research-desk`, select **Streamable HTTP**, and paste the server URL. Save, restart, and select **Authenticate**. Use `/mcp` to check the connection.

For the Codex CLI, run

```sh
codex mcp add research-desk --url https://acquiring-minds-mcp.seanlawton3.workers.dev/mcp
```

If sign-in doesn’t start, run `codex mcp login research-desk`. Check the result with `codex mcp list`.

### Claude Code

```sh
claude mcp add --transport http --scope user research-desk https://acquiring-minds-mcp.seanlawton3.workers.dev/mcp
```

Open Claude Code, type `/mcp`, select `research-desk`, and authenticate in your browser.

### Other MCP clients

Add a remote server with **Streamable HTTP**, **OAuth**, and **dynamic client registration**. Paste the server URL above. If your client only supports local commands, you can use the [web app](https://acquiring-minds-mcp.seanlawton3.workers.dev/).

## Try it

> Use Research Desk to find Kevin Ramsier’s interview. Which business did he buy, and which did he run for someone else? Cite the passages and link to the episode.

Look for a Research Desk tool call and a link to the interview. The business he bought was in radon mitigation.

> Find buyers who put less than $100,000 toward the purchase without outside equity. For each deal, separate buyer cash, debt, seller financing, and fees. Cite each figure and flag anything the buyer didn’t disclose.

## How to check an answer

| Tool | Use it to |
| --- | --- |
| `find_episodes` | Find an interview by guest or title. |
| `read_episode` | Read the interview in order, including later clarifications. |
| `search_transcripts` | Search for keywords or an exact phrase across interviews. |
| `find_deals` | Filter indexed transactions by purchase price, buyer cash, ownership, and other terms. |
| `read_passages` | Check a claim against the transcript and follow its episode link. |

Only some interviews have indexed deal terms. Missing amounts stay unknown. The buyer cash filter excludes fees and reserves. The no-outside-investors filter allows debt and a spouse’s participation, and excludes seller rollovers and unclear ownership. Check important figures against the recording because transcripts can contain errors.

## Privacy and access

The five tools are read-only. They can retrieve archive material and cannot access your Research Desk chats, notes, profile, or deal workspace. Your AI app can process the excerpts it receives. Keep confidential details out of searches.

To revoke access, open [Connected apps](https://acquiring-minds-mcp.seanlawton3.workers.dev/connect#connected-apps) while signed in and disconnect the app.
