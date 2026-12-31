# DEC-20261231-5f2a90 The CDN is not trusted

**Kind** Rule

**Status** active

**Who** The agent applied Telegram's description of its CDN.

**When** 2026-12-31

**What** Check every byte from the CDN against hashes that came from the data centre with the original, before decrypting it. Without a matching hash, fail. Tell the CDN nothing about the user or the device, and accept only the keys that Telegram names for it. Its connections are never mixed up with those of the user, even under the same number. A copy of unknown size is only complete when the original has no hash after it.

**Why** The CDN runs on machines of other companies. Whoever controls one could otherwise change a file, or learn who reads it.

**Where** `src/client/download.blood`, `src/client/away.blood`, `src/crypto/rsa.blood`, `src/mtproto/server_tests.blood`

**Tests** `src/crypto/rsa_tests.blood` reads a key. `src/client/cdn_tests.blood` changes a byte, leaves out a hash, forgets a key, lets a token expire, cuts a file short and uses the number of another data centre.

**Evidence** https://core.telegram.org/cdn

**Revisit** When Telegram changes how its CDN is checked.
