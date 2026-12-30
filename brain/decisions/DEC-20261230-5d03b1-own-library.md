# DEC-20261230-5d03b1 A Telegram library of our own

**Kind** ADR

**Status** active

**Who** The maintainer chose Blood, a repository apart from rambnb, and writing the library instead of binding one. The agent proposed what complete means, and the maintainer did not object.

**When** 2026-12-30

**What** Write the whole client in Blood with no dependencies: every method from the first release, then sign-in, files, messages and updates in later ones. Calls with voice or video are left out. The library may use the network, the clock and random bytes and nothing else, so examples and benchmarks are packages of their own.

**Why** rambnb needs a Telegram client and Blood has none. A partial library would give nobody else a reason to use it.

**Alternatives** Binding TDLib brings a large C++ build and its own database. Keeping the client inside rambnb would hide it from others.

**Consequences** The protocol and its cryptography are ours to get right, which [constant-time code](DEC-20261230-c94f17-constant-time.md) and tests against other implementations address. New API layers have to be followed.

**Where** `package.blood`, `src/crypto/factor.blood`, `src/client/client.blood#Client`, `src/client/centre.blood`, `src/client/error.blood`, `examples/*.blood`

**Tests** `src/client/client_tests.blood` runs the client against a pretend server.

**Evidence** The maintainer's messages of 2026-12-30 during planning. grammers is the yardstick for the convenient part.

**Revisit** When Blood gains another maintained Telegram library.
