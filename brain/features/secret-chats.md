# Secret chats

This is an experimental interface for new MTProto 2.0 chats. Key rotation,
restart recovery and attachment handling are still on the [roadmap](../../ROADMAP.md).
Use a test account.

## Start a chat

Start [following updates](updates.md) before requesting a chat. Call
`client.follow(.None)` for a new stream or pass a saved place. Until then,
the client can [drop an immediate confirmation](../decisions/DEC-20261231-1488e1-unread-updates-are-dropped.md).

- The initiator calls `Client.request_secret(user)` with an addressable user.
  Keep the resulting `Pending` for the `Encryption` update whose completed chat
  matches `pending.id()`. Pass it to `client.finish_secret(move pending, chat)`.
  Use `Pending.close(move pending)` if the request ends another way.
- The other device receives an `Encryption` update with a requested chat.
  Show who asked and wait for consent. Call `Client.discard_secret(id)` to
  decline. To accept, keep the `Acceptance` from `client.prepare_acceptance(request)`
  while sending `client.call(acceptance.call())`. Finish with
  `client.confirm_secret(move acceptance, answer)`. If the reply is lost, keep
  that same acceptance for a matching completed chat update. Preparing again
  generates a different key. Use `Acceptance.close(move acceptance)` to give up.
- Each device gets a linear `telegore.secret.Chat`. Compare all 36 bytes from
  `chat.verification()` over a trusted, independent channel. If they differ,
  discard the chat. The fingerprint exchanged with Telegram is only a sanity check.

## Exchange messages

Prepare a service call with `chat.notify_layer()`, then send it with
`client.call`. For text, prepare `chat.text("hello", 0)`. The second argument is
the lifetime in seconds. Zero disables expiry. The application must enforce
the lifetime on messages it displays and stores. Send one call at a time,
keeping the exact call for retries.

Pass the message in a `NewEncryptedMessage` update to `chat.receive(message)`.
A duplicate gives `None`. Plain text gives its authenticated random id, lifetime and
text. A layer announcement reports the peer's layer. Flagged messages, including
silent messages and those that suppress previews, keep their flags in `Other`.
These and other supported envelopes
give the authenticated inner bytes for the application to interpret using the
[secret chat schema](https://core.telegram.org/schema/end-to-end).

An acknowledgement of an unsent message closes the session even across a gap.
A gap gives the first and last missing wire sequence numbers. Hold the packet
and try it again after the missing ones. A parity violation or impossible
acknowledgement closes the local session. Discard it on Telegram as well.
A discarded chat update ends the local chat. Release its state with
`Chat.close(move chat)`. The cloud identity cannot restore this state.

## Sources

- [Decision](../decisions/DEC-20261231-4e96ca-secret-chats.md)
- [Client operations](../../src/client/secret.blood)
- [Agreement](../../src/secret/agreement.blood)
- [Message order](../../src/secret/messages.blood)
- [Optional fields](../../src/secret/fields.blood)
- [Packet protection](../../src/secret/packet.blood)
