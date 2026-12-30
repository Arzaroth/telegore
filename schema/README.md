# Schema

`telegram_api.tl` describes every type and method of Telegram's API. It comes from
[TDLib](https://github.com/tdlib/td/blob/master/td/generate/scheme/telegram_api.tl), commit
`48b4c4b`, under the [Boost Software License 1.0](https://www.boost.org/LICENSE_1_0.txt). The only
change is the `// layer` line, which TDLib keeps in its own source code.

`tools/tlgen` turns it into `src/api/`. To move to a newer layer, replace the file, set the `// layer`
line, and run `mise run generate`.
