# DEC-20261230-b83e60 Toolchain and checks

**Kind** Rule

**Status** active

**Who** The maintainer set the 98% line coverage floor, the shared baseline and the licence for every project. The agent chose the tool versions and the split of the floor.

**When** 2026-12-30

**What** Pin Blood and, on Linux, LLD in mise. Clang comes from the system and is told where the pinned LLD is. `blood check` has to pass, while `blood lint` only advises. Hold line coverage at 98% for the generated API and for the rest, each alone. The shared scripts use the Python of the machine, because the scanner job installs its tools without the project ones and fails on a pinned Python. Tell OCR to read `.blood` files, which it skips otherwise, but not the generated ones. Ignore only the recorded fingerprints for generated `password` fields whose values are types and the fixed WebSocket challenge in the loopback test. That challenge encodes the bytes 0 through 15 with the first byte set to 3. Keep symbolic links out of the repository, since Blood refuses to fetch one that has any, so `.agents/skills` holds short files that point to the real skills.

**Why** The same versions locally and in CI make a failure reproducible. Taken together, the generated lines hid that the client had no tests at all. Blood links with any `ld.lld` it finds, so an unpinned one from mise breaks the build. Clang looks beside itself before the `PATH`, so on Ubuntu the pin alone lost to LLD 18 and nothing said so. The Clang from Conda finds the C library only with its own linker, except on systems that keep libraries in `/lib64`.

**Where** `.mise.toml`, `workspace.blood`, `.gitignore`, `.betterleaksignore`, `LICENSE`, `LICENSE-MIT`, `LICENSE-WTFPL`, `icon.svg`, `.agents/skills/**`, `.claude/skills/brain/SKILL.md`, `.github/workflows/*`, `mise-tasks/*`, `.repo/*`, `.opencodereview/rule.json`

**Tests** `.repo/linker` fails when a program is not linked with the pinned LLD. `.repo/lint` checks both packages, `.repo/test` runs their tests and `.repo/coverage` holds the floors. `.repo/scenario.py` builds the compared workload.

**Evidence** Coverage was 98.56% in total while 88% of the hand-written lines were reached.

**Revisit** When a tool version or a check gets in the way.
