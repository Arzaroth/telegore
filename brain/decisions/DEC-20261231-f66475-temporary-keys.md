# DEC-20261231-f66475 Temporary keys

**Kind** Rule

**Status** active

**Who** The agent applied Telegram’s protocol and chose the renewal policy.

**When** 2026-12-31

**What** Opt into temporary authorization keys with `Options.temporary_keys`. Keep the permanent key in the identity and use it only to prove the binding. Keep each temporary key in memory for up to a day. Renew it before expiry or when Telegram forgets it. Never replay a call of unknown outcome across keys.

**Why** An exposed permanent key should not decrypt earlier traffic. A fresh key starts a fresh session, so reusing a request id there cannot prevent duplicate side effects.

**Where** `src/mtproto/handshake.blood`, `src/mtproto/session.blood`, `src/mtproto/binding.blood`, `src/mtproto/exchange.blood`, `src/client/client.blood`, `src/client/temporary.blood`, `src/client/error.blood`

**Tests** `src/mtproto/binding_tests.blood`, `src/mtproto/server_tests.blood`, `src/client/temporary_tests.blood`

**Evidence** [Temporary keys](https://core.telegram.org/api/pfs), [the binding message](https://core.telegram.org/method/auth.bindTempAuthKey) and [MTProto 1.0](https://core.telegram.org/mtproto/description_v1).

**Revisit** When Telegram changes how a key is bound or guarantees duplicate suppression across keys.
