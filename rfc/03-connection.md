# 3. Connection

Status: Draft

## Questions this part must answer

- Over what does a worker talk to a controller: TCP, HTTP, WebSocket, something else? Which port?
- How are messages framed and encoded?
- What does a worker say when it arrives: its group, its login, the protocol version?
- A worker started before its controller, and a worker that loses its controller: what does it do?

## Specification

1. A worker MUST connect over TCP to the controller's address and port, in the clear, and to nothing else.
2. Every message, both ways, is a 4-byte unsigned length, big-endian, followed by that many bytes of UTF-8 JSON: one object with a string field `type`. A receiver MUST close the connection on a length of 0 or over 16 MiB (16 777 216 bytes), or on bytes that aren't such an object.
3. The worker's first message MUST be `hello`. `group` and `login` MUST be non-empty strings, and `version` the integer 1.
4. The controller MUST answer `welcome` with an `id`, a non-empty string unique to this connection, and keep the connection open. Two connections with the same login are two workers.
5. Otherwise it MUST send `error` with a `reason`, then close. It MUST close a connection that hasn't sent `hello` within 10 seconds of opening.
6. A worker MUST NOT give up waiting for `welcome` while its connection is open: the client's gateway holds it until a controller starts.
7. A worker whose connection fails, closes, or ends with `error` MUST wait at least 1 second, then connect again, for as long as it runs. It SHOULD print the reason of an `error`. It MUST NOT stop: it serves every render after it (requirement 4).
8. Every other message type is defined in parts 04 and 05.

## Examples

`→` is from the worker, `←` from the controller.

```text
→ {"type": "hello", "version": 1, "group": "rayban", "login": "alice"}
← {"type": "welcome", "id": "7"}
```

```text
→ {"type": "hello", "version": 2, "group": "rayban", "login": "alice"}
← {"type": "error", "reason": "unsupported version 2"}
  (the controller closes; the worker waits 1 s and connects again)
```

On the wire, the first `hello` above is 68 bytes of JSON, so it starts with the length `00 00 00 44`.

## Rationale

- **Length-prefixed JSON (#8):** every group can read JSON in C++, and the length says where a message ends, however TCP cuts or joins the bytes. Plain lines were considered: easier to type into `nc`, but a byte count makes the limit checkable before reading.
- **16 MiB:** larger than any tile of a 1920×1080 picture, small enough that a corrupted length can't make anyone allocate gigabytes.
- **No stop on error:** a worker that stopped on one controller's error would be lost to every later render.
