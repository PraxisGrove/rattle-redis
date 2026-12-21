# rattle-redis

Sans-I/O Redis Serialization Protocol (**RESP2 & RESP3**) wire encoder, streaming frame decoder, and command builder written in pure Rattle (`x86_64-linux`, Bazel `9.3.1`).

## Features

- **Full RESP2 & RESP3 AST**: `SimpleString`, `SimpleError`, `Integer`, `BulkString`, `Null`, `Boolean`, `Double`, `BulkError`, `VerbatimString`, `Array`, `Set`, `Map`, and Pub/Sub `Push` frames.
- **Streaming Partial-Read Safety**: `RespDecoder` reassembles frames across arbitrary TCP segment boundaries with bounded depth, collection count, and bulk size limits.
- **Command Helpers**: Ready-to-use encoders for `HELLO 3`, `PING`, `GET`, `SET` (`PX` / `NX`), `DEL`, `INCRBY`, `HSET`, `HGET`, `PUBLISH`, and `SUBSCRIBE`.
