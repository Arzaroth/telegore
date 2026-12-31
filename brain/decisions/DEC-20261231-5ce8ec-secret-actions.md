# DEC-20261231-5ce8ec Secret actions

**Kind** Rule

**Status** active

**Who** The agent followed Telegram’s ordering rules and chose the local limits.

**When** 2026-12-31

**What** Number service messages like text. Authenticate and validate the envelope and action before changing either counter. Hold up to 32 out-of-order messages at most 127 positions ahead. Check acknowledgements against both earlier and later buffered messages. Schedule a resend immediately, once per sequence number, even across a gap. Let the application request a missing range again after a timeout with a fresh sequence number. Keep up to 128 outstanding encrypted calls and 8 MiB of packet data. Remove acknowledged calls. For deleted text keep only the original id and counters for a replacement deletion. An unavailable replay range or an excessive gap closes the chat.

**Why** Either side may have missing messages. Waiting for the gap to close before handling a resend could leave both peers waiting forever. Reassigning counters would break the order and sending deleted text again would expose it. The bounds limit memory consumed by a peer. The application owns the network calls, their retries, timers, storage and deletion of its copies.

**Where** `src/secret/*.blood`

**Tests** `src/secret/actions_tests.blood` checks the wire constructors and rejected payloads. `src/secret/recovery_tests.blood` exercises both directions, including concurrent gaps, deletion, acknowledgement order and replay limits.

**Evidence** [Telegram’s sequence rules](https://core.telegram.org/api/end-to-end/seq_no) and [secret chat schema](https://core.telegram.org/schema/end-to-end).

**Revisit** When persisting the queues, rotating keys or adding encrypted files.
