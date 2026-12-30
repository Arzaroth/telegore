# DEC-20261230-3e81c7 Following an account to its data centre

**Kind** Rule

**Status** active

**Who** The agent chose this from Telegram's description of its data centres.

**When** 2026-12-30

**What** Each account lives in one data centre. When Telegram names another one during sign-in, connect there, agree on a new key and ask again. Never carry a key over. Refuse to move while other calls wait for an answer. Stop after a few moves. The example talks to the test servers unless told otherwise, so trying it cannot touch a real account by accident.

**Why** A key belongs to the data centre that agreed to it, and an account can only sign in at home. A waiting call may already have been carried out, so asking it again under a new id could do it twice. A limit stops two servers from sending a client back and forth forever.

**Where** `src/client/client.blood`, `src/client/sign_in.blood`, `src/mtproto/exchange.blood`, `src/mtproto/server_tests.blood`, `examples/sign_in.blood`, `examples/package.blood`

**Tests** `src/client/sign_in_tests.blood` moves a sign-in to another data centre of the pretend server, and refuses to while a call waits.

**Evidence** https://core.telegram.org/api/datacenter describes the `PHONE_MIGRATE_X`, `NETWORK_MIGRATE_X` and `USER_MIGRATE_X` answers.

**Revisit** When files need several data centres at once.
