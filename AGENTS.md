# telegore

A Telegram client library in Blood, with no dependencies. Start at
[the brain](brain/BRAIN.md). Use `mise run why -- <path-or-symbol>` before
changing a rule and record new ones in the
[decision register](brain/decisions/README.md) with `mise run decision new <slug>`.

## Rules

- No symbolic links. Blood refuses to fetch a repository that has one.
- Never edit `src/api/` by hand. Change the [schema](schema/README.md) or
  `tools/tlgen` and run `mise run generate`.
- Code that touches a key, a password or plaintext takes the same time whatever
  they hold: no branch and no table index on a secret. Check cryptography
  against published vectors or another implementation, never against itself.
  Make a mask with `std.crypto.ct_mask_u64`, never by hand, and run
  `mise run timing` after a change in `src/crypto/`.
- Everything a server sends is hostile until checked. A bad packet is an error,
  never a crash, and sizes are checked before memory is taken.
- Protocol code neither sends nor waits. It takes packets and the time and
  returns packets. Only `src/net/` and `src/client/` touch the outside.
- Tests talk to a pretend server on this machine, never to Telegram. Trying the
  real thing by hand starts on Telegram's test servers, with a test account.
- An `Identity`, a session file, an `api_hash` and a login code each open an
  account. Keep them out of logs, fixtures, docs and commits.

## Work

- `mise run check` while editing, `mise x -- .repo/test` for the tests and the
  98% line coverage floor (kcov comes from the system),
  `BASE_REF=origin/master mise run gate` on committed work,
  `mise run audit` for the full history.
- GitHub `Arzaroth/telegore` is the source of truth. Forgejo pulls a read-only
  copy. Use the shared babysit-pr skill for each topic branch and merge its
  verified PR through GitHub. Never push directly to master. Keep branches
  within the [reviewer limits](.repo/reviewers.json).
- One local OCR review and at most one delta per PR. Keep fixing verified
  defects after that, especially High and Critical ones.
- Layer commits with the branch name in brackets and no attribution trailers.
- Update the brain pages in [impact.json](brain/impact.json) and
  [Unreleased](CHANGELOG.md) with the behaviour they describe.
- Releases follow the [release skill](.claude/skills/release/SKILL.md).
