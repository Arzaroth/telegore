# Changelog

## Unreleased

- Connect to Telegram and call any method of API layer 238, with a typed reply.
- Ask for the network, the clock and random bytes only.
- Send several calls at once, and reconnect without running a call twice.
- Sign in with a phone number and code, a password or a bot token, in whichever data
  centre the account lives.
- Turn an identity into bytes and back, to stay signed in.
- Upload files of any size in parts, and download them whole or a range at a time, from
  whichever data centre or CDN has them.
- Receive what Telegram says unasked with `Client.next_update`.
