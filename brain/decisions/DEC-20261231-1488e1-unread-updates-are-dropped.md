# DEC-20261231-1488e1 Unread updates are dropped

**Kind** Rule

**Status** active

**Who** The agent chose this while building ramgram, a program that only sends.

**When** 2026-12-31

**What** Until a program calls `Client.follow` or `Client.next`, the client throws updates away as they arrive. It looks at them only to notice that someone scanned a QR code. While `Client.follow` waits for the state to start from, it keeps them.

**Why** Telegram tells every connection what happens in the account, also one that only sends files. The client kept all of it for a call that never came, so its memory grew without end. Asking Telegram for silence would need a wrapper around every call.

**Where** `src/client/updates.blood`, `src/client/client.blood`

**Tests** `src/client/updates_tests.blood` checks that nothing is left after a call, and that what comes while the state is on its way is heard. `src/client/qr_tests.blood` scans a code.

**Evidence** https://core.telegram.org/api/invoking

**Revisit** When a program needs to know what happened before it asked.
