# blood-ws

A small server-side RFC 6455 WebSocket connection layer over Blood's `pkg/http`: handshake
response head, frame decoding with client unmasking, fragmented-message reassembly,
Ping/Pong, Close handshake, size limits and read timeouts.

It does not define an `http.Exchange`. Your exchange returns `Outcome.Upgrade` with a head
from `wsserver.accept_head`, and `on_upgrade` opens a `wsserver.WsConn` from the detached
connection.

Dependencies: `http`, `tls`, `tls.io`, `schedule` (Blood's own packages, fetched at `v0.0.26`).

## Requirement: Blood 0.0.26 (pre-alpha)

Tested with `blood 0.0.26`. Blood's TLS is pre-alpha and unaudited.

## Example

A server exchange:

```blood
fn handle(_meta: http.RequestMeta, mut req: http.Request, _body: http.CompletedBody) -> http.Outcome {
    let key: str = req.header("Sec-WebSocket-Key") ?? ""
    let head: http.ResponseHead = try { wsserver.accept_head(key, "")? } catch { err => return http.Outcome.Reply(http.Response.text(400u16, "bad key")) }
    http.Outcome.Upgrade { head, flight: http.FlightId.new(1u64) }
}

fn on_upgrade(_meta: http.RequestMeta, _flight: http.FlightId, move detached: http.DetachedConn) -> Option<http.DetachedConn> {
    let conn: wsserver.WsConn = try { wsserver.WsConn.open(move detached, wsserver.Config {})? } catch { err => return Option.None }
    loop {
        match conn.read_message()? {
            .None => break,
            .Some(wsserver.Message.Text(t)) => conn.send_text("echo:$t")?,
            .Some(wsserver.Message.Binary(b)) => conn.send_binary(b.view_of())?,
        }
    }
    conn.close_quiet()
    Option.None
}
```

Runnable programs:

```sh
cd examples/wsserver
blood build wsserver_example.main -o ./echo-server       # ws://127.0.0.1:9099/ws (arg overrides port)
blood build wsserver_client_example.main -o ./client     # in another shell: sends "hello", prints "echo:hello"
./echo-server
./client
```

Examples are compiled in the test run; they are not started by the tests.

## What it is NOT

- No `permessage-deflate` (no extension negotiation; RSV bits are rejected).
- No TLS-terminated WebSocket in `WsConn`: `DetachedConn` carries a raw descriptor, so
  `Outcome.Upgrade` under TLS is rejected by `http` and `WsConn.open` uses a plain
  `http.Socket`.
- `on_upgrade` runs on the server reactor: a long-lived loop blocks that reactor. For many
  concurrent connections hand the `DetachedConn` to a thread.
- No keepalive pings on its own (`ping_interval_ms` is reserved; call `WsConn.ping` from your
  own loop) and no subprotocol negotiation helper.
- Not verified: real browsers as clients beyond the RFC 6455 rules the tests check, TLS
  upgrades (not supported), >2 GiB payloads.

## How it was checked

- 7 tests in `wsserver_tests.blood`: the RFC 6455 accept-key vector and head; text, binary,
  Ping/Pong and Close over a Unix socket pair; fragmentation; protocol rejections (unmasked
  client frame, reserved bits, invalid UTF-8) and `TooLarge` for single frames and fragmented
  totals; read timeout keeping the connection open; and a live echo server through
  `http.BoundServer` driven by `http.WsConn.connect`.
- Reference: RFC 6455 (published test vector, not a third-party fixture).

## Known differences

- Only server-side connections are provided here; the client side is `http.WsConn` from
  `pkg/http`.

## Layout

```
pkg/wsserver       accept head, frames, messages, limits
examples/wsserver  echo server and client example members
workspace.blood    workspace
```

## License

MIT, see `LICENSE`.
