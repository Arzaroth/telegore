# DEC-20261231-919a6d WebSocket

**Kind** Rule

**Status** active

**Who** The maintainer requested the remaining transports after 0.1.0.

**When** 2026-12-31

**What** Offer plain WebSocket as an explicit transport. Upgrade the chosen socket to the binary subprotocol, then send the obfuscation greeting in a masked binary frame. Feed only data bytes to the existing bidirectional stream. Bound the HTTP response and discard neither a partial frame nor bytes following the upgrade.

**Why** Telegram splits packets across WebSocket messages and can combine several in one message. Ping, pong and close frames belong to the socket and must leave both MTProto counters alone. The library stays in Blood with no dependencies. Secure WebSocket requires a TLS implementation and a different endpoint.

**Where** `src/net/websocket.blood`, `src/net/websocket_tests.blood`, `src/net/link.blood`, `src/net/link_tests.blood`, `src/client/client.blood#Transport`, `src/client/client_tests.blood`, `src/client/away.blood`

**Tests** `src/net/websocket_tests.blood` checks the RFC handshake, masked writes, lengths and fragmentation against a local server. `src/client/client_tests.blood` exercises the client route.

**Evidence** [Telegram’s WebSocket transport](https://core.telegram.org/mtproto/transports#websocket) and [RFC 6455](https://www.rfc-editor.org/rfc/rfc6455).

**Revisit** When the library can use a verified TLS connection or the endpoint changes.
