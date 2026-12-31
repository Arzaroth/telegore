# DEC-20261231-e84c16 Formatted text is read strictly

**Kind** Rule

**Status** active

**Who** The agent chose this while writing the message functions.

**When** 2026-12-31

**What** Markdown follows the MarkdownV2 of Telegram's bots to the letter, so `**bold**` is not bold. HTML takes the tags those bots may use. Text that breaks the rules fails with `Malformed` and the place. Offsets count UTF-16 units, as Telegram does. White space at the end is taken off before sending, and formatting that reaches into it ends earlier.

**Why** A guess would send something other than what was written, to other people. The offsets differ from bytes and from letters, so the library counts them. Telegram drops the code block a message ends with when the text after it is white space.

**Where** `src/format/text.blood`, `src/format/markdown.blood`, `src/format/html.blood`, `src/client/messages.blood`, `src/client/bots.blood`

**Tests** `src/format/format_tests.blood` reads, writes and reads back both forms. `src/client/messages_tests.blood` ends messages with a code block.

**Evidence** https://core.telegram.org/bots/api#formatting-options. Eight formatted messages sent to the real Telegram on 2026-12-31 came back the same, except for the dropped code block and a slash that Telegram adds to a link.

**Revisit** When Telegram adds a kind of entity.
