# Trust

The core has [no dependencies](../decisions/DEC-20261230-5d03b1-own-library.md)
besides Blood's standard library, which provides the hashes, random bytes and
sockets. What it adds is small enough to read.

## Secure WebSocket

The [optional provider](../features/calls.md#secure-websocket) uses Blood’s
unaudited TLS package. It verifies the chain, time and DNS name against
application-supplied trust anchors. It does not check revocation. A custom
address changes where the socket connects. It cannot replace the expected
name. A failed handshake ends the connection before any HTTP request.
MTProto still verifies Telegram’s own keys inside the resulting stream.

## Secrets

AES and the 2048-bit arithmetic [take the same time whatever the secret](../decisions/DEC-20261230-c94f17-constant-time.md).
AES works on bit planes instead of tables, and a power reads its whole table at
every step. The compiler can undo this, and once did: it turned a careful choice
between two numbers into a jump. So the timing is
[measured in the built program](../decisions/DEC-20261231-b6d904-measure-the-build.md)
with `mise run timing`, which finds no difference any more. That is no proof that there
is none.

With [temporary keys](../decisions/DEC-20261231-f66475-temporary-keys.md), the
permanent key protects only a binding proof. This proof uses MTProto 1.0 and
covers the temporary session, both keys’ ids, a nonce and the expiry. The enclosing
MTProto 2.0 request uses the temporary key and the same message id. The identity
retains the permanent salt. No temporary key enters the saved identity.

For a [secret chat](../features/secret-chats.md) the two devices agree on
their own key. Telegram carries the public shares. Both people must compare
the verification bytes independently to detect substitution. The message key
covers all padding. The recipient checks it before decoding any inner field.

[Key rotation](../decisions/DEC-20261231-c715d7-secret-rekey.md) reuses the
validated group and generates new shares. Only an authenticated packet
can activate a candidate key. The previous key can cover a gap until the
switch is confirmed in order. The chat wipes retired key storage and
keeps the original verification bytes. A prepared deletion in the replay
cache carries ciphertext, so the chat can resend it after key retirement.

## The server

- Its public key is one of [those Telegram publishes](../../src/crypto/rsa.blood),
  or one the program adds for a server of its own.
- The prime of a key exchange has to be the one Telegram has always sent, which the
  tests prove safe, or pass a test of its own. Weak generators and shares are
  refused.
- The numbers for a password check are held to the same rules, before the password is
  used.
- The CDN gets keys of its own, and what it serves is checked against
  [hashes from elsewhere](../decisions/DEC-20261231-5f2a90-cdn-is-not-trusted.md).
- The message key of each packet is checked before anything in it is read. Packets of another
  session, repeated ones and those of the wrong direction are refused.
- Sizes are checked before memory is taken. A packed reply may not grow over 64 MiB
  and values may not nest deeper than 100.

## Tests

Cryptography is compared with FIPS 197, OpenSSL and Python. The pretend server in
the tests does the server's half of the key exchange with its own key. The bytes
the API is tested with come from the schema, not from the code under test.

## Sources

- [src/mtproto/binding.blood](../../src/mtproto/binding.blood)
- [src/crypto/aes.blood](../../src/crypto/aes.blood)
- [src/crypto/bignum.blood](../../src/crypto/bignum.blood)
- [bench/timing.blood](../../bench/timing.blood)
- [src/client/password.blood](../../src/client/password.blood)
- [src/mtproto/handshake.blood](../../src/mtproto/handshake.blood)
- [src/mtproto/message.blood](../../src/mtproto/message.blood)
- [src/mtproto/session.blood](../../src/mtproto/session.blood)
- [src/mtproto/server_tests.blood](../../src/mtproto/server_tests.blood)
