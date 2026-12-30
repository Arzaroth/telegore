# DEC-20261230-9b27ce Proving a password

**Kind** Rule

**Status** active

**Who** The agent applied Telegram's protocol and chose what to refuse.

**When** 2026-12-30

**What** Prove a password with SRP as Telegram describes. Before using it, hold the prime, the generator and the number of the server to the same rules as those of a key exchange. Compute with the password only in ways that take the same time for every one of the same length.

**Why** A server that sends a weak group could learn the password by trying likely ones against the proof. An honest server always passes the check.

**Where** `src/client/password.blood`, `src/client/sign_in.blood`, `src/client/identity.blood`, `src/crypto/pbkdf.blood`, `src/crypto/bignum.blood#Modulus.subtract`, `src/crypto/bignum_tests.blood`, `src/mtproto/handshake.blood`, `src/client/error.blood`

**Tests** `src/client/password_tests.blood` compares a proof with one from Python and tries weak numbers. `src/crypto/pbkdf_tests.blood` compares PBKDF2 with OpenSSL. `src/client/sign_in_tests.blood` signs in against a pretend server.

**Evidence** https://core.telegram.org/api/srp asks for these checks. The standard library of Blood 0.0.28 has no PBKDF2.

**Revisit** When Telegram adds another way to check a password, or Blood gains PBKDF2.
