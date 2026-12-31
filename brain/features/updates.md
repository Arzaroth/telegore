# Updates

`Client.next` gives what happens in the account, one update at a time: new messages,
edits, deletions, someone typing. It gives each one once, and in Telegram's order.

```blood
loop {
    if client.next(60)? is .Some(.NewMessage { message, .. }) { answer(message) }
}
```

What the client does itself comes along too, such as a message it sends. Its own
deletions and read marks are only counted.

Call `client.follow(.None)` before initiating a [secret chat](secret-chats.md)
on a new stream, so an immediate confirmation is kept. After a silent connection
is replaced, the client asks for missing updates.

## Order

Telegram counts what happens in [lanes](../glossary.md): one for people and small
groups, one for secret chats and what only bots see, and one for each channel. An update
says how far its lane is after it. The client [keeps the count](../decisions/DEC-20261231-a4f6d2-updates-in-lanes.md).

- **An update that came before** is dropped.
- **One that comes early** waits half a second for those before it. Then the client asks
  Telegram for what is missing.
- **After a broken connection**, or a quarter of an hour without asking, the client asks
  whether it missed something.
- **When Telegram has trouble**, or its answer leads nowhere, it is asked again five
  seconds later. The other lanes go on.

Someone typing has no lane. Telegram counts the containers of such updates instead, and
the client opens those in order.

Telegram does not keep everything for ever. When it dropped something in the account,
`Client.next` fails with `Missed` once and then goes on. For a channel it gives a
`ChannelTooLong`. Read the history to see what is there now.

## Across restarts

`Client.place` says how far the program is. Keep it after handling an update, together
with `Client.addresses` and the [identity](sign-in.md), and give it to `Client.follow` next
time. It also names the channels where something was still on its way.

A program that stops between handling and keeping gets the same update again. What was
missing and came in one piece has one place, at its end, so a program that stops halfway
gets that piece again from its beginning.

Without a place, `Client.next` begins with what happens from now on. Until a program calls
`Client.follow` or `Client.next`, updates are thrown away as they arrive, so one that only
sends does not have to read them.

## A quiet connection

A connection can die without a sign. After `Options.quiet_seconds` of silence the client
asks whether anyone is there, and after as long again it connects anew. This happens
only while a program waits in `Client.next` or for a reply.

[examples/echo.blood](../../examples/echo.blood) is a whole bot.

## Sources

- [src/client/updates.blood](../../src/client/updates.blood)
- [src/client/feed.blood](../../src/client/feed.blood), the counting, without a network
- [src/client/place.blood](../../src/client/place.blood)
