# DEC-20261231-7b30fa Addresses are remembered, and the program keeps them

**Kind** Rule

**Status** active

**Who** The agent chose this while writing the message functions.

**When** 2026-12-31

**What** The client remembers the access number of every person and channel its functions see, in memory. Numbers from shortened mentions are skipped, since requests refuse them, and `Client.writer_of` points to the message instead. The program can take them out as bytes and put them back. Someone never seen is `None`, not an error.

**Why** Telegram refuses requests without the number and gives it only in passing. The library opens no file, so storing is up to the program, like the identity.

**Where** `src/client/peers.blood`, `src/client/client.blood`, `src/client/file.blood`, `src/client/sign_in.blood`, `src/client/sign_in_tests.blood`, `src/client/files_tests.blood`

**Tests** `src/client/peers_tests.blood` finds, remembers, keeps and recalls.

**Evidence** https://core.telegram.org/api/peers and https://core.telegram.org/api/min

**Revisit** When the list of a busy account takes too much memory.
