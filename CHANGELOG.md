# Changelog

## Unreleased

## 0.2.0 - 2027-01-01

Direct TCP and long-lived keys remain the defaults. This release adds
transport options, temporary keys and experimental secret chats. Telegore
and the optional TLS provider are unaudited.

- Select `.SecureWebSocket` with the optional Blood TLS 1.3 provider.
  `telegore.Network` now includes `telegore.net.Tls` and `telegore.net.Lookup`.
  Tests can provide `telegore.net.NoTls` and `telegore.net.NoLookup` for
  the existing routes. Low-level `Link.send`, `Link.receive`, `Link.websocket`
  and `Link.close` now need the TLS service.

- Send and receive documents, photos, video and audio in experimental
  secret chats. `Incoming` and `Replay` gain a `File` variant. Use
  `Chat.confirm_file` after sending. Snapshots with queued files require
  the new reader. The file fingerprint does not authenticate content.

- Save pending requests, acceptances and active secret chats as encrypted
  snapshots. Restore queues and in-progress key exchanges after a restart.
  The application supplies a storage key and tracks the latest revision.

- Secret chats can rotate keys in both directions. Call `Chat.next_rekey`
  on a timer and after sends and deliveries. Keep returned calls for retries.
  The replay cache now includes encrypted replacements for deleted text.

- Secret chats exchange typed service actions, buffer missing sequences and
  prepare replay calls. After every received packet, drain requested replays
  and buffered messages, then request any remaining gap.

- Experimental secret chats can request, accept and verify a peer, prepare
  encrypted text and layer announcements, and receive ordered messages.
  `Error.Secret` reports protocol problems.

- Set `Options.temporary_keys` to bind a fresh in-memory key for API calls.
  `KeyExpired` means a call was in flight at renewal and may have run.
  A false binding reply gives `BindingFailed`. Low-level `Outcome` gains `KeyExpired`.

- Set `Options.transport` to `.WebSocket` to connect with plain WebSocket.
  Low-level `Link.receive` callers now provide `std.sys.Random` for masked replies.
- Select obfuscated TCP or MTProxy in `Options.transport`. Direct TCP remains the
  default. MTProxy accepts 16-byte secrets and the padded 0xdd format.
- Low-level callers of `Link.send` now need a mutable link and `std.sys.Random`.
  Programs using `Client` already provide the required services.

## 0.1.0 - 2026-12-31

This first release is unaudited. Try it with an account you can lose. It uses direct
TCP connections and long-lived keys. Secret chats, temporary keys, MTProxy,
WebSocket and obfuscated transports are still on the roadmap.

- Connect to Telegram and call any method of API layer 238, with a typed reply.
- Ask for the network, the clock and random bytes only.
- Send several calls at once, and reconnect without running a call twice.
- Sign in with a phone number and code, a password or a bot token, in whichever data
  centre the account lives.
- Sign in with a QR code that a phone scans.
- Turn an identity into bytes and back, to stay signed in.
- Upload files of any size in parts, and download them whole or a range at a time, from
  whichever data centre or CDN has them.
- Find people and chats by name, and remember how to address them.
- Send, edit, forward, pin and delete messages, with Markdown or HTML, media and albums.
- Read histories, search results, the list of chats and members page by page.
- Join, leave and moderate groups and channels.
- Buttons, inline results and commands for bots.
- Hear what happens in the account, in order and once, and go on from the same place after
  a restart.
- Notice a connection that died in silence.
- Throw away updates that no program asked for. They used to pile up in memory.
