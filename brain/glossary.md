# Glossary

- **Address**: what a request needs to name a person or chat: its number and, for people and
  channels, a second one that Telegram gave this account.
- **API layer**: the version of Telegram's API, a number that rises with each change.
- **Authorization key**: 2048 bits shared by a client and one data centre. Every packet
  is encrypted with it, and whoever has it has the account.
- **Call**: one method on its way to Telegram, until its reply or refusal.
- **CDN**: servers of other companies with encrypted copies of popular files.
- **Constructor**: one form a type of the schema can take, named by 32 bits on the wire.
- **Data centre**: one of Telegram's locations. An account lives in one, files may be
  in another.
- **Entity**: a stretch of a message that is bold, a link or special in another way.
- **Exchange**: a session together with its unanswered calls.
- **Handshake**: the steps that end in an authorization key.
- **Identity**: what a client keeps to come back without a handshake or sign-in.
- **Lane**: updates that are counted together, such as those of one channel.
- **Link**: a TCP connection that carries whole packets.
- **MTProto**: Telegram's protocol for encrypted messages between client and server.
- **Place**: how far a program is in every lane.
- **Remote file**: what Telegram needs to find a file, and the message it came from.
- **Salt**: a number the server changes every half hour and expects in each packet.
- **Session**: one conversation under a key, with its own message ids.
- **TL**: the language of Telegram's schema, and the way its values become bytes.
- **Test servers**: data centres apart from the real ones, with accounts of their own.
- **Update**: something Telegram says unasked, such as a new message.
