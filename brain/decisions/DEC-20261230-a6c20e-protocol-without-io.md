# DEC-20261230-a6c20e The protocol does no I/O

**Kind** ADR

**Status** active

**Who** The agent chose it.

**When** 2026-12-30

**What** Code under `src/mtproto` takes bytes and the time and returns bytes. `src/net` moves them and `src/client` waits.

**Why** Tests can then play lost packets, wrong clocks and long waits exactly and at once. A program with its own event loop can use the protocol without the client.

**Alternatives** A client that reads and writes as it goes is shorter, but needs a network for every test.

**Consequences** The client has to pass on each packet and wake the exchange when it asks for it.

**Where** `src/mtproto/exchange.blood#Exchange`, `src/mtproto/session.blood#Session.receive`, `src/mtproto/message.blood`, `src/mtproto/handshake.blood`, `src/net/link.blood`, `src/tl/bare.blood`

**Tests** `src/mtproto/session_tests.blood`, `src/mtproto/handshake_tests.blood` and `src/net/link_tests.blood` cover each side alone. `src/mtproto/server_tests.blood` is the pretend server.

**Evidence** The session tests found that a message id was used twice after a clock correction.

**Revisit** When a second user of the protocol needs something else from it.
