# Secret chats

This is an experimental interface for new MTProto 2.0 chats. Use a test account.

## Start a chat

Start [following updates](updates.md) before requesting a chat. Call
`client.follow(.None)` for a new stream or pass a saved place. Until then,
the client can [drop an immediate confirmation](../decisions/DEC-20261231-1488e1-unread-updates-are-dropped.md).

- The initiator calls `Client.request_secret(user)` with an addressable user.
  Keep the resulting `Pending` for the `Encryption` update whose completed chat
  matches `pending.id()`. Pass it to `client.finish_secret(move pending, chat)`.
  Use `Pending.close(move pending)` if the request ends another way.
- The other device receives an `Encryption` update with a requested chat.
  Show who asked and wait for consent. Call `Client.discard_secret(id)` to
  decline. To accept, keep the `Acceptance` from `client.prepare_acceptance(request)`
  while sending `client.call(acceptance.call())`. Finish with
  `client.confirm_secret(move acceptance, answer)`. If the reply is lost, keep
  that same acceptance for a matching completed chat update. Preparing again
  generates a different key. Use `Acceptance.close(move acceptance)` to give up.
- Each device gets a linear `telegore.secret.Chat`. Compare all 36 bytes from
  `chat.verification()` over a trusted, independent channel. If they differ,
  discard the chat. The fingerprint exchanged with Telegram is only a sanity check.

## Exchange messages

Prepare a service call with `chat.notify_layer()`, then send it with
`client.call`. For text, prepare `chat.text("hello", 0)`. The second argument is
the lifetime in seconds. Zero disables expiry. The application must enforce
the lifetime on messages it displays and stores. Send one call at a time,
keeping the exact call for retries.

