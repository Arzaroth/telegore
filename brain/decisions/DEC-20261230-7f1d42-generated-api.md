# DEC-20261230-7f1d42 A generated API, kept in the repository

**Kind** ADR

**Status** active

**Who** The agent chose it. The maintainer asked for a complete library.

**When** 2026-12-30

**What** Generate `src/api` from the TL schema with a tool written in Blood and commit the result. Test each type and method with bytes worked out from the schema.

**Why** Telegram has over 900 methods and changes them every few weeks, too many to write and check by hand.

**Alternatives** Building the types at run time from the schema would lose the compiler's checks. Generating during the build is not possible in Blood 0.0.28.

**Consequences** A new layer is a large diff that nobody reads line by line, so reviewers skip `src/api` and read the schema and the generator.

**Where** `schema/telegram_api.tl`, `schema/LICENSE-BOOST`, `src/api/**`, `src/tl/object.blood`, `tools/tlgen/*`, `mise-tasks/generate`, `.repo/generated`

**Tests** `.repo/generated` fails when the generated files are out of date. `tools/tlgen/tlgen_tests.blood` checks the generator, `src/tl/samples_tests.blood` holds what the generated tests call and `src/api/api_tests.blood` covers rules that need several types.

**Evidence** TDLib publishes the schema under the Boost licence. The generated tests are about 1 MB and are not committed.

**Revisit** When Blood packages can run a generator while they build.
