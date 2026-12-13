# Sonny for Claude

Work your [Sonny](https://www.usesonny.com) customer support inbox from Claude. See who is waiting, draft and send replies, add internal notes, and keep your help center up to date, all inside your connected Sonny workspace.

## What's included

- **Sonny connector**: Sonny's MCP server at `https://www.usesonny.com/api/mcp`. It covers conversations, contacts, help center articles, tags and reports.
- **inbox-triage**: lists who has waited longest and what each person needs, and suggests the next step. It changes nothing unless you ask.
- **customer-replies**: drafts replies grounded in the conversation and your help center. It sends only when you say so, and never overwrites a newer customer message.
- **help-center**: writes and updates help articles as drafts, and publishes only when you ask.

## Setup

1. Install the plugin. In Claude Code, run:

   ```
   /plugin install sonny --marketplace usesonny/sonny-claude-plugin
   ```

2. Open the Sonny connector and click **Connect**.
3. Sign in to Sonny, review the requested permissions and choose the workspace to connect.

You need an existing Sonny account. Access follows your workspace role and the channels you can see, and you can revoke it at any time in Sonny under **Settings → Developer**. There is no client ID or secret to copy, because Sonny registers the connection automatically.

## Try asking

- "Who's waiting longest in Sonny?"
- "Summarize the open email conversations and suggest replies."
- "Draft a reply to the latest message from Alex. Don't send it."
- "Turn this conversation into a help article draft."

## Links

- [Sonny MCP guide](https://www.usesonny.com/docs/mcp)
- [Privacy policy](https://www.usesonny.com/privacy)
- [Terms](https://www.usesonny.com/terms)
- Support: support@usesonny.com
