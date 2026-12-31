# DEC-20261231-e83b15 A QR code is a link, one step at a time

**Kind** Rule

**Status** active

**Who** The agent chose this while adding the sign-in.

**When** 2026-12-31

**What** The library gives the text of the QR code and the program draws it. Each call returns the next thing to do: draw this, or done. `Client.wait_for_scan` returns when a code gets old instead of asking for another in silence. It also asks Telegram again after a broken connection, because the word that someone scanned may have been lost with it.

**Why** Programs draw in terminals, windows and web pages, and a drawing library would be the first dependency. A code lasts about half a minute, so the program has to be told about every new one. Blood cannot keep a function that remembers the screen it draws on, so steps are simpler than a callback.

**Where** `src/client/qr.blood`, `src/client/sign_in.blood`, `src/client/client.blood`, `src/client/updates.blood`, `src/mtproto/exchange.blood`, `src/mtproto/session.blood`, `src/mtproto/server_tests.blood`, `examples/sign_in.blood`

**Tests** `src/client/qr_tests.blood` scans, waits too long, moves to another data centre and loses the connection. `src/client/sign_in_tests.blood` holds what both sign-ins share.

**Evidence** https://core.telegram.org/api/qr-login

**Revisit** When Telegram changes how long a code lasts or what it holds.
