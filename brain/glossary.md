# Glossary

- **API layer**: the version of Telegram's API, a number that rises with each change.
- **Authorization key**: 2048 bits shared by a client and one data centre. Every packet
  is encrypted with it, and whoever has it has the account.
- **Call**: one method on its way to Telegram, until its reply or refusal.
- **CDN**: servers of other companies with encrypted copies of popular files.
- **Constructor**: one form a type of the schema can take, named by 32 bits on the wire.
- **Data centre**: one of Telegram's locations. An account lives in one, files may be
  in another.
- **Exchange**: a session together with its unanswered calls.
- **Handshake**: the steps that end in an authorization key.
- **Identity**: what a client keeps to come back without a handshake or sign-in.
- **Link**: a TCP connection that carries whole packets.
- **MTProto**: Telegram's protocol for encrypted messages between client and server.
- **Remote file**: what Telegram needs to find a file, and the message it came from.
- **Salt**: a number the server changes every half hour and expects in each packet.
- **Session**: one conversation under a key, with its own message ids.
- **TL**: the language of Telegram's schema, and the way its values become bytes.
- **Test servers**: data centres apart from the real ones, with accounts of their own.
- **Update**: something Telegram says unasked, such as a new message.
