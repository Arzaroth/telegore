# DEC-20261231-5d92b8 Messages keep Telegram's types

**Kind** Rule

**Status** active

**Who** The agent chose this while writing the message functions.

**When** 2026-12-31

**What** The functions for messages, chats and bots take addresses and return Telegram's own message, user and chat types. `Outgoing` is the only new type for content. What is missing in small groups fails with `Unsupported` before anything is sent.

**Why** A second set of types would hide fields and age with every layer. The generated ones are complete and work with every method.

**Where** `src/client/messages.blood`, `src/client/history.blood`, `src/client/groups.blood`, `src/client/bots.blood`

**Tests** `src/client/messages_tests.blood`, `src/client/history_tests.blood`, `src/client/groups_tests.blood` and `src/client/bots_tests.blood` compare every request with the one Telegram expects.

**Evidence** https://core.telegram.org/methods

**Revisit** When programs keep writing the same code around the generated types.
