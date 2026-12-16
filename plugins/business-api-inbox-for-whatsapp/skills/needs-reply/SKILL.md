---
name: needs-reply
description: Find WhatsApp Business API chats that are waiting for a reply and help answer them. Use when the user asks what needs a reply, who is waiting, or to catch up on their WhatsApp inbox.
---

# Who needs a reply

1. List open chats with `waba_list_chats`, using `closed: false` and `with_msg: true`. If the user names a teammate or a number, filter by it.
2. Keep the chats whose last message came from the contact.
3. Show them with the longest wait at the top: contact, last message, how long ago, teammate assigned, and whether the 24-hour service window is still open.
4. Say how many open chats you checked. If more pages remain, say that too and offer to continue or to narrow by teammate or number. Do not report that nothing needs a reply when only part of the list was checked.
5. Offer draft replies. Where the window is closed, suggest an approved template from `waba_templates`, and note that Meta may charge for templates.
6. Show the exact text and recipient, and send only after the user says yes.
