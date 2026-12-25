<p align="center"><img src="assets/logo.png" width="96" alt="SaaSLister logo"></p>

# SaaSLister MCP Server
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-ninecatlife-saaslister-mcp-f3fcb2c1/badge.svg)](https://www.tensorblock.co/mcp/servers/github-ninecatlife-saaslister-mcp-f3fcb2c1)


Submit your SaaS, startup, AI tool or MCP server to directories with **Claude, ChatGPT, Codex, Cursor or VS Code**, and keep track of where it went live.

SaaSLister gives your AI the list of directories, what each one asks for, and one shared record of every result, so nothing is sent twice. It's a hosted remote MCP server: there's nothing to install or run, and no API keys to create.

> This repository holds the setup guide and registry file for SaaSLister. The service runs at [saaslister.co](https://saaslister.co/), and its source code is not public.

| | |
|---|---|
| **Server URL** | `https://saaslister.co/mcp` |
| **Transport** | Streamable HTTP |
| **Sign-in** | OAuth 2.1 with PKCE and dynamic client registration (Google account) |
| **Price** | First 10 submissions free, with up to 20 directories to try. Then $49 once for 1 website, or $199 once for up to 5 |

![The SaaSLister dashboard, with the directories where a product is live and a link to each listing](assets/dashboard.webp)

## What You Can Ask

- "Submit my website to 10 directories: yourwebsite.com"
- "Which directories have I not tried yet?"
- "Was my product already sent to this directory?"
- "What's waiting for me to do?"
- "Recheck the ones that are still in review."

## How It Works

1. Your AI reads your website and writes your listing text.
2. It shows you the text, the contact email and the first few directories, and waits for your yes.
3. It opens each site, fills in the form and looks for proof that it went through.
4. It records the result. You see it on your [dashboard](https://saaslister.co/dashboard).

Captchas, passwords, emailed codes and payments are left to you, in one short list at the end. It also leaves badges and links back on your site to you.

**Your AI needs a browser it can control to fill in the forms**, such as [Claude in Chrome](https://claude.com/claude-in-chrome). Without one, it gives you each form's link and the text for every field, and you paste it.

## Setup

### Claude (Web, Desktop and Mobile)

Open **Settings → Connectors → Add custom connector**, name it SaaSLister and paste `https://saaslister.co/mcp`. Then press **Connect** and sign in with Google.

### ChatGPT

On [ChatGPT's plugins page](https://chatgpt.com/plugins), press **Add**, then **Add custom MCP server**. Name it SaaSLister, paste `https://saaslister.co/mcp`, choose OAuth and sign in with Google.

### Claude Code

```bash
claude mcp add --transport http --scope user saaslister https://saaslister.co/mcp
```

Then type `/mcp`, choose **saaslister** and sign in.

### Codex

```bash
codex mcp add saaslister --url https://saaslister.co/mcp
codex mcp login saaslister
```

### Cursor

Add this to `~/.cursor/mcp.json`, then sign in from Cursor's MCP settings:

```json
{
  "mcpServers": {
    "saaslister": { "url": "https://saaslister.co/mcp" }
  }
}
```

### VS Code

Add this to `.vscode/mcp.json`, then start the server from the MCP view:

```json
{
  "servers": {
    "saaslister": { "type": "http", "url": "https://saaslister.co/mcp" }
  }
}
```

## Tools

| Tool | What it does | Saves anything? |
|---|---|---|
| `show_progress` | Your websites, their listing text, where each one was sent and what's waiting for you | No |
| `suggest_directories` | The best directories you haven't tried yet, with what each one asks for | Notes which ones a free account was given |
| `check_directory` | Whether you already used a directory, and what's known about it | No |
| `save_listing` | Saves the text every form is filled in from | Your listing text |
| `record_result` | Saves what happened at a directory: live, submitted, not confirmed, needs you or skipped | The result |

The tools don't submit anything themselves. Your AI does that in its own browser, after you say yes.

## Privacy

- From Google, SaaSLister gets your name, email address and picture. It doesn't ask for your mail, files or contacts.
- Your AI can read and save your listing text and your results. SaaSLister can't see your chats, your browser or your passwords.
- You can disconnect an app or delete your account at any time.

[Privacy policy](https://saaslister.co/privacy) · [Terms](https://saaslister.co/terms)

## Links

[Website](https://saaslister.co/) · [Directory list](https://saaslister.co/directories) · [Pricing](https://saaslister.co/pricing) · [Blog](https://saaslister.co/blog) · [Install guide for AI agents](https://saaslister.co/INSTALL.md) · [Contact](https://saaslister.co/contact)
