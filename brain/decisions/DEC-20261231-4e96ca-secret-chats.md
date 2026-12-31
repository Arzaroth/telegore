# DEC-20261231-4e96ca Secret chats

**Kind** Rule

**Status** active

**Who** The agent applied Telegram’s protocol to new secret chats.

**When** 2026-12-31

**What** Use a fresh local exponent and the same group and share checks as the cloud handshake. Require explicit acceptance. Keep the agreed key with the prepared acceptance until the call or a matching update confirms it. Keep each pending agreement and each chat linear. Compare the short fingerprint for protocol errors and expose the separate 36-byte value for people to compare. Use MTProto 2.0 in both directions. Authenticate the packet before reading the layer and sequence numbers. Limit packets to 1 MiB. Keep gaps visible and close on contradictory sequence numbers.

**Why** The cloud service passes messages between devices. It cannot verify the other person for them. A second copy of a live chat could assign one sequence number twice. Advancing past a gap could deliver messages in the wrong order.

**Where** `src/secret/*.blood`, `src/client/secret.blood`, `src/client/secret_tests.blood`, `src/client/error.blood`, `src/mtproto/message.blood`

**Tests** `src/client/secret_tests.blood` checks agreement, verification and both packet directions against Python and OpenSSL. `src/secret/messages_tests.blood` covers hostile packets and ordering. `src/secret/fields_tests.blood` checks padding boundaries against OpenSSL and truncates nested fields.

**Evidence** [Key agreement and packets](https://core.telegram.org/api/end-to-end), [message schema](https://core.telegram.org/schema/end-to-end), [sequence numbers](https://core.telegram.org/api/end-to-end/seq_no), [verification](https://core.telegram.org/api/end-to-end/pfs).

**Revisit** When adding re-keying, durable state or a new secret chat layer.
