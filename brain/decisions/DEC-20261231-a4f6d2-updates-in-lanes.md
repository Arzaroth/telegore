# DEC-20261231-a4f6d2 Updates in lanes, once and in order

**Kind** Rule

**Status** active

**Who** The agent chose this while writing the update stream.

**When** 2026-12-31

**What** `Client.next` is the only way to hear updates. A part without a network counts each lane, drops repeats, holds what comes early for half a second and says which lane to ask Telegram about. Replies to the client's own calls are counted too. The place given to the program is what it took, not what arrived. Only an answer from Telegram ends a question to it, and one that leads nowhere is asked again after five seconds. What Telegram dropped is an error said once.

**Why** Telegram promises neither order nor delivery, and tells the results of a call only in its reply. A program that saves its place too early would lose updates, and one that is not told about a loss would trust an incomplete history. Without a network the order can be tested with every kind of gap.

**Where** `src/client/feed.blood`, `src/client/updates.blood`, `src/client/place.blood`, `src/client/client.blood`, `src/client/client_tests.blood`, `src/client/error.blood`, `src/client/messages.blood`, `src/client/groups.blood`, `src/client/history.blood`, `src/client/sign_in.blood`, `src/mtproto/exchange.blood`, `src/mtproto/session.blood`, `src/mtproto/session_tests.blood`, `src/mtproto/server_tests.blood`, `examples/echo.blood`

**Tests** `src/client/feed_tests.blood` plays gaps, repeats and 300 random orders. `src/client/updates_tests.blood` does it with a server, a broken connection and a silent one.

**Evidence** https://core.telegram.org/api/updates

**Revisit** When a program needs updates from several threads, or gets more than one connection can carry.
