# Changelog

## Unreleased

- Connect to Telegram and call any method of API layer 238, with a typed reply.
- Ask for the network, the clock and random bytes only.
- Send several calls at once, and reconnect without running a call twice.
- Receive what Telegram says unasked with `Client.next_update`.
