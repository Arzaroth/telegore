# DEC-20270101-61bab2 Secure WebSocket

**Kind** Rule

**Status** active

**Who** The agent followed the maintainer’s choice of a Blood client with a dependency-free core.

**When** 2027-01-01

**What** Add an explicit secure WebSocket route. Use Telegram’s data centre hostname for DNS, SNI, certificate verification and the HTTP Host field. A socket address override changes only the destination. Select the test path from the actual identity. Wait for TLS verification before the HTTP request. Carry the entire WebSocket stream, including its control frames, over that connection. Keep TLS state per link and discard it on close. During renewal, try the active address once. After a failure, allow one pending DNS lookup per link and retain it across timeouts. Close joins that worker.

**Why** Telegram requires the domain form of the URI over TLS. Sending a plain HTTP request on a failed negotiation would expose the request. The core uses a service that fails closed by default. An optional application module provides TLS 1.3 with Blood’s first-party package. Only applications opting into this module need to grant that package access to the operating system trust store. Blood 0.0.28 cannot fetch a workspace member whose dependency is the repository root, so the module also builds directly in an application with a fetched core.

**Where** `src/net/*.blood`, `src/client/client.blood`, `src/client/temporary.blood`, `src/client/*tests.blood`, `workspace.blood`, `package.lock`, `wss/*.blood`

**Tests** `src/net/secure_tests.blood` covers routing, buffering, masked frames, closure and a missing provider. `wss/provider_tests.blood` checks name validation, records, DNS and stale connections. The other network tests provide the default layer explicitly.

**Evidence** [Telegram transport URIs](https://core.telegram.org/mtproto/transports#tls-uri-format), [WebSocket](https://www.rfc-editor.org/rfc/rfc6455), [Blood TLS](https://github.com/anomalyco/blood/tree/v0.0.28/pkg/tls).

**Revisit** When Blood can fetch a dependency at the workspace root or supplies a standard TLS service.
