# DEC-20261231-a45617 Secret files

**Kind** Rule

**Status** active

**Who** The agent followed Telegram’s encrypted file format and the library’s caller-owned storage model.

**When** 2026-12-31

**What** Encrypt each new upload with a fresh 32-byte key and 32-byte IV. Carry AES-IGE state across parts, pad the last block with random bytes and put the original length, key and IV in the encrypted message. Check the returned file length, data centre and Telegram key fingerprint. Retain the upload handle until confirmation, then the server reference. Use snapshot version 2 for queues containing files. Keep version 1 for other state.

**Why** Telegram needs the ciphertext before the message can point to it. A resend uses the same packet and random id, even after a restart. A reference can outlive the upload handle. The fingerprint checks the key and IV only. A peer can send hostile metadata and the file bytes carry no end-to-end authentication tag.

**Where** `src/secret/*.blood`, `src/client/secret_files.blood`

**Tests** `src/secret/file_tests.blood` checks independent OpenSSL output, media, ordering, replay and both snapshot versions. `src/client/secret_files_tests.blood` covers part boundaries, download limits and failures against a local server.

**Evidence** [Encrypted files](https://core.telegram.org/api/end-to-end), [message schema](https://core.telegram.org/schema/end-to-end), [sendEncryptedFile](https://core.telegram.org/method/messages.sendEncryptedFile), [snapshot decision](DEC-20261231-b3bd82-secret-state.md).

**Revisit** When Telegram changes file encryption or adds an authenticated content digest.
