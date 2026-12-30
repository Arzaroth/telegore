# The API

`mise run generate` turns [the schema](../../schema/README.md) into `src/api/`: every
type and every method of one API layer. The result is
[kept in the repository](../decisions/DEC-20261230-7f1d42-generated-api.md).

## What becomes what

| Schema | Blood |
| --- | --- |
| a type with one constructor | a struct |
| a type with several | an enum whose variants lose the prefix they share |
| a method | a struct that knows the type of its reply |
| `messages.sendMessage` | `telegore.api.messages.SendMessage` |
| an optional field | `Option`, `.None` by default |
| an optional `true` | `bool`, `false` by default |

`Self` is a word of Blood, so `inputPeerSelf` is `InputPeer.Me`. For the same reason
the fields `self`, `test` and `loop` are `is_self`, `is_test` and `is_loop`, and
`region` is `region_`.

Fields that share a flag have to be set together. The comment on a field says which,
and setting only some stops the program.

A type that holds itself is behind `std.Box`, unless a vector is already in between.

## Tests

The generator also writes a test for every type and method, with the bytes worked out
from the schema alone. They are over a megabyte, so they are written when needed and
not kept.

## Sources

- [schema/telegram_api.tl](../../schema/telegram_api.tl)
- [tools/tlgen/emit.blood](../../tools/tlgen/emit.blood)
- [tools/tlgen/names.blood](../../tools/tlgen/names.blood)
- [tools/tlgen/samples.blood](../../tools/tlgen/samples.blood)
- [src/tl/object.blood](../../src/tl/object.blood)
