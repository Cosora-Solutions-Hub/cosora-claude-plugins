# COSORA Mail for Claude Code

This plugin adds the production COSORA MAIL MCP server to Claude Code. It uses the same mailbox-specific OAuth login as the ChatGPT connector; it does not ask for a shared MCP token or Dovecot master password.

## Install

```text
claude plugin marketplace add Cosora-Solutions-Hub/cosora-claude-plugins
claude plugin install cosora-mail@cosora --scope user
```

Then run `/mcp`, choose `cosora_mail`, and select **Authenticate**. Claude Code opens the COSORA Mail sign-in page. Enter the email address and password of the one mailbox this connection should access. The password is submitted to COSORA's OAuth page and is not saved in plugin files.

The OAuth callback uses `http://localhost:4050/callback`. The COSORA OAuth server has this callback allowlisted for the public client `mailcow-chatgpt`; no client secret is used. The plugin requests `mail.read`, `mail.send`, and `offline_access`.

For another mailbox, add a separately named MCP connection and authenticate that connection using the other mailbox. For example:

```sh
claude mcp add --transport http --client-id mailcow-chatgpt --callback-port 4050 cosora_mail_support https://mail.cosorasolutions.com/mcp
```

Then run `/mcp`, choose `cosora_mail_support`, and select **Authenticate**. Each OAuth token is restricted to the mailbox that signed in. Do not paste mailbox or administrator passwords into chat or repository files.

## Available tools

- `list_mailboxes`: shows only the authenticated mailbox.
- `search_mail`, `read_mail`, `list_attachments`, and `download_attachment`: find and read mail for that mailbox.
- `send_mail`: send from that mailbox; ask Claude to send only when you intend to send a message.

## Troubleshooting

Run `/mcp` and check that `cosora_mail` is connected. If authorization expires, choose **Re-authenticate** and sign in again as the intended mailbox. Never replace the OAuth login with the Dovecot master credentials.