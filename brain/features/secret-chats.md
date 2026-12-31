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

## Service actions

Use `chat.service(.Read { ids: [random_id] })` to prepare a read receipt.
The other actions are `Delete`, `Screenshot`, `FlushHistory`, `SetTtl`,
`Typing` and `Noop`. The identifiers are the random ids inside the
authenticated messages. Each outgoing list can have up to 4,096 ids. Incoming lists must fit the authenticated packet. Send the
resulting call like text. An incoming `Service` gives the random id and
the typed action. Apply these actions in order. The application tracks the
default lifetime, passes it to `text`, starts timers and erases expired
or deleted content, including saved calls and copies already queued for retry.

When deleting outgoing text, prepare the deletion even if the original is
still outstanding. A deletion or history flush removes the corresponding
text packets from the replay cache. On a subsequent request for one of
these positions, the chat sends a deletion using the original id and
counters. Keep the new deletion call too, in case the peer got the original.

## Recover missing messages

For every received packet, including a `Gap`, follow these steps.

1. Repeatedly call `chat.next_resend()` until it gives `None`. Send the
   call from each `Text` or `Service` replay through `client.call`.
   Keep that exact call until it succeeds. This works even if both peers
   detect gaps. An incoming `Resend` event is informational. The chat
   has already scheduled the requested calls.
2. Process the received item, if any. Then call `chat.next_buffered()`
   until it gives `None`, processing each item in order.
3. Call `chat.request_missing()`. Send and retain the returned service
   call, if any, using the same retry rules. It requests a missing range
   only once. A duplicate or another packet beyond the same hole does
   not need a second request.
4. If the service call succeeded but a replay fails to arrive by the
   application’s deadline, call `chat.retry_missing()` and send its
   result, if any. This gives the remaining gap a new request number.
   Repeating an already processed request would be ignored as a duplicate.

A `Gap` reports the first and last missing wire sequence numbers. The chat
holds the later messages in memory, up to 32 messages and up to 127
positions ahead. The history covers the newest 128 unacknowledged calls,
up to 8 MiB of packet data. If a new call would evict a requested replay,
`ReplayPending` asks the application to drain replays and try again.

`GapLimit`, `CannotResend` and `WrongSequence` close the local chat.
These cover an excessive gap, a request the history cannot satisfy,
wrong parity and impossible acknowledgements. Discard the chat on
Telegram as well. A discarded chat update ends the local chat. Release
its state with `Chat.close(move chat)`. The cloud identity cannot restore
this state.

## Sources

- [Decision](../decisions/DEC-20261231-4e96ca-secret-chats.md)
- [Client operations](../../src/client/secret.blood)
- [Agreement](../../src/secret/agreement.blood)
- [Service actions](../../src/secret/actions.blood)
- [Gap recovery](../../src/secret/recovery.blood)
- [Message order](../../src/secret/messages.blood)
- [Optional fields](../../src/secret/fields.blood)
- [Packet protection](../../src/secret/packet.blood)
