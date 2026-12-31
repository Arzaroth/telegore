# DEC-20261230-c94f17 No secret decides the time

**Kind** Rule

**Status** active

**Who** The agent proposed it as what sets the library apart. The maintainer did not object.

**When** 2026-12-30

**What** AES and arithmetic with secrets neither branch on them nor use them as an index. AES computes on bit planes. Check each primitive against published vectors or another implementation.

**Why** Time and cache use can reveal a key to another program on the machine. Published attacks on AES tables work this way.

**Where** `src/crypto/aes.blood`, `src/crypto/bignum.blood`, `src/crypto/rsa.blood`, `bench/*.blood`

**Tests** `src/crypto/aes_tests.blood` compares with FIPS 197 and OpenSSL, `src/crypto/bignum_tests.blood` with Python. `bench/crypto.blood` measures speed and `bench/timing.blood` [the timing itself](DEC-20261231-b6d904-measure-the-build.md).

**Evidence** A release build on a desktop encrypts at 47 MB/s and decrypts at 37 MB/s with IGE.

**Revisit** When Blood offers the AES instructions of the processor, or the speed holds a transfer back.
