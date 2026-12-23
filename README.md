# toSend MCP server

The hosted [MCP](https://modelcontextprotocol.io) server for [toSend](https://tosend.com). It lets Claude, ChatGPT, Cursor or any MCP client work with a toSend account. There is nothing to install: you add one URL to your AI app and approve the connection in your toSend dashboard.

| Setting | Value |
|---|---|
| Server URL | `https://mcp.tosend.com/mcp` |
| Transport | Streamable HTTP |
| Authentication | OAuth. You sign in to toSend and choose the workspace and the permissions |

This repository holds the server's registry entry (`server.json`) and this guide. The server itself runs at `mcp.tosend.com`.

## What is toSend?

toSend is a transactional email service, in the same category as Postmark, Mailgun, SendGrid and Resend. It delivers the email your app sends, such as password resets, receipts and notifications. It also sends marketing email, such as newsletters, to people who opted in. You can send through the REST API, an SMTP relay, or the free FluentSMTP plugin on WordPress. toSend is built by WPManageNinja, the team behind FluentSMTP, FluentCRM and Fluent Forms.

[Website](https://tosend.com) · [Docs](https://tosend.com/docs/) · [MCP guide](https://tosend.com/docs/guide/mcp/) · [Pricing](https://tosend.com/pricing/)

## What you can ask

- "Is example.com verified? If not, which DNS records are missing?"
- "Did the password reset email to jane@example.com go out?"
- "Which addresses bounced this week?"
- "Create a client workspace for Acme and give it a sending key."

## Connect

**Claude (web and desktop).** Open Settings → Connectors → Add custom connector. Name it `toSend` and enter `https://mcp.tosend.com/mcp`.

**ChatGPT.** Open Settings → Apps & Connectors. Create a connector with the URL `https://mcp.tosend.com/mcp` and OAuth as the authentication.

**Claude Code.**

```bash
claude mcp add --transport http tosend https://mcp.tosend.com/mcp
```

Then run `/mcp` and choose Authenticate.

**Cursor** (`~/.cursor/mcp.json`).

```json
{
  "mcpServers": {
    "tosend": { "url": "https://mcp.tosend.com/mcp" }
  }
}
```

**VS Code** (`.vscode/mcp.json`).

```json
{
  "servers": {
    "tosend": { "type": "http", "url": "https://mcp.tosend.com/mcp" }
  }
}
```

Each app opens the toSend approval page the first time you use it.

## Permissions

You choose what the AI app may do when you approve the connection. The app sees only the tools its permissions allow. A read-only connection cannot change anything, and no connection can send email unless you grant "Send email".

Approving creates an admin key with exactly those permissions. The app never sees the key. To end the connection, delete that key on the API Keys screen in your dashboard.

## Tools

| Tool | What it does | Permission needed |
|------|--------------|-------------------|
| `get_account` | Get account | Any connection |
| `list_domains` | List sending domains | Domains: read |
| `get_domain` | Get a domain and its DNS records | Domains: read |
| `add_domain` | Add a sending domain | Domains: write |
| `delete_domain` | Delete a sending domain | Domains: write |
| `list_emails` | List sent emails | Email logs: read |
| `get_email` | Get one sent email | Email logs: read |
| `send_email` | Send an email | Send email |
| `list_inboxes` | List inboxes | Inbox: read |
| `list_threads` | List conversations | Inbox: read |
| `search_threads` | Search conversations | Inbox: read |
| `get_thread` | Read a conversation | Inbox: read |
| `set_thread` | Update a conversation | Inbox: write |
| `add_note` | Add an internal note | Inbox: write |
| `list_rules` | List inbox rules | Inbox: read |
| `set_rule` | Create or change an inbox rule | Inbox: write |
| `delete_rule` | Delete an inbox rule | Inbox: write |
| `create_draft` | Save a draft | Inbox: write |
| `send_draft` | Send a draft | Inbox: send + Send email |
| `reply_to_thread` | Reply in a conversation | Inbox: send + Send email |
| `send_from_inbox` | Send a new message from an inbox | Inbox: send + Send email |
| `list_suppressions` | List suppressed addresses | Suppressions: read |
| `remove_suppression` | Remove a suppressed address | Suppressions: write |
| `list_webhooks` | List webhooks | Webhooks: read |
| `create_webhook` | Create a webhook | Webhooks: write |
| `update_webhook` | Update a webhook | Webhooks: write |
| `delete_webhook` | Delete a webhook | Webhooks: write |
| `list_sending_keys` | List sending API keys | Sending keys: read |
| `create_sending_key` | Create a sending API key | Sending keys: write + Send email |
| `delete_sending_key` | Delete a sending API key | Sending keys: write |
| `list_teams` | List client workspaces | Teams: read |
| `create_team` | Create a client workspace | Teams: write |
| `update_team` | Rename or suspend a client workspace | Teams: write |
| `send_feedback` | Send feedback to toSend | Any connection |

Tools that delete, overwrite or send are marked as destructive, so your AI app can ask you before it runs them. The API calls a workspace a team, so some tools take a `team_id`.

## Other ways to use toSend from code

Official SDKs: [Node.js](https://github.com/tosend/tosend-node), [Python](https://github.com/tosend/tosend-python), [Go](https://github.com/tosend/tosend-go), [PHP](https://github.com/tosend/tosend-php) and [Laravel](https://github.com/tosend/tosend-laravel). The [API reference](https://tosend.com/docs/api/introduction/) covers the REST API, and the [SMTP guide](https://tosend.com/docs/guide/smtp/) covers the relay.

## Support

Email support@tosend.com, or see the [MCP guide](https://tosend.com/docs/guide/mcp/) for troubleshooting.
