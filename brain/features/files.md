# Files

The library never opens a file. A program pushes the bytes it has and takes the ones it
gets, so they can come from a disk, a socket or memory.

## Encrypted attachments

For a [secret chat](secret-chats.md#encrypted-attachments), use
`SecretUpload` with the exact plaintext size. It encrypts the data before
passing it to `Upload`. Use `SecretDownload` for sequential reads. Each
block needs the preceding block's encryption state. Keep filenames and
content from the peer out of trusted paths and treat downloaded bytes as
untrusted input.

## Up

`Upload` takes pieces of any size and sends parts of 512 KiB, with
`Options.parts_at_once` on their way. `finish` waits for all of them and gives the
`InputFile` to put into a message. `Client.upload` does it all for bytes in memory.

Say the size when it is known. Without it the last part tells Telegram how many there
were, which works for documents but not for photos. A file that turns out longer or
shorter than announced fails with `WrongSize`.

## Down

A [remote file](../glossary.md) says what to fetch and which data centre has it. Make
one from a message, a document or a photo. `Download.next` hands over the bytes in
order, whole or for a range. `Client.download` collects them in memory.

Telegram serves blocks from 4 KiB to 512 KiB, each at a multiple of its size. The
client asks for the smallest one that holds the range, so reading a few bytes in the
middle of a large file is cheap. For a file of unknown size it asks for one block at a
time and stops at the first short one.

What can happen on the way:

- **The file is elsewhere.** The client connects to that data centre with a pass from
  home, and keeps the connection. `Client.call_in` does the same for any method.
- **The location expired.** Telegram accepts one for a few hours. The client looks the
  file up again in the message it came from. A file without a known
  [origin](../../src/client/file.blood) fails with `FILE_REFERENCE_EXPIRED`.
- **The file is on the CDN.** These servers [are not trusted](../decisions/DEC-20261231-5f2a90-cdn-is-not-trusted.md).
  The [CDN protocol](https://core.telegram.org/cdn) has no account binding method.
  CDN connections use independent anonymous keys even with temporary keys enabled.
  WebSocket uses port 80 for CDN addresses unless the server requires the given port.
  Bytes that do not match the hashes from the original data centre are thrown away
  with `Unverified`, and so is a copy that ends before the original does.

After an error `Download.next` can be called again and goes on with the same block.
`Download.stop` and `Upload.stop` give up without waiting for what is on its way.

## Sources

- [src/client/upload.blood](../../src/client/upload.blood)
- [src/client/download.blood](../../src/client/download.blood)
- [src/client/file.blood](../../src/client/file.blood)
- [src/client/away.blood](../../src/client/away.blood), connections to other data centres
