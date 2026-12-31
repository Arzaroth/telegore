# DEC-20261231-c1d7e4 Files as bytes in and bytes out

**Kind** Rule

**Status** active

**Who** The agent chose the shape of the file functions.

**When** 2026-12-31

**What** Uploads take bytes the program pushes, and downloads give bytes the program asks for. The library opens no file and starts no thread. Several parts travel at once on one connection. Blocks are powers of two at multiples of their size. A call whose answer is no longer wanted is forgotten, never repeated.

**Why** A program that only grants the network stays that way, and any source of bytes works. One rule for blocks satisfies both the data centres and the stricter CDN.

**Where** `src/client/upload.blood`, `src/client/download.blood`, `src/client/file.blood`, `src/client/client.blood`, `src/client/error.blood`, `src/client/sign_in.blood`, `src/client/sign_in_tests.blood`, `src/mtproto/exchange.blood`

**Tests** `src/client/files_tests.blood` compares every request with the one Telegram expects.

**Evidence** https://core.telegram.org/api/files

**Revisit** When one connection is too slow for a real use.
