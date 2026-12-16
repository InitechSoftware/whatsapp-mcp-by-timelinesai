# Business API Inbox for WhatsApp

Manage your TimelinesAI WhatsApp Business API inbox from Claude: find the chats that need a reply, then reply, send approved templates, label, assign and close chats.

You need a WhatsApp Business API number connected to TimelinesAI. No number yet? You can set one up in TimelinesAI.

Built for sales and support teams that use TimelinesAI as their WhatsApp CRM and shared inbox.

What you can do
- Triage: list and search chats by open or closed, teammate, number or phone, find messages by their text, find chats from Meta click-to-WhatsApp ads, and read the history around any message.
- Act: reply in an open chat, send an approved template, start a conversation from a template, and react to messages. It can also delete internal comments and saved quick replies.
- Manage: add or remove labels, assign or unassign chats to teammates, rename, close and reopen chats.
- Collaborate: add internal comments (only your team sees them) and reuse saved quick replies.
- Measure: daily messaging volume, by country and pricing category.
- Stay in control: see your numbers, approved templates and team, and check delivery status and failure reasons for any message.

How it works
Sign in with your TimelinesAI account (OAuth, no API keys). Every action runs as you, under your TimelinesAI permissions. Claude reads your team's customer conversations to do this. Messages are real: recipients get real WhatsApp messages, so check what Claude is about to send. Template messages may be charged by Meta.

Before you start
- A TimelinesAI account with a WhatsApp Business API number connected.
- Free text only works while the 24-hour service window is open; otherwise use an approved template.
- WhatsApp only, not email or other messengers.

TimelinesAI is an independent product. It is not made by, affiliated with, or endorsed by WhatsApp or Meta.

## Install in Claude Code

```
/plugin install business-api-inbox-for-whatsapp --marketplace InitechSoftware/whatsapp-mcp-by-timelinesai
```

## Skills

- **get-started**: checks your connected WhatsApp Business API numbers and what to do if there are none.
- **needs-reply**: finds chats waiting for a reply, drafts answers and sends only after you say yes.

## Links

- [Documentation](https://timelines.ai/whatsapp-business-api-mcp)
- [Privacy notice](https://timelines.ai/whatsapp-business-api-mcp/privacy)
- Support: support@timelines.ai
