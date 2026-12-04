# Meridian plugin for Codex, VS Code, GitHub Copilot CLI and Kiro

Official plugin for [Meridian](https://www.meridian4pm.com), the PMBOK-aligned project management
office platform, in the open [Agent Plugins 1.0](https://agent-plugins.org) format. It connects your
AI app to the hosted Meridian MCP server and adds a skill that teaches the agent how to use it.

Maintained by Meridian (WireApps Ltd). Version 1.3.0.

## Install

**Codex**

```
codex plugin marketplace add meridian4pm/meridian-agent-plugin
```

Then run `codex`, open `/plugins` and install **meridian**. Sign in when asked (or run
`codex mcp login meridian`).

**VS Code with GitHub Copilot**

Open the Agent Customizations editor, select **Plugins**, select **+** next to **User**, and enter
`https://github.com/meridian4pm/meridian-agent-plugin`. Or run **Chat: Install Plugin from Source**
from the Command Palette. Choose **Authenticate** when Copilot asks.

**GitHub Copilot CLI**

```
copilot plugin marketplace add meridian4pm/meridian-agent-plugin
copilot plugin install meridian@meridian
```

GitHub documents only header sign-in for custom servers in Copilot CLI, so OAuth there is
**unconfirmed**. If it does not offer to sign in, use a personal access token instead:

```
copilot mcp add --transport http --header "Authorization: Bearer <your token>" meridian https://www.meridian4pm.com/api/mcp
```

**Kiro**

Open the Powers panel, choose **Add Custom Power**, then **Import power from GitHub**, and enter
`https://github.com/meridian4pm/meridian-agent-plugin`. Kiro's documentation shows only local servers
inside a power, so if the Meridian server does not start, add it to `~/.kiro/settings/mcp.json` as
shown on [the setup page](https://www.meridian4pm.com/mcp-server#kiro).

## What's included

| Component | Path | Purpose |
| --- | --- | --- |
| Manifest | `plugin.json` | Agent Plugins 1.0 metadata |
| MCP server | `mcp.json` | The hosted Meridian server over Streamable HTTP, OAuth with dynamic registration (Codex reads the `com.openai` block) |
| Skill | `skills/meridian/SKILL.md` | Which tool fits which question, and how to write safely |
| Marketplaces | `.agents/plugins/marketplace.json` (Codex), `.github/plugin/marketplace.json` (Copilot) | Let the repo be added as a marketplace |
| Kiro steering | `dev.kiro/INSTRUCTIONS.md` | Read by Kiro only |

## Requirements

- A Meridian organization on a paid plan (Professional, Business or Enterprise).
- An organization admin has turned on **MCP connections** in Settings, Integrations.
- To log time, update work items or save status reports, the admin has also turned on **write
  access** for MCP connections. Your role decides which writes you can make.
- Your role is not Guest.

## Signing in

On first use your app opens your browser to sign in to Meridian (OAuth 2.1 with PKCE; Meridian
registers the app automatically, so there is no client ID or key to copy). An Allow page lists what
the connection can do; the write permissions are ticked by default and you can untick them. You can
see and disconnect every connected app in Meridian under Settings, Integrations, Connected apps.

If your app cannot sign in with OAuth, create a personal access token in Meridian (Settings,
Integrations, MCP Server) and send it as a header: `Authorization: Bearer <your token>`. Treat it
like a password.

## What the skill does

`skills/meridian/SKILL.md` tells the agent which of Meridian's 98 tools fits which question, and the
rules for writing safely: preview with `dryRun`, confirm with you, use a fresh `idempotencyKey`, and
re-read instead of overwriting a change someone else made. No tool deletes a saved record or a work
item. The full tool list is on [the setup page](https://www.meridian4pm.com/mcp-server).

Every tool is limited to your own organization and your role's permissions in Meridian. Calls are
recorded in your organization's audit log.

## Security

The package ships no secrets, no hooks, no scripts and no dependencies. All traffic goes to one
host, `www.meridian4pm.com`, over HTTPS. Tokens are bound to `https://www.meridian4pm.com/api/mcp` and are revoked when you
disconnect the app in Meridian or change your password.

## Other AI apps

Setup steps for Claude, ChatGPT, Grok Build (formerly Cursor), Codex, Gemini CLI, VS Code, Pi,
Hermes Agent and more: https://www.meridian4pm.com/mcp-server

## Support

Email [info@meridian4pm.com](mailto:info@meridian4pm.com) or open an issue in this repository.

## License

[MIT](LICENSE)
