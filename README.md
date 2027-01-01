<img src="icon.svg" alt="" width="112">

# telegore

A Telegram client library in [Blood](https://github.com/anomalyco/blood) with a
dependency-free core. It speaks MTProto itself, as a user or a bot, and has every type and
method of Telegram's API.

**Status** Early. You can sign in by phone or QR code, run a bot, send albums,
moderate groups and follow updates across restarts. The typed API covers layer 238.

The 0.1.0 release uses direct TCP and long-lived keys. The development branch
also supports obfuscated TCP, MTProxy, plain and secure WebSocket and temporary keys.
The first [secret chat operations](brain/features/secret-chats.md) are experimental.

Nobody has audited it, and the hashes and random bytes come from Blood's standard
library, which nobody has audited either. Try it with an account you can lose.

## Use

```sh
blood pkg add https://github.com/Arzaroth/telegore.git --tag=v0.1.0 --caps=.Clock,.Net,.Random
```

```blood
namespace hello

pub fn main() needs { telegore.Network, std.sys.Stdio } fails { telegore.Error, std.sys.IoError } {
    let client = telegore.Client.connect(telegore.Options { api_id: 1, testing: true }, .None)?
    defer telegore.Client.close(move client)
    let config = client.call(telegore.api.help.GetConfig {})?
    std.sys.Stdio.write_out("data centre ${config.this_dc}\n")?
}
```

This asks one of Telegram's test servers and works without an account. For the real
ones, get an `api_id` of your own from <https://my.telegram.org>.

Signing in as a user:

```blood
let code = client.request_code("+33612345678")?
match client.sign_in(code, typed)? {
    .Done { user } => welcome(user)
    .PasswordNeeded { .. } => welcome(client.check_password(password)?)
    .NoAccount => {}
}
let kept = client.identity().to_bytes()
```

Or with a QR code, scanned by a phone that is signed in:

```blood
let step = client.sign_in_with_qr([])?
while step is .Show { code } {
    draw(code.link)
    step = client.wait_for_scan(code)?
}
```

A bot needs only `client.sign_in_bot(token)`. The whole program is in
[examples/sign_in.blood](examples/sign_in.blood).

Files go up and come down as bytes:

```blood
let file = client.upload("notes.txt", bytes)?
let down = telegore.Download.range(stored, 0, 4096)
while down.next(mut client)? is .Some(piece) { keep(piece) }
```

Messages take Markdown or HTML, and chats are read page by page:

```blood
let .Some(chat) = client.find("@durov")? else { return }
let sent = client.send(chat, telegore.Outgoing.markdown("*Drip* [drop](https://example.com)")?)?
let history = telegore.History.new(chat)
while history.next(mut client)? is .Some(message) { show(telegore.text_of(message).text) }
```

The [messages page](brain/features/messages.md) has the rest: albums, members, bots.

Updates come in order and once, also after a restart:

```blood
client.follow(telegore.Place.from_bytes(kept))?
loop {
    if client.next(60)? is .Some(.NewMessage { message, .. }) { answer(message) }
    keep(client.place().to_bytes())
}
```

[examples/echo.blood](examples/echo.blood) is a whole bot.

- A method is a struct, and its reply has the right type. `messages.sendMessage` is
  `telegore.api.messages.SendMessage`. [How names are made](brain/features/api.md).
- `client.start` sends without waiting, so many calls can travel together.
- A broken connection comes back by itself, and no call runs twice because of it.
- Short flood waits are waited out. Longer ones are an error with the time in it.
- `client.identity()` is what to keep to come back later. Store it like a password:
  whoever has it has the account.

## Transports on the development branch

Direct TCP is the default. Set `Options.transport` to `.Obfuscated` to use
Telegram’s obfuscated TCP transport. To route every connection through MTProxy,
supply a socket address and the decoded secret bytes.

```blood
let options = telegore.Options {
    api_id: api_id
    transport: .MtProxy { address: proxy, secret: secret_bytes }
}
```

A 16-byte secret selects intermediate framing. A seventeenth byte at the start,
`0xdd`, selects padded intermediate. Other formats, including fake TLS, are
rejected. The client never switches to a direct connection if the proxy fails.
Keep the secret private. A proxy can observe your address and traffic patterns.

Set `Options.transport` to `.WebSocket` for Telegram’s binary WebSocket transport
over port 80. The HTTP upgrade is visible on the network. The MTProto exchange
uses the same authentication and encryption as TCP. An explicit `address` keeps
its port. This mode supports `ws://` only.

For `wss://` on the development branch, use `.SecureWebSocket` with
[the optional TLS provider](brain/features/calls.md#secure-websocket).
It verifies the data centre’s hostname and certificate before sending the
upgrade. Blood’s TLS package is experimental and unaudited. A missing
provider gives `TlsUnavailable`. There is no fallback to plain WebSocket.

## Temporary keys on the development branch

Set `Options.temporary_keys` to `true` when connecting, including when restoring
an identity. The client binds a fresh key for each account data centre before
calling the API. Anonymous CDN connections have their own separate keys. It renews the key on use after about a day or when the server loses
it. A failed binding stops the connection. The permanent identity still grants
access to the account, so keep it private.

If a call returns `KeyExpired`, Telegram may already have carried it out.
Check its effect before trying again. A new session cannot deduplicate a call
from the old one.

## Secret chats on the development branch

The client can request or accept a chat and exchange encrypted text with a
modern peer. [Service actions and gap recovery](brain/features/secret-chats.md)
work while the chat is in memory. Have both people compare `Chat.verification()` over a separate
trusted channel before sending anything sensitive. The short fingerprint sent
through Telegram only checks for mistakes.

Call [`Chat.next_rekey`](brain/features/secret-chats.md#rotate-the-key) on
a timer and after sending or receiving messages. Send each returned call
to keep key rotation working in both directions.

[Save and restore](brain/features/secret-chats.md#resume-after-a-restart)
a chat with a separate storage key. Persist the newest revision and update
position together. Keep only one live owner of the chat.

[Encrypted attachments](brain/features/secret-chats.md#encrypted-attachments)
support documents, photos, video and audio. Treat the downloaded bytes as
untrusted. Telegram’s file format has no end-to-end content authentication.

Use this for testing. Your application must enforce disappearing messages.

## Why trust it

- AES and the big-number arithmetic take the same time whatever the key is.
- The cryptography is tested against FIPS 197, OpenSSL and Python.
- Every type and method is tested with bytes worked out from Telegram's schema.
- At least 98% of the lines are reached by tests, for the generated code and for the
  rest separately.

What the library checks and what it leaves to you is in
[Trust](brain/architecture/trust.md).

## Work on it

[mise](https://mise.jdx.dev) installs Blood and its linker. Clang comes from your system.

```sh
mise install
mise x -- .repo/test
mise x -- blood run examples.config.main
```

Coverage needs kcov from your system and is skipped without it. [AGENTS.md](AGENTS.md)
has the rules and [the brain](brain/BRAIN.md) explains the design.

## Licence

[MIT](LICENSE-MIT) or [WTFPL](LICENSE-WTFPL), whichever you prefer. The
[schema](schema/README.md) comes from TDLib under the
[Boost licence](schema/LICENSE-BOOST).

telegore is not made or endorsed by Telegram.
