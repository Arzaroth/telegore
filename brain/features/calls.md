# Calls

`Client.call` sends a method and waits for its reply. `Client.start` sends without
waiting and returns a ticket for `Client.wait`, so several calls can travel
together. The type of the reply follows from the method.

The first call of a connection carries an introduction: the API layer, the `api_id`
and the names from `Options`.

For a [secret chat attachment](secret-chats.md#encrypted-attachments),
send the call from `chat.file` through `client.call`. Pass the result to
`chat.confirm_file` before saving the confirmed state. This lets a later
resend use the server’s file reference.

## Connection

`Options.transport` defaults to direct TCP. With `.Obfuscated`, the same data
centre gets a fresh 64-byte greeting on every connection. With `.MtProxy` the
proxy address takes precedence over direct addresses. The greeting names the
target data centre, adding 10,000 for a test account. A restored identity supplies
the data centre and the choice of test or production servers.

With `.WebSocket` the client asks for the binary subprotocol at `/apiws` over
plain HTTP. The built-in addresses use port 80. A supplied address or data centre
keeps its port. The client checks the response before sending the obfuscation
greeting. A packet can span several frames, and a frame can carry several packets.
[Control frames](../decisions/DEC-20261231-919a6d-websocket.md) stay outside the
MTProto stream. After sending the upgrade request the client waits up to ten seconds for
the response headers, with an 8 KiB limit. Pong and close replies can go out immediately.
If a reply would block, the client waits only until the receive deadline and
retires the link on timeout.

Reconnections, sign-in moves and file transfers keep the route. An unsupported
proxy secret format fails before the connection opens. The [transport](../decisions/DEC-20261231-45f9b1-obfuscated-transport.md)
wraps the ordinary MTProto exchange and leaves its authentication checks in place.
A failed write may have sent only part of a frame. The link then refuses further
reads and writes. The client must reconnect before sending again.

## Temporary keys

With `Options.temporary_keys` the first API call waits for a successful binding.
The client tries a rejected proof once more for `ENCRYPTED_MESSAGE_INVALID`,
then surfaces the refusal so the program can decide whether to start a new sign-in.
It never silently replaces the saved identity. The client requests a day and
retires the key on use in the last minute or on transport error 404. In either
case the client records uncertain outcomes before trying to bind again. The
next operation that needs a live session starts renewal. The dial, WebSocket
upgrade and handshake waits share the remaining receive budget. The first
call under the replacement key carries the introduction.

An ordinary reconnect keeps the key and request ids. A [new key](../decisions/DEC-20261231-f66475-temporary-keys.md)
keeps replies already received and calls Telegram asked to postpone. In-flight
calls end with `KeyExpired`, since the server might have run them. The update
stream checks for gaps as it does after a disconnect.

## Secret chats

[Secret chat calls](secret-chats.md) use the ordinary cloud connection to
transport packets encrypted separately between two devices. Keep the generated
call until delivery is confirmed. Preparing another call uses a new random id
and the next sequence number. If an acceptance reply is lost, the prepared
acceptance still holds the agreed key for a matching update.
Drive [rotation](secret-chats.md#rotate-the-key) with `Chat.next_rekey` on
a timer and after delivery. Send each returned service call in sequence
through the same client, keeping it until acknowledged.

## When something goes wrong

- **Broken connection.** The client connects again, waiting longer each time, and
  sends the unanswered calls [under the ids they had](../decisions/DEC-20261230-e2b85a-repeat-under-one-id.md).
  After `Options.reconnects` tries it gives up.
- **Silence.** After `Options.quiet_seconds` without a word, the client asks whether anyone
  is there and connects again when nobody is.
- **Flood wait.** A refusal such as `FLOOD_WAIT_5` is waited out when it asks for at most
  `Options.patience_seconds`. A longer one is returned as an error, since the program
  knows better than the library what to do with an hour.
- **No answer.** `TimedOut` after `Options.timeout_seconds`. The call may still have
  been carried out.
- **Wrong clock.** Message ids carry the time. When the server refuses one, the client
  takes the server's time and sends again.

When signing in leads to another data centre while other calls wait for an answer, it
fails with `CallsPending` and stays. Asking them again there could carry them out twice.

A download that is stopped forgets the calls it still waits for. Their answers are
ignored when they come.

Whatever Telegram says unasked is kept for [`Client.next`](updates.md).

## Sources

- [src/client/temporary.blood](../../src/client/temporary.blood)
- [src/client/client.blood](../../src/client/client.blood)
- [src/client/error.blood](../../src/client/error.blood)
- [src/client/centre.blood](../../src/client/centre.blood)
- [src/mtproto/exchange.blood](../../src/mtproto/exchange.blood)
- [src/mtproto/session.blood](../../src/mtproto/session.blood)
