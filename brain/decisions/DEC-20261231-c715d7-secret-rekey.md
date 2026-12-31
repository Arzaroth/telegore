# DEC-20261231-c715d7 Secret re-keying

**Kind** Rule

**Status** active

**Who** The agent followed Telegram’s forward secrecy protocol for secret chats.

**When** 2026-12-31

**What** Reuse the validated group, generate new exponents and verify shares and fingerprints on each exchange. Retain the original verification bytes. Prepare each service reply once and keep its place in the replay history. Activate a candidate key only after a commit or an authenticated message under it. Retire the previous key after ordered confirmation. During competing proposals use signed exchange ids. Start automatic rotation after 100 messages or a week of use. Delay another automatic attempt for a minute after an abort. Prepare replacement deletions when encrypting text and count both against the history limit.

**Why** Server updates can arrive late or out of order. An unauthenticated header must never select a new sending key. The initiator must still be able to read a delayed reply until the peer switches. Preparing replacements early lets both sides replay deleted text as a deletion after wiping the previous key. A delay avoids a request loop if the peer declines.

**Where** `src/secret/*.blood`, `src/client/secret.blood`, `src/mtproto/message.blood`

**Tests** `src/secret/rekey_tests.blood` exercises both roles, trigger thresholds, lost commits, conflicting proposals and invalid packets.

**Evidence** [Telegram forward secrecy](https://core.telegram.org/api/end-to-end/pfs) and [sequence numbers](https://core.telegram.org/api/end-to-end/seq_no).

**Revisit** When saving and restoring chat state.
