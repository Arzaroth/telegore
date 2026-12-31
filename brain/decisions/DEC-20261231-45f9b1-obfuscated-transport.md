# DEC-20261231-45f9b1 Obfuscated transport

**Kind** Rule

**Status** active

**Who** The maintainer asked for the remaining transports after 0.1.0.

**When** 2026-12-31

**What** Keep direct TCP as the default. Obfuscated TCP and MTProxy set up two AES-CTR streams per socket. A 16-byte proxy secret selects intermediate framing. A 0xdd prefix selects padded intermediate. Reject unknown formats before dialing. Keep the route in Options, including when a client reconnects or visits another data centre.

**Why** The greeting counts towards the outgoing stream. A read may return half a frame or several at once, so each byte must pass through its stream once. A proxy needs the destination in the greeting. A direct fallback would unexpectedly reveal the destination to the network.

**Where** `src/net/obfuscated.blood`, `src/net/obfuscated_tests.blood`, `src/net/link.blood`, `src/net/link_tests.blood`, `src/client/client.blood#Transport`, `src/client/client_tests.blood`

**Tests** `src/net/obfuscated_tests.blood` compares both directions with OpenSSL AES-256-CTR using a counting byte source, including split reads, two writes and a padded error. The client tests cover the test data centre offset and refusal of unusable random bytes.

**Evidence** [Telegram’s transport specification](https://core.telegram.org/mtproto/mtproto-transports#transport-obfuscation) defines the greeting and the proxy key derivation.

**Revisit** When Telegram adds a transport or changes its proxy secret formats.
