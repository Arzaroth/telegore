# Roadmap

The agreed backlog in delivery order, with the decisions taken on each item. Words
follow the [glossary](brain/glossary.md), and the reasons are in the
[decision register](brain/decisions/README.md).

Every method can be called from the first release. What follows makes the common
things pleasant, with [grammers](https://codeberg.org/Lonami/grammers) as the
yardstick for complete.

## 0 - Protocol

- [x] AES-256-IGE and CTR, 2048-bit arithmetic, RSA padding.
      _Decided: [the same time whatever the secret](brain/decisions/DEC-20261230-c94f17-constant-time.md)._
- [x] Key exchange with the server, refusing weak numbers.
- [x] Sessions: acknowledgements, salts, clock corrections, containers, packed replies.
      _Decided: [the protocol does no I/O](brain/decisions/DEC-20261230-a6c20e-protocol-without-io.md)._
- [x] Every type and method of layer 238.
      _Decided: [generated and committed](brain/decisions/DEC-20261230-7f1d42-generated-api.md)._
- [x] A client that calls, waits, reconnects and waits out short flood waits.
- [x] Measure that AES and powers take the same time for different keys.
      _Decided: [in the built program, by hand](brain/decisions/DEC-20261231-b6d904-measure-the-build.md)._

## 1 - Sign-in

- [x] With a phone number and code.
- [x] With a password (SRP), checking the numbers the server sends.
      _Decided: [weak numbers are refused before the password is used](brain/decisions/DEC-20261230-9b27ce-password-proof.md)._
- [x] As a bot, with a token.
- [x] Moving to the data centre of the account.
- [x] An identity as bytes, to store where the program likes.
- [x] Signing out.
- [x] With a QR code shown to a phone that is signed in.
      _Decided: [the program draws it, step by step](brain/decisions/DEC-20261231-e83b15-qr-in-steps.md)._

## 2 - Files

- [x] Upload in parts, several at once, from anything that can be read.
      _Decided: [bytes in and bytes out](brain/decisions/DEC-20261231-c1d7e4-files-without-disk.md)._
- [x] Download whole or only a range, from the data centre that has the file.
- [x] Files served by Telegram's CDN.
      _Decided: [it is not trusted](brain/decisions/DEC-20261231-5f2a90-cdn-is-not-trusted.md)._
- [x] Refresh a file reference that has expired, for files from messages.

## 3 - Messages

- [x] Find people, groups and channels by name and remember how to address them.
      _Decided: [the program keeps them](brain/decisions/DEC-20261231-7b30fa-addresses-are-remembered.md)._
- [x] Send, edit, delete, forward, reply and pin.
      _Decided: [in Telegram's own types](brain/decisions/DEC-20261231-5d92b8-messages-in-telegrams-types.md)._
- [x] Bold, links and the rest, from Markdown and HTML.
      _Decided: [mistakes fail](brain/decisions/DEC-20261231-e84c16-strict-formatting.md)._
- [x] Photos, documents and albums.
- [x] Go through a chat's history, its members and search results.
- [x] Join, leave and moderate groups and channels.
- [x] Buttons and inline queries for bots.

## 4 - Updates

- [x] A stream of updates in order, with gaps filled in after a break.
      _Decided: [counted in lanes](brain/decisions/DEC-20261231-a4f6d2-updates-in-lanes.md)._
- [x] Remember the place in the stream across restarts.

## 5 - Transports

- [x] Obfuscated TCP and MTProxy with standard and padded intermediate framing.
      _Decided in [Obfuscated transport](brain/decisions/DEC-20261231-45f9b1-obfuscated-transport.md)._
- [x] Plain WebSocket with the binary subprotocol.
      _Decided in [WebSocket](brain/decisions/DEC-20261231-919a6d-websocket.md)._
- [x] [Secure WebSocket (WSS)](brain/decisions/DEC-20270101-61bab2-secure-websocket.md).

## 6 - Session keys

- [x] Opt into temporary authorization keys for cloud chats.
      _Decided in [Temporary keys](brain/decisions/DEC-20261231-f66475-temporary-keys.md)._

## 7 - Secret chats

- [x] [Explicit key agreement and verification](brain/decisions/DEC-20261231-4e96ca-secret-chats.md).
- [x] MTProto 2.0 text packets, layer announcements and sequence checks.
- [x] [Service actions and in-memory gap recovery](brain/decisions/DEC-20261231-5ce8ec-secret-actions.md).
- [x] [Re-keying for forward secrecy](brain/decisions/DEC-20261231-c715d7-secret-rekey.md).
- [x] [Save and restore chat state and outstanding messages](brain/decisions/DEC-20261231-b3bd82-secret-state.md).
- [x] [Encrypted attachments](brain/decisions/DEC-20261231-a45617-secret-files.md).

## Later

- [ ] The processor's AES instructions, when Blood offers them.

## Not planned

- Voice and video calls. They need another protocol and media codecs.
- Using several accounts to get around Telegram's limits.
