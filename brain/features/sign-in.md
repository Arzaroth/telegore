# Signing in

An account lives in one data centre. When the first answer is that it lives elsewhere,
the client goes there, agrees on a new key and asks again. The
[identity](../glossary.md) changes with it, so keep the one from after signing in.

## A user

1. `request_code` has Telegram send a code. The reply says where to look for it.
   `resend_code` sends it another way.
2. `sign_in` with what the user typed. A code that is wrong or old is an error with
   Telegram's reason, and the same `PendingCode` can be tried again.
3. `check_password`, when `sign_in` answers `PasswordNeeded`.

`sign_in` answers `NoAccount` for a number nobody signed up with. Signing up is up to
the program: `auth.SignUp` takes the `phone` and `hash` of the pending code.

A program that must [pay for the code](https://core.telegram.org/api/auth) gets
`Unsupported`.

## With a phone that is signed in

`sign_in_with_qr` gives a link to [draw as a QR code](../decisions/DEC-20261231-e83b15-qr-in-steps.md).
The user scans it in Telegram, under Settings > Devices. `wait_for_scan` then answers
like `sign_in`, or gives the next link when nobody scanned the last one within about
half a minute. Accounts that are signed in already can be ruled out by their id.

Show the link to the user only. Someone else who scans it signs this client in to an
account of theirs.

## The password

It never leaves the machine. The client [proves that it knows it](../decisions/DEC-20261230-9b27ce-password-proof.md)
with numbers the server sends. Weak ones could give the password away, so they are
refused with `UnsafePasswordCheck` before the password is used.

## A bot

`sign_in_bot` takes the token from BotFather.

## Coming back

`Identity.to_bytes` and `Identity.from_bytes` turn the identity into bytes and back.
Damaged bytes give nothing instead of a key that fails later. The library does not
encrypt them or write a file: whoever reads the bytes has the account.

`me` says who is signed in. `sign_out` ends it on the server, after which the identity
is worth nothing.

## Sources

- [src/client/sign_in.blood](../../src/client/sign_in.blood)
- [src/client/qr.blood](../../src/client/qr.blood)
- [src/client/password.blood](../../src/client/password.blood)
- [src/client/identity.blood](../../src/client/identity.blood)
- [examples/sign_in.blood](../../examples/sign_in.blood)