Pass the message in a `NewEncryptedMessage` update to `chat.receive(message)`.
A duplicate gives `None`. Plain text gives its authenticated random id, lifetime and
text. A layer announcement reports the peer's layer. Files give an attachment and the authenticated inner bytes. Other flagged messages, including
silent messages and those that suppress previews, keep their flags in `Other`.
These and other supported envelopes
give the authenticated inner bytes for the application to interpret using the
[secret chat schema](https://core.telegram.org/schema/end-to-end).

## Encrypted attachments

Upload before preparing the message. For example, with the file in memory,
prepare a document with a caption and no expiry.

```blood
let upload = client.upload_secret(bytes)?
let call = chat.file(move upload, .Document { name: "notes.txt", mime: "text/plain" }, "Draft", 0)?
```

[Save the chat](#resume-after-a-restart) and record the pending random id
before sending the call. Then confirm the result and save again.

```blood
let answer = client.call(call)?
chat.confirm_file(call.random_id, answer)?
```

A retry uses the original encrypted packet. Before confirmation it refers
to the temporary upload, which Telegram can expire. After confirmation it
refers to the server's file id and access hash. Confirm file replays too.
Use `telegore.secret.Uploaded.close(move upload)` to abandon an unused upload.

- For large files start with `telegore.SecretUpload.new(size)`. Supply the
  exact number of plaintext bytes, from 1 through 4 GiB. Photos, audio and
  video use a signed 32-bit size. The account may have a lower limit.
  Use `upload.push(mut client, chunk)` as often as needed. Finish with
  `telegore.SecretUpload.finish(move upload, mut client)` or cancel with
  `telegore.SecretUpload.stop(move upload, mut client)`.
- A received `File` includes the message text, lifetime and attachment.
  Inspect `attachment.media()`, `attachment.caption()` and `attachment.size()`.
  Audio carries the caption in the message text. To reuse a file, prepare
  `chat.forward_file(attachment, caption, ttl)`. This shares its key and
  file reference with the recipient.
- Read a small file with `client.download_secret(attachment, limit)`. The
  limit is the maximum plaintext size in bytes. For a stream, start with
  `telegore.SecretDownload.new(attachment)`. Call `download.next(mut client)`
  until it returns `None`. Always call
  `telegore.SecretDownload.stop(move download, mut client)` when done.

Treat the attachment and the raw message body as secrets. The message
authenticates the key, IV and file description. Telegram's 32-bit file
fingerprint checks the key and IV. AES-IGE does **not** authenticate the
file contents. Choose a safe local filename and verify the bytes independently
before trusting them. Malformed file references can give `BadFile` before
the incoming sequence advances.

## Rotate the key

Call `chat.next_rekey(now)` as soon as the chat opens, after each send,
after processing each received or buffered item and on a regular timer.
Pass monotonic seconds from the same clock, for example
`std.sys.Clock.now() / 1_000_000_000`. Send any returned call through
`client.call`. Retain the exact call for retries, including a commit.
Finish sending it before preparing another message. Repeated calls
while waiting for the peer return `None`.

This drives both sides of [Telegram’s exchange](https://core.telegram.org/api/end-to-end/pfs).
The first poll starts the age clock. After sending at least once with a
key, the chat proposes a replacement at 100 combined outgoing and incoming
messages or one week, whichever comes first. An aborted proposal delays
automatic retries for 60 seconds. To start sooner, send the result of
`chat.request_rekey()`. To cancel an outstanding proposal before accepting
or committing, send the result of `chat.abort_rekey()`.

An incoming `Rekey` reports a step the chat has already processed. Call
`next_rekey` before delivering another packet. If `RekeyPending` interrupts
delivery, send the pending reply and retry delivery of the same packet.
Use the same handling for buffered items. An invalid public share or an
incorrect acceptance fingerprint produces an abort. An oversized share
appears as an empty share in the event. A mismatched commit
ends the chat. The original verification bytes stay the same.

## Service actions

Use `chat.service(.Read { ids: [random_id] })` to prepare a read receipt.
The other actions are `Delete`, `Screenshot`, `FlushHistory`, `SetTtl`,
`Typing` and `Noop`. The identifiers are the random ids inside the
authenticated messages. Each outgoing list can have up to 4,096 ids. Incoming lists must fit the authenticated packet. Send the
resulting call like text. An incoming `Service` gives the random id and
the typed action. Apply these actions in order. The application tracks the
default lifetime, passes it to `text`, starts timers and erases expired
or deleted content, including saved calls and copies already queued for retry.

When deleting outgoing text or files, prepare the deletion even if the original is
still outstanding. A deletion or history flush removes the corresponding
text and file packets from the replay cache. The chat prepares an encrypted
replacement deletion alongside each text or file so replay still works
after the old key is erased. On a subsequent request for one of
these positions, the chat sends a deletion using the original id and
counters. Keep the new deletion call too, in case the peer got the original.

## Recover missing messages

For every received packet, including a `Gap`, follow these steps.

1. Repeatedly call `chat.next_resend()` until it gives `None`. Send the
   call from each `Text`, `File` or `Service` replay through `client.call`.
   Keep that exact call until it succeeds. This works even if both peers
   detect gaps. An incoming `Resend` event is informational. The chat
   has already scheduled the requested calls.
2. Process the received item, if any, and service `chat.next_rekey(now)`.
   Then call `chat.next_buffered()` until it gives `None`, processing
   each item and servicing rotation before taking the next one.
3. Call `chat.request_missing()`. Send and retain the returned service
   call, if any, using the same retry rules. It requests a missing range
   only once. A duplicate or another packet beyond the same hole does
   not need a second request.
4. If the service call succeeded but a replay fails to arrive by the
   application’s deadline, call `chat.retry_missing()` and send its
   result, if any. This gives the remaining gap a new request number.
   Repeating an already processed request would be ignored as a duplicate.

A `Gap` reports the first and last missing wire sequence numbers. The chat
holds the later messages in memory, up to 32 messages and up to 127
positions ahead. The history covers the newest 128 unacknowledged calls,
up to 8 MiB of packet data. If a new call would evict a requested replay,
`ReplayPending` asks the application to drain replays and try again.

`GapLimit`, `CannotResend` and `WrongSequence` close the local chat.
These cover an excessive gap, a request the history cannot satisfy,
wrong parity and impossible acknowledgements. Discard the chat on
Telegram as well. A discarded chat update ends the local chat. Release
its state with `Chat.close(move chat)`. The cloud identity cannot restore
this state.

## Resume after a restart

Save a chat separately from the cloud identity. Use a dedicated random
32-byte storage key from a protected key store. Keep the key and the
trusted latest revision separate from the encrypted bytes. Choose a new
revision for every write, including a retry after an uncertain write.
Here `account_id` is the signed-in user and `revision` is the value being
committed.

```blood
let slot = telegore.secret.SnapshotSlot {
    account_id
    chat_id: chat.id()
    revision
}
let time = telegore.secret.SnapshotTime {
    monotonic: std.sys.Clock.now() / 1_000_000_000
    unix_seconds: (std.sys.Clock.wall().ns / 1_000_000_000).to_u64()
}
let bytes = chat.save(storage_key, slot, time)?
```

Commit the snapshot, update position, application changes and list of
calls still awaiting RPC results atomically. Save after preparing each
call and **before** sending it. If a save fails, keep the live chat and
retry persistence. Do not send new traffic from an older revision.

On restart, use `telegore.secret.Chat.restore(bytes, storage_key, slot, time)`
with the last committed slot and fresh clock readings. Supply the same
monotonic clock used by `next_rekey`. Downtime counts toward the next
rotation. Only one process may own the current chat. Restoring a snapshot
twice can reuse a sequence number. If the record or its trusted revision
is lost, discard the chat and negotiate a new one.

- `chat.outstanding_ids()` lists retained, unacknowledged calls in send
  order. The peer may have received a call without acknowledging it yet.
  For an uncertain RPC, use `chat.retry(random_id)` to recover its exact
  call or the deletion that replaced it. Send only calls whose result
  is still unknown. A missing id means the bounded history has no copy.
  Never reconstruct it as new text.
- Continue draining replays, buffered messages and rotation replies as
  above. Persist the new snapshot and update position together after
  consuming events. The application stores its own message history, expiration timers and
  RPC result log separately.
- During setup use `pending.save(storage_key, slot)` and
  `telegore.secret.Pending.restore(bytes, storage_key, slot)`. Use the
  corresponding `Acceptance` methods for the recipient. The original
  acceptance call remains available for retries.

The [snapshot format](../decisions/DEC-20261231-b3bd82-secret-state.md)
authenticates the version, stage, account, chat and revision with AES-GCM.
A chat with unacknowledged or buffered files uses version 2. Other records
still use version 1. Both versions can be restored by this reader. The
snapshot excludes file contents and partially transferred uploads.
A wrong key, altered bytes or a mismatched slot gives `BadSnapshot`.
Replaying the old slot with the old bytes will still work. Keep revisions
in trusted storage and exclude old snapshots from backups. Protect and
retire storage keys with their snapshots so retired chat keys cannot be
recovered from old copies. Never reuse a nonce under a key. The library
draws a fresh 96-bit nonce for every save. Rotate the storage key before
2³² saves across all writers.

## Sources

- [Decision](../decisions/DEC-20261231-4e96ca-secret-chats.md)
- [Client operations](../../src/client/secret.blood)
- [Agreement](../../src/secret/agreement.blood)
- [Service actions](../../src/secret/actions.blood)
- [Gap recovery](../../src/secret/recovery.blood)
- [Key rotation](../../src/secret/rekey.blood)
- [Key transitions](../../src/secret/transition.blood)
- [Snapshot protection](../../src/secret/storage.blood)
- [Saved chat](../../src/secret/state.blood)
- [Saved queues](../../src/secret/queue_state.blood)
- [Saved rotation](../../src/secret/rotation_state.blood)
- [Encrypted files](../decisions/DEC-20261231-a45617-secret-files.md)
- [File transfers](../../src/client/secret_files.blood)
- [File messages](../../src/secret/send_file.blood)
- [Message order](../../src/secret/messages.blood)
- [Optional fields](../../src/secret/fields.blood)
- [Packet protection](../../src/secret/packet.blood)
