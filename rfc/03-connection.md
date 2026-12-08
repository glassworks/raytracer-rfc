# 3. Connection

Status: Draft

## Questions this part must answer

- Over what does a worker talk to a controller: TCP, HTTP, WebSocket, something else? Which port?
- How are messages framed and encoded?
- What does a worker say when it arrives: its group, its login, the protocol version?
- A worker started before its controller, and a worker that loses its controller: what does it do?

## Specification

1. A worker MUST connect over TCP to the controller's address and port, in the clear, and to nothing else.
2. Every message, both ways, is a 4-byte unsigned length, big-endian, followed by that many bytes of UTF-8 JSON: one object with a string field `type`. A receiver MUST close the connection on a length of 0 or over 64 MiB (67 108 864 bytes), or on bytes that aren't such an object. A controller MUST compute the size of its largest message, the scene of part 04, before it accepts any worker: if it is over 64 MiB, the controller MUST stop with a clear error instead of starting the render.
3. The worker MUST send `hello` as soon as the connection opens, without waiting for anything from the controller: the gateway may hold the connection before a controller is there. `hello` is its first message. `group` and `login` MUST be non-empty strings, and `version` the integer 1.
4. The controller MUST answer `welcome` with an `id`, a non-empty string unique to this connection, and keep the connection open. Two connections with the same login are two workers.
5. Otherwise it MUST send `error` with a `reason`, a non-empty string, then close. It MUST close a connection whose complete `hello`, length and JSON, hasn't arrived within 10 seconds of accepting it. The bytes may come in several reads: the time counts until the last one.
6. A worker MUST NOT give up waiting for `welcome` while its connection is open: the client's gateway holds it until a controller starts.
7. A worker whose connection fails, closes, or ends with `error` MUST wait at least 1 second, then connect again, for as long as it runs. It SHOULD print the reason of an `error`. It MUST NOT stop: it serves every render after it (requirement 4).
8. Every other message type is defined in parts 04 and 05. A receiver MUST ignore fields it doesn't know, as long as the fields it needs are valid. A sender MUST NOT send fields that this RFC doesn't define. A message whose `type` is unknown counts as bytes that aren't a message (rule 2): the receiver closes the connection.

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
- **64 MiB, checked by the controller first:** the cap stops a corrupted length from making anyone allocate gigabytes, and still leaves room for real models (set 1's scene is 116 KB in base64). Without the check, a scene over the cap would make every worker close, reconnect and receive it again, forever. Sending each OBJ file as its own message was considered: it changes part 04, and one large file could still be over the cap.
- **No stop on error:** a worker that stopped on one controller's error would be lost to every later render.
