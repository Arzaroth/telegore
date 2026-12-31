# DEC-20261231-b3bd82 Save secret chat state

**Kind** Rule

**Status** active

**Who** The agent followed the library’s caller-owned storage model.

**When** 2026-12-31

**What** Seal pending requests, prepared acceptances and established chats with Blood’s AES-256-GCM and a fresh random 12-byte nonce. The application supplies a dedicated 32-byte storage key and an expected account, chat and revision. Authenticate those values, the record type and the format version. Verify before decoding. Keep the active and transitional keys, original verification, counters, prepared calls, pending replies and buffered messages together. Preserve elapsed rotation time across a change of monotonic clock. Let the application own storage, revision freshness and exclusive access.

**Why** A restart can otherwise assign the same sequence number twice or lose the ability to finish an exchange. An older valid snapshot is still authentic. Only the application knows which revision it last committed. Keeping old snapshots or their keys may also keep retired chat keys recoverable. A wall clock that went backwards should make a rotation due without cancelling the delay following a rejected proposal.

**Where** `src/secret/*.blood`

**Tests** `src/secret/state_tests.blood` checks an independent AES-GCM envelope, every byte of a saved chat, wrong contexts, restart during agreement and rotation, queued calls, ordering, memory allocation and simulated reboots.

**Evidence** [GCM](https://csrc.nist.gov/pubs/sp/800/38/d/final), [Telegram sequence numbers](https://core.telegram.org/api/end-to-end/seq_no), [key rotation](https://core.telegram.org/api/end-to-end/pfs).

**Revisit** When saving encrypted file calls or introducing a new snapshot version.
