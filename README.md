# Kruseio plugin for AI coding agents

This plugin connects Claude Code, Codex, GitHub Copilot CLI, Gemini CLI and Antigravity to the public
MCP server of [Kruseio](https://kruseio.com), the independent software consultancy of Ragnar Kruse in
the Faroe Islands. Once you install it, your AI assistant can show you the services Kruseio offers,
find a free slot for a free one-hour consultation and send a booking request on your behalf.

The plugin contains no code. It only registers the remote server `https://kruseio.com/mcp`
(Streamable HTTP, no sign-in, server name `kruseio`), so it is the same server that ChatGPT, Claude.ai
and other MCP clients use.

## Tools

| Tool | What it does | Changes data |
| --- | --- | --- |
| `list_services` | Lists Kruseio's services with a short description and a link to each service page. | No |
| `check_availability` | Lists the free consultation slots. | No |
| `request_consultation` | Sends a request for a free one-hour consultation in a free slot. You must agree to the privacy policy first. | Creates a request |
| `apply_for_position` | Sends a job application. Only available while Kruseio is hiring. | Creates an application |

### What happens to a consultation request

1. `request_consultation` saves your request as **pending** and holds the slot for you.
2. Ragnar Kruse reviews the request himself and approves or rejects it.
3. If he approves it, he confirms the appointment by email and sends the video call details before
   the meeting.
4. A request that has not been approved expires automatically after 48 hours or when the slot
   starts, whichever comes first, and the slot becomes free again.

Nothing is booked until Ragnar has confirmed it. Your AI assistant asks for your permission before it
calls an MCP tool, unless you have allowed that tool in its settings. The server has no tool to cancel or
change a booking; reply to the confirmation email for that.

## Install

### Claude Code

Add this repository as a plugin marketplace and install the plugin:

```text
/plugin marketplace add krusegit/kruseio-ai-plugins
/plugin install kruseio@kruseio
```

The same works from your shell:

```sh
claude plugin marketplace add krusegit/kruseio-ai-plugins
claude plugin install kruseio@kruseio
```

### Codex

Add the marketplace from your shell, then install the plugin:

```sh
codex plugin marketplace add krusegit/kruseio-ai-plugins
codex plugin add kruseio@kruseio
```

You can also install it from the plugin browser: start `codex`, enter `/plugins` and pick **Kruseio**
in the `kruseio` marketplace. Start a new session afterwards so the tools are loaded.

### GitHub Copilot CLI

```sh
copilot plugin marketplace add krusegit/kruseio-ai-plugins
copilot plugin install kruseio@kruseio
```

In an interactive session, use `/plugin marketplace add krusegit/kruseio-ai-plugins` and
`/plugin install kruseio@kruseio` instead.

### Gemini CLI

This repository is also a Gemini CLI extension:

```sh
gemini extensions install https://github.com/krusegit/kruseio-ai-plugins
```

Run `gemini extensions update kruseio` to get later versions.

### Antigravity

Install the plugin with the Antigravity CLI:

```sh
agy plugin install https://github.com/krusegit/kruseio-ai-plugins
```

Run `agy plugin list` to check that `kruseio` is installed and enabled.

### Without the plugin

Every client above can also connect to `https://kruseio.com/mcp` directly as a remote MCP server
(Streamable HTTP, no authentication). In Claude Code, for example:

```sh
claude mcp add --transport http kruseio https://kruseio.com/mcp
```

[kruseio.com/ai-assistants](https://kruseio.com/ai-assistants) has the steps for each AI assistant.

### Files in this repository

| Client | Files |
| --- | --- |
| Claude Code | `.claude-plugin/marketplace.json`, `kruseio/.claude-plugin/plugin.json`, `kruseio/.mcp.json` |
| Codex | `.agents/plugins/marketplace.json`, `kruseio/plugin.json`, `kruseio/mcp.json` |
| Copilot CLI | `.claude-plugin/marketplace.json`, `kruseio/plugin.json`, `kruseio/mcp.json` |
| Gemini CLI | `gemini-extension.json` |
| Antigravity | `.antigravity-plugin/plugin.json`, `mcp_config.json` |

`kruseio/plugin.json` and `kruseio/mcp.json` follow [Agent Plugins](https://agent-plugins.org) 1.0.0.
All of the manifests register the same server, `kruseio` at `https://kruseio.com/mcp`.
`kruseio/assets/icon.png` is the plugin icon for Claude Code, Codex and Antigravity.

## Example prompts

- "What services does Kruseio offer?"
- "When is Ragnar Kruse free for a consultation next week?"
- "Request a consultation with Kruseio on Thursday afternoon to talk about moving our servers to a private cloud."

## Other AI assistants

The server also works in ChatGPT, Claude.ai, the Claude apps and any other MCP client that supports
remote servers. See
[kruseio.com/ai-assistants](https://kruseio.com/ai-assistants) for how to connect them.

## Privacy

The plugin itself collects nothing. When you send a consultation request or an application, the
details you give your AI assistant (such as your name, email address and message) go to kruseio.com and are used
only to arrange the consultation or assess the application. See the
[privacy policy](https://kruseio.com/privacy#ai-assistants).

## Support

Questions about the plugin or the server: email [support@kruseio.com](mailto:support@kruseio.com) or
open an issue in this repository.

## License

[MIT](LICENSE)
