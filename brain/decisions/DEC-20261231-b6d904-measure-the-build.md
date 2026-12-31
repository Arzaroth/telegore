# DEC-20261231-b6d904 Timing is measured in the built program

**Kind** Rule

**Status** active

**Who** The agent chose this after the first measurement found a leak.

**When** 2026-12-31

**What** `mise run timing` builds the library as a program would and times AES and powers with secrets that are all zeros or random, as a coin decides. Welch's t-test tells whether the two differ, with the limit of 10 that dudect uses. A comparison that leaks on purpose has to be found and a secret nobody reads must not be, or the run fails too. Run it by hand on a quiet machine after a change in `src/crypto/` and before a release. Masks come from `std.crypto.ct_mask_u64`, which the compiler cannot see through.

**Why** Reading the source is not enough. The last step of a Montgomery multiplication chose between two numbers with a mask, and the compiler made a jump of it. A power then took up to half a percent longer for some secrets, which is what [the oldest timing attacks](https://paulkocher.com/doc/TimingAttacks.pdf) use. A shared machine is too noisy to tell, so this is no check of a PR.

**Where** `bench/timing.blood`, `src/crypto/bignum.blood`, `mise-tasks/timing`, `AGENTS.md`, `.claude/skills/release/SKILL.md`

**Tests** `bench/timing.blood` tests itself with the comparison that leaks and the secret nobody reads.

**Evidence** On a Ryzen 7 7800X3D the power scored 118 by exponent and 100 by base before the fix, and at most 2.5 in two runs after it. AES stayed at or below 3.2, and a secret nobody reads at 2.6. The compiled code has no jump left that depends on a secret. The method is from https://eprint.iacr.org/2016/1123.

**Revisit** When Blood or Clang changes, or when dudect's method is shown to miss what matters here.
