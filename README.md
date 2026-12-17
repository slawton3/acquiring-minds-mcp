# Acquiring Minds MCP

Search [Acquiring Minds](https://acquiringminds.co/) interviews from Claude, Codex, or another MCP client. Compare how buyers financed acquisitions, then open the passages behind each figure.

[Connection guide](https://acquiring-minds-mcp.seanlawton3.workers.dev/connect)

## Connect

Copy this **server URL** into your app. The server is hosted. No local installation is required.

```text
https://acquiring-minds-mcp.seanlawton3.workers.dev/mcp
```

**No account, API key, or browser authorization is required.** If prompted for authentication, choose **None**.

### Claude

1. Open **Settings → Connectors → + Add → Add custom connector**.
2. Paste the server URL, select **Continue**, and name it `Acquiring Minds MCP`.
3. Select **Add**, then **Connect**.

If your workspace manages connectors, an owner may need to add Acquiring Minds MCP first.

### Codex

In the desktop app, open **Settings → MCP servers → Add server**. Name it `acquiring-minds-mcp`, select **Streamable HTTP**, and paste the server URL. Save and restart Codex. Use `/mcp` to check the connection.

**Codex CLI**

```sh
codex mcp add acquiring-minds-mcp --url https://acquiring-minds-mcp.seanlawton3.workers.dev/mcp
```

Already added this URL? Restart Codex and check `/mcp` for the five tools. Keep only one entry for this URL.

### Claude Code

```sh
claude mcp add --transport http --scope user acquiring-minds-mcp https://acquiring-minds-mcp.seanlawton3.workers.dev/mcp
```

Open Claude Code and use `/mcp` to check the connection.

### Other MCP clients

Add a remote server with **Streamable HTTP**, paste the URL above, and leave credentials blank.

## Try it

> Use Acquiring Minds MCP to find Kevin Ramsier’s interview. Which business did he buy, and which did he run for someone else? Cite the passages and link to the episode.

Look for an Acquiring Minds MCP tool call and a link to the interview. The business he bought was in radon mitigation.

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

The five tools are read-only. They can retrieve archive material and cannot access your saved chats, notes, profile, or deal workspace. Your AI app can process the excerpts it receives. Keep confidential details out of searches.

To disconnect, remove the server from your AI app. Saved workspaces in the web app still require sign-in.
