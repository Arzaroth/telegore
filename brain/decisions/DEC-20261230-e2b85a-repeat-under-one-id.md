# DEC-20261230-e2b85a A repeated call keeps its id

**Kind** Rule

**Status** active

**Who** The agent applied the protocol.

**When** 2026-12-30

**What** After a broken connection send unanswered calls again with the message ids they had. Give a call a new id only when the server says it did not accept the old one.

**Why** The server runs a message id only once. With a new id, a message whose reply got lost would be sent twice.

**Where** `src/mtproto/session.blood#Session.repeat`, `src/mtproto/exchange.blood#Exchange.reconnected`

**Tests** `src/mtproto/session_tests.blood` covers ids and `src/client/client_tests.blood` a connection that drops before the reply.

**Evidence** https://core.telegram.org/mtproto/description describes message ids.

**Revisit** When calls are kept across restarts of the program.
