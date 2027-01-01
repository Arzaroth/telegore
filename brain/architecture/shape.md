# Shape

Each part knows only the ones below it.

| Part | Does | Touches the outside |
| --- | --- | --- |
| `src/client/` | connects, calls, waits, reconnects, moves files, sends and reads messages, follows updates | yes |
| `src/secret/` | agrees on peer keys and orders encrypted messages | only asks for random bytes |
| `src/format/` | turns Markdown and HTML into Telegram's text and back | no |
| `src/net/` | frames TCP and WebSocket traffic and handles obfuscation and MTProxy | yes |
| `wss/` | optionally implements the TLS service for secure WebSocket | DNS, clock, random bytes and a DNS refresh thread |
| `src/mtproto/` | agrees on keys, binds temporary ones, seals packets, tracks unanswered calls | only asks for random bytes |
| `src/api/` | the types and methods of Telegram, generated | no |
| `src/tl/` | writes and reads values as bytes | no |
| `src/crypto/` | AES-256, 2048-bit numbers, RSA padding, factoring | only asks for random bytes |

The protocol [never sends and never waits](../decisions/DEC-20261230-a6c20e-protocol-without-io.md).
An `Exchange` outlives its connection and even its key.
It retires pending calls before the client tries to replace an expired key.
It takes what arrived and the time, and gives back packets to send and the
moment it next has something to do. That lets a test play hours of protocol in no
time, and lets another program bring its own network.

A program asks for `telegore.Network`, which includes networking, polling, the clock,
random bytes and services for DNS and TLS. The default TLS layer refuses secure connections.
The [optional provider](../features/calls.md#secure-websocket) takes roots from
the application. The core never touches files, so what to do with an
[identity](../glossary.md) is up to the program.

The examples and benchmarks are packages of their own, since a program that depends on
the library must grant whatever its package asks for. So is `tools/tlgen`, apart from the
rest. It has to run while `src/api/` does not
compile.

## Sources

- [src/client/client.blood](../../src/client/client.blood), the call loop
- [src/mtproto/exchange.blood](../../src/mtproto/exchange.blood), the protocol seen from the client
- [src/net/link.blood](../../src/net/link.blood), packets on a socket
- [src/net/obfuscated.blood](../../src/net/obfuscated.blood), the greeting and streams for each direction
- [src/net/websocket.blood](../../src/net/websocket.blood), the upgrade and binary framing
- [package.blood](../../package.blood), what the library may touch
