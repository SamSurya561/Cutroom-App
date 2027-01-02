# Connect an AI to Cutroom

An AI app on your PC can edit in Cutroom for you: it looks at your clips, cuts, adds titles, mixes the sound, checks the result and exports. You see every step on the timeline and can undo it. The connection between them is called **MCP**.

**The easy way:** open Cutroom and go to **Settings → Connect AI**. The steps are there too, with every text already filled in for your PC and a copy button next to it.

<img src="media/connect-ai.jpg" width="100%" alt="Settings, Connect AI: a button for Claude and steps for other AI apps">

[Claude](#claude) · [ChatGPT and Codex](#chatgpt-and-codex) · [Gemini CLI](#gemini-cli) · [Google Antigravity](#google-antigravity) · [Cursor](#cursor) · [VS Code with Copilot](#vs-code-with-copilot) · [LM Studio](#lm-studio) · [Another AI app](#another-ai-app) · [If it does not work](#if-it-does-not-work)

## Before you start

- Install Cutroom, open it once and sign in.
- Install the AI app **on the same PC**. An AI in a web browser cannot reach Cutroom.
- Use your own account with that AI. It gets the pictures and words it asks for while it edits.

In the texts below, change `YOU` to the name of your Windows user folder. If you copy from Cutroom's own Settings, this is already done.

## Claude

Works with the Claude desktop app and Claude Code.

1. In Cutroom open **Settings → Connect AI** and press **Connect Claude**.
2. Close Claude completely and open it again.
3. Ask for a video. [Here is an example](#your-first-video).

Cutroom is made and tested with Claude.

## ChatGPT and Codex

In the **ChatGPT desktop app**:

1. Open **Settings → MCP servers → Add server**.
2. Name it `cutroom` and choose **STDIO**.
3. Command: `C:\Users\YOU\AppData\Local\Programs\Cutroom\Cutroom.exe`
4. Argument: `mcp`
5. Save, then press **Restart**.

Only **Codex**? Put this at the end of the file `.codex\config.toml` in your user folder:

```toml
[mcp_servers.cutroom]
command = 'C:\Users\YOU\AppData\Local\Programs\Cutroom\Cutroom.exe'
args = ["mcp"]
tool_timeout_sec = 600
```

The ChatGPT desktop app and Codex share this file, so you do it once.

## Gemini CLI

Open PowerShell and run:

```powershell
gemini mcp add -s user cutroom "$env:LOCALAPPDATA\Programs\Cutroom\Cutroom.exe" mcp
```

Start Gemini again and type `/mcp`. Cutroom is in the list.

## Google Antigravity

1. In the Antigravity app open *Plugins → Installed*. Next to *MCP Servers* press *Copy Config File Path*, and open that file. In the Antigravity code editor press `...` at the top of the agent panel, then *MCP Servers → Manage MCP Servers → View raw config*.
2. Both use the same file: `.gemini\config\mcp_config.json` in your user folder. Make it if it is not there, and add:

```json
{
  "mcpServers": {
    "cutroom": {
      "command": "C:\\Users\\YOU\\AppData\\Local\\Programs\\Cutroom\\Cutroom.exe",
      "args": ["mcp"],
      "timeoutSeconds": 600
    }
  }
}
```

If the file already has other servers, keep them and add only the `cutroom` part. Save, then start Antigravity again.

## Cursor

Open the file `.cursor\mcp.json` in your user folder. Make it if it is not there.

```json
{
  "mcpServers": {
    "cutroom": {
      "command": "C:\\Users\\YOU\\AppData\\Local\\Programs\\Cutroom\\Cutroom.exe",
      "args": ["mcp"]
    }
  }
}
```

If the file already has other servers, keep them and add only the `cutroom` part. Then start Cursor again.

## VS Code with Copilot

1. Press **Ctrl+Shift+P** and choose **MCP: Open User Configuration**.
2. Paste this. If the file already has other servers, keep them and add only the `cutroom` part.

```json
{
  "servers": {
    "cutroom": {
      "type": "stdio",
      "command": "C:\\Users\\YOU\\AppData\\Local\\Programs\\Cutroom\\Cutroom.exe",
      "args": ["mcp"]
    }
  }
}
```

3. Press **Start** above the entry, then use the chat in agent mode.

## LM Studio

For AI models that run on your own PC. Open the **Program** tab on the right, then **Install → Edit mcp.json**, and paste the same text as for [Cursor](#cursor). Use a model that can work with tools and see pictures.

## Another AI app

Any app that can use **local MCP servers** works the same way. Look for "MCP" in its settings and add a local (STDIO) server:

| | |
|---|---|
| Name | `cutroom` |
| Command | `C:\Users\YOU\AppData\Local\Programs\Cutroom\Cutroom.exe` |
| Argument | `mcp` |

If it asks for a file or JSON text, use the one for [Cursor](#cursor).

## Your first video

Put some clips in a folder and tell the AI:

> Use Cutroom. Make a 16 second reel from the clips in this folder, cut on the beat, with a title at the start: C:\Videos\My clips

It asks how you want to work: it can do the full edit, show a plan first, go step by step, or use one of 84 styles.

## If it does not work

- **The AI does not know Cutroom.** Close the AI app completely, also beside the clock, and open it again.
- **"Cutroom did not start" or you are asked to sign in.** Open Cutroom yourself and sign in once.
- **A `\` is missing.** In JSON text every `\` is written twice: `C:\\Users\\...`.
- **It edits badly.** How well another AI edits depends on that AI. Ask for one thing at a time, and use undo.

The steps follow each maker's own guide as of January 2027: [ChatGPT and Codex](https://learn.chatgpt.com/docs/extend/mcp), [Gemini CLI](https://geminicli.com/docs/tools/mcp-server), [Cursor](https://cursor.com/docs/mcp), [VS Code](https://code.visualstudio.com/docs/agent-customization/mcp-servers), [LM Studio](https://lmstudio.ai/docs/app/mcp). These apps change often, so a button may have moved. All names are trademarks of their owners, who do not make or endorse Cutroom.
