# Messages

## Who to write to

Telegram wants a number with every request about a person or channel, and says it only
when it mentions them. The client [remembers those numbers](../decisions/DEC-20261231-7b30fa-addresses-are-remembered.md)
from everything the functions here fetch.

- `Client.find` looks up `@name`, a `t.me` link or a contact's phone number. `me` is
  whoever is signed in.
- `Client.address` tells how to address someone it has seen.
- `Client.writer_of` does so for whoever wrote a message, even when Telegram only hinted
  at them.
- `Client.remember` takes in what a method called by hand returned.
- `Client.addresses` and `Client.recall` keep the numbers across restarts. They are only
  good for the account that got them.

## Writing

An `Outgoing` holds the text and what goes with it: media, buttons, a message to reply
to, a time to send it. `Client.send` returns the message the way Telegram keeps it.
`Client.edit` takes an `Outgoing` too, and what it leaves out is removed.

Media comes from an [upload](files.md) through `photo` or `document`, or from a file
Telegram has through `stored_media`. Albums go with `Client.send_album`.

Text can be [Markdown or HTML](../decisions/DEC-20261231-e84c16-strict-formatting.md), the
way bots write them. In this Markdown one star is bold and two are nothing.
`telegore.format` also turns a message back into either. A mention
by number works for people the client can address. Others stay plain text.

White space at the end of a text is not sent. Telegram would take it off and drop the
formatting that reaches into it. Telegram also completes links: `https://example.com`
comes back as `https://example.com/`.

A `TimedOut` when sending leaves it open whether the message arrived. The random number
that would let Telegram notice a repeat is new for each `Client.send`, so look in the
chat before sending again.

Outside of channels Telegram numbers messages per account, not per chat, and deletes by
number alone. `Client.delete` first asks which ones are in the chat, so that a wrong number
does not take a message from someone else.

## Reading

`History`, `Conversations` and `Members` fetch pages of 100 as their `next` is
called. `History.search` looks in one chat, and `History.everywhere` in all. Bots can
use none of these except `Members`.

Small groups and channels differ in Telegram's API. The functions here choose the right
method, and fail with `Unsupported` where a small group has nothing like it, such as
`Client.restrict`.

## Bots

Buttons come from `inline_buttons` and `keyboard`. Pressing one sends an update, which
the bot has to answer with `Client.answer_button`. `Client.answer_inline` shows results to
someone who types the bot's name, and to others only when told so. Build them with `Client.article` or `Client.inline_file`.

A user presses buttons with `Client.press` and asks a bot with `Client.ask_inline`.

## Sources

- [src/client/messages.blood](../../src/client/messages.blood)
- [src/client/peers.blood](../../src/client/peers.blood), addresses
- [src/client/history.blood](../../src/client/history.blood), everything read in pages
- [src/client/groups.blood](../../src/client/groups.blood), joining and moderating
- [src/client/bots.blood](../../src/client/bots.blood)
- [src/format/text.blood](../../src/format/text.blood), text with its entities
