---
name: delete-message
description: Delete (revoke) one or more of your own sent WhatsApp messages for everyone, through WAHA. Only on an explicit request ("delete that message for everyone", "unsend the last two messages to <person>", "revoke what I sent in <group>"). Confirms the exact messages, works oldest first inside WhatsApp's ~60-hour window, uses the chat id the message is actually keyed under (the @lid gotcha), and verifies by re-reading the chat. Not for deleting a whole chat or other people's messages.
---

# Delete for everyone

Read the account profile first: [`references/profile.md`](../../references/profile.md).
Tools are `<gateway_server>__get_messages`, `<gateway_server>__waha_get` and
`<gateway_server>__waha_delete` (load them in one batch, or call through a toolbox
`call_tool`). `{session}` is the profile's session. If the server has no `waha_delete`, say so
and stop: there is no POST equivalent on WAHA Core.

## Rules

1. **Only on an explicit request from the user.** Never delete on your own initiative, to
   "fix" a send, or as part of another skill, unless the user asks for that deletion.
2. **Confirm the exact messages first.** Show each one (chat, time sent, first words, full
   message id) and get a yes. "The last message to X" is enough to pick it; still show what
   you picked. Several messages: list them all before deleting any.
3. **Window: about 60 hours** (2 days 12 hours) after sending. Past that WhatsApp refuses
   delete-for-everyone (only "delete for me" remains, which the other side never sees). Check
   each message's `timestamp`; if any is close to the limit, **delete the oldest first**. Tell
   the user up front about any message already outside the window.
4. **Own messages only** (`fromMe: true`). Revoking someone else's message in a group needs
   admin rights and is a different action: don't.

## Steps

1. **Find the messages.** `get_messages` on the chat (enough `limit` to reach them), keep
   `fromMe: true`. Take the **full serialized id** of each, e.g.
   `true_<chatId>_<msgId>` (groups: `true_<groupId>_<msgId>_<participant>`). A bare short
   id is not enough.
2. **Pick the chat id from the serialized id, not from the contact.** The `<chatId>` part of
   `true_<chatId>_<msgId>` is the id WhatsApp keyed the message under. In a 1:1 chat that is
   often the contact's `@lid`, not their `@c.us` number. Use exactly that one in the path.
3. **Confirm** (rule 2), then for each message, oldest first:
   `waha_delete /api/{session}/chats/<chatId>/messages/<full serialized id>`
   (URL-encode the ids if the tool does not). Pause a second or two between deletions.
4. **Verify each one.** The response (often `status: PENDING`) is not proof. Re-read the chat
   with `get_messages`: the message must be gone, or show as revoked (`type: revoked` /
   `protocolMessage`, empty body, depending on engine). Still there with its text → it
   failed; check step 2 and retry once with the other chat id form, then report.
5. **Log** each deletion where the profile's `log` says sends are logged (one record per
   message: time, chat, original message id, `action: delete-for-everyone`, verified yes/no).
   `log: none` → skip.
6. **Report** one line per message: chat, first words, deleted and verified, or why not.

## What the other side sees

- Their chat shows **"This message was deleted"** in place of the message. WhatsApp does not
  hide that something was there.
- If they already read it (blue ticks), it stays read; deletion does not unsend what they
  saw, and notification previews may already have shown the text.
- Media already downloaded on their phone may stay in their gallery.

## Gotcha: `@lid`-keyed 1:1 chats (found 2026-12-02)

For a DM whose messages are keyed by `@lid`, calling the path with the contact's `@c.us` chat
id returned `PENDING` but the revoke silently did nothing (the revoke's `remoteJid` did not
match the original message's). Calling it with the `@lid` chat id from the message's own
serialized id worked. Hence steps 2 and 4: take the chat id from the serialized id, and
always re-read the chat before reporting success.

---
From live use on 2026-12-02 (WAHA Core, NOWEB): revokes of own 1:1 messages; the `@c.us` path returned
`PENDING` without revoking, the `@lid` path (from the serialized id) revoked.
