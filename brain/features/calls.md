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

## Secure WebSocket

Use the development version of Telegore. Version 0.1.0 predates this
transport. The core has no TLS dependency. Its default `telegore.net.NoTls`
layer returns `TlsUnavailable` for this route. Programs using the other
transports can keep `needs { telegore.Network }` on `main`. Tests that
supply network services explicitly can use `telegore.net.NoTls` and
`telegore.net.NoLookup` for transports that do not use TLS.

For WSS with Blood 0.0.28, include [provider.blood](../../wss/provider.blood)
from the same revision in your application's source directory. The file
declares `namespace wss`. Blood cannot fetch the `wss` workspace member
separately because it depends on the repository root. Add the first-party
package with `blood pkg add tls --caps Fs`. The application needs `.Net`,
`.Clock`, `.Random`, `.Scheduler` and `.Fs` for this example. The scheduler
runs a DNS refresh if a key renewal fails. File access covers the system
trust store. The grant to Telegore stays unchanged.

```blood
namespace consumer

pub fn main() needs { std.sys.Net, std.sys.Poll, std.sys.Clock, std.sys.Random, std.sys.Dns, std.sys.Threads, std.sys.TlsRoots } fails { tls.Error, telegore.Error } {
    let roots = tls.TrustStore.system()?
    provide { tls.Unaudited, wss.Lookup, wss.Provider(roots) } {
        let options = telegore.Options { api_id: 1, testing: true, transport: .SecureWebSocket }
        let client = telegore.Client.connect(options, .None)?
        defer telegore.Client.close(move client)
        let _ = client.call(telegore.api.help.GetConfig {})?
    }
}
```

The provider uses Blood's experimental [TLS 1.3 implementation](https://github.com/anomalyco/blood/tree/v0.0.28/pkg/tls).
Use it for testing. Keep the provider in scope until every client using it
has closed. Each link has its own TLS session. The provider verifies the
server name before the upgrade and never retries over plaintext.

The [data centre name](https://core.telegram.org/mtproto/transports#tls-uri-format)
sets the certificate name, SNI and Host header. The provider uses the first
usable DNS answer on port 443. `Options.address` or `Options.centres` can
supply an address and port instead. The restored identity selects the data
centre and the path, `/apiws_test` for test accounts or `/apiws` for production.
A data centre without a defined web hostname gives `NoSuchCentre`. DNS at
initial connection and reconnect is synchronous. Temporary key renewal reuses
the connected address once and establishes a new TLS session. After failure,
the next attempt refreshes DNS within its remaining budget. A pending
lookup stays with the link for the next attempt. Closing a link waits for
any outstanding system lookup to finish.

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

- [Secure WebSocket](../decisions/DEC-20270101-61bab2-secure-websocket.md)
- [TLS service](../../src/net/secure.blood)
- [TLS provider](../../wss/provider.blood)

- [src/client/temporary.blood](../../src/client/temporary.blood)
- [src/client/client.blood](../../src/client/client.blood)
- [src/client/error.blood](../../src/client/error.blood)
- [src/client/centre.blood](../../src/client/centre.blood)
- [src/mtproto/exchange.blood](../../src/mtproto/exchange.blood)
- [src/mtproto/session.blood](../../src/mtproto/session.blood)
