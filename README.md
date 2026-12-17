# Kruseio plugin for Claude Code

This plugin connects [Claude Code](https://code.claude.com) to the public MCP server of
[Kruseio](https://kruseio.com), the independent software consultancy of Ragnar Kruse in the Faroe
Islands. Once you install it, Claude can show you the services Kruseio offers, find a free slot for a
free one-hour consultation and send a booking request on your behalf.

The plugin contains no code. It only registers the remote server `https://kruseio.com/mcp`
(Streamable HTTP, no sign-in), so it is the same server that ChatGPT, Claude.ai and other MCP clients
use.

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

Nothing is booked until Ragnar has confirmed it. Claude Code asks for your permission before it calls
an MCP tool, unless you have allowed that tool in your settings. The server has no tool to cancel or
change a booking; reply to the confirmation email for that.

## Install

In Claude Code, add this repository as a plugin marketplace and install the plugin:

```text
/plugin marketplace add krusegit/kruseio-claude-plugin
/plugin install kruseio@kruseio
```

The same works from your shell:

```sh
claude plugin marketplace add krusegit/kruseio-claude-plugin
claude plugin install kruseio@kruseio
```

### Without the plugin

You can also add the server directly:

```sh
claude mcp add --transport http kruseio https://kruseio.com/mcp
```

## Example prompts

- "What services does Kruseio offer?"
- "When is Ragnar Kruse free for a consultation next week?"
- "Request a consultation with Kruseio on Thursday afternoon to talk about moving our servers to a private cloud."

## Other AI assistants

The server also works in ChatGPT, Claude.ai and the Claude apps. See
[kruseio.com/ai-assistants](https://kruseio.com/ai-assistants) for how to connect them.

## Privacy

The plugin itself collects nothing. When you send a consultation request or an application, the
details you give Claude (such as your name, email address and message) go to kruseio.com and are used
only to arrange the consultation or assess the application. See the
[privacy policy](https://kruseio.com/privacy#ai-assistants).

## Support

Questions about the plugin or the server: open an issue in this repository or get in touch through
[kruseio.com/consultation](https://kruseio.com/consultation).

## License

[MIT](LICENSE)
