---
title: "008: WebSocket Streaming in Connect"
---

This RFC proposes amending the
[Connect protocol specification](/docs/protocol/#websocket-streaming) to add
optional WebSocket streaming for client-streaming and bidirectional-streaming
RPCs. This lets browser clients make all four RPC types using the same service
definitions, codecs, and error model, without introducing a separate
user-facing protocol. Non-browser clients on HTTP/1.1-only infrastructure gain
bidirectional streaming.

Status: **Proposal**, unratified.

## Why

Connect over HTTP supports unary and server-streaming RPCs in web browsers, but
client streaming and bidirectional streaming require streaming a request body
while reading the response. Browsers do not support full-duplex request
streaming over `fetch`.

WebSocket ([RFC 6455][]) is the full-duplex transport supported by every major
browser and passed through by most proxies and load balancers. Like Connect's
HTTP `GET` mode for side-effect-free unary RPCs, WebSocket streaming is an
optional variant inside the Connect protocol. Browser client libraries such as
`connect-web` can use WebSocket for client-streaming and bidirectional-streaming
RPCs on the standard Connect transport. Users do not pick a separate protocol or
split RPCs across multiple clients.

## Scope: client and bidirectional streaming only

WebSocket streaming covers only client-streaming and bidirectional-streaming
RPCs. Clients MUST NOT open WebSocket connections for unary or server-streaming
RPCs, and a WebSocket-enabled Connect handler that receives one rejects it
in-band with `unimplemented`.

Each WebSocket RPC opens its own HTTP/1.1 connection. Setup takes a TCP
handshake, a TLS handshake, and the HTTP `101` upgrade before the client can
send its first message. That is roughly four round trips to the first response,
against one on a warm HTTP/2 connection. Running unary or server-streaming RPCs
over WebSocket also forfeits HTTP/2 and HTTP/3 multiplexing, HTTP caching,
Connect `GET`, CDN handling, and per-RPC visibility in HTTP middleware.

Specifying unary and server streaming over WebSocket would require every
conforming implementation and test suite to build and maintain code paths that
clients must not use. Exposing a general-purpose WebSocket transport also
invites browser users who need streaming to route all RPCs over WebSocket and
hit severe latency regressions.

Restricting scope now is also the safer direction for evolution. Relaxing the
rule later is backward-compatible. For example, a later version could allow
server streaming over WebSocket if HTTP/1.1-only proxies need it. Removing
unary or server-streaming support after implementations ship would not be
backward-compatible.

## Key design choices

The normative specification lives in
[WebSocket Streaming RPCs](/docs/protocol/#websocket-streaming). Its differences
from Connect over HTTP come from WebSocket and browser constraints:

* Single-byte markers replace Connect's 5-byte flags-and-length envelope
  (`M` leading metadata, `B` body, `C` client end-of-stream, `S` server
  end-of-stream), because WebSocket messages already carry their own boundaries
  and lengths.
* `M`, `C`, and `S` are always UTF-8 text frames. `B` uses binary frames for
  binary codecs (`connectrpc.1+proto`) and text frames for text codecs
  (`connectrpc.1+json`).
* Client end-of-stream (`C`) travels in-band because WebSocket has no
  half-close. Servers continue reading after `C` until sending `S`. They answer
  `PING` frames. If the client closes or drops the connection before `S`, the
  server treats the RPC as canceled.
* Application request metadata travels in `M` because browser `WebSocket`
  clients cannot set custom handshake headers. `M` is a JSON array of
  `[key, value, ...]` arrays, so every JSON parser can detect duplicate keys.
  Servers accept a client `M` key only if it is on the metadata allow list,
  which is empty by default. Servers never accept Fetch forbidden headers,
  method-override headers, or protocol-controlled headers.
* Deadlines travel in the `connect-timeout-ms` query parameter so browsers can
  set them and servers can bound waiting for the client's `M` message.
* One HTTP/1.1 connection carries one RPC on the same procedure URL path, with
  codec negotiation via `Sec-WebSocket-Protocol` (`connectrpc.1+<codec>`).
* Compression uses WebSocket `permessage-deflate` ([RFC 7692][]). Servers
  require `no_context_takeover` in both directions to prevent compression
  side-channel attacks such as CRIME and BREACH.
* `S` reuses Connect's `EndStreamResponse` JSON schema and error codes
  unchanged.
* Server support is optional, because HTTP/2-only listeners cannot accept
  HTTP/1.1 upgrades. A server without support rejects the handshake with an
  HTTP error status. A browser client sees that as `unavailable` with no
  detail.

## Anticipated complications

* Browsers hide HTTP status codes, headers, and bodies on failed handshakes.
  Scripts see only close code `1006`.
* Browsers let scripts close a WebSocket with only `1000` or
  `3000`&ndash;`4999`. Connect clients close with `3102` when no other close
  code is assigned. `3102` is registered with [IANA][iana-websocket].
* Browsers serialize concurrent pending WebSocket handshakes per host. Keeping
  unary and server-streaming RPCs on HTTP mitigates this.
* Browsers vary in whether `WebSocket.extensions` exposes negotiated
  `permessage-deflate` parameters.
* Browsers attach ambient credentials to WebSocket handshakes without CORS
  preflight, so servers enforce same-origin checking by default. Operators must
  explicitly configure which other origins are allowed, and which metadata keys
  a client may send in `M` (the metadata allow list). HTTP middleware sees only
  the upgrade request. It can authorize the connection, but RPC-level
  authorization must run in Connect interceptors or handlers against the
  effective headers.
* Some browsers attempt [RFC 8441][] Extended CONNECT over HTTP/2 when
  a server advertises `SETTINGS_ENABLE_CONNECT_PROTOCOL`. Servers accepting
  WebSocket streaming only over HTTP/1.1 must not advertise that setting unless
  an intermediary proxy translates Extended CONNECT into HTTP/1.1 upgrades.
* Registering `connectrpc.1+proto` and `connectrpc.1+json` in the IANA
  WebSocket Subprotocol Name Registry remains a follow-up.

## Alternatives

* Support all four RPC types over WebSocket: rejected because unary over
  per-call HTTP/1.1 WebSockets has poor latency, loses HTTP features, adds
  unused conformance surface, and encourages split client transports.
* Multiplex multiple RPCs over a single WebSocket: this amortizes connection
  setup. It also requires stream IDs, per-stream flow control to avoid
  head-of-line blocking, cancellation frames, per-RPC auth on a shared
  connection, reconnection semantics, and load-balancing workarounds. That
  rebuilds much of HTTP/2 inside WebSocket, and unary calls would still be
  slower than on HTTP/2 or HTTP/3.
* Define a separate "Connect-over-WebSocket" protocol: splits the Connect
  specification into two protocols and pushes client libraries toward separate
  transports (or hybrid wrapper transports) instead of one Connect protocol.
* Adopt RFC 8441 (HTTP/2) and RFC 9220 (HTTP/3) now: browser, proxy, and
  server-runtime support for Extended CONNECT remains uneven. Keeping the
  handshake HTTP/1.1-only works across existing infrastructure. A later version
  can add Extended CONNECT, but it must then relax the rule that servers refuse
  it.
* WebTransport or full-duplex `fetch`: neither is universally available across
  browsers and proxies today. When browsers support full-duplex request
  streaming over HTTP, client libraries can switch transports without changes
  to application code.
* Do nothing: browser clients remain limited to unary and server-streaming
  RPCs, pushing users who need client or bidirectional streaming to build
  ad-hoc WebSocket protocols outside Connect.

## References

* [Connect Protocol Reference](/docs/protocol/#websocket-streaming)
* [RFC 6455: The WebSocket Protocol][RFC 6455]
* [RFC 7692: Compression Extensions for WebSocket][RFC 7692]
* [RFC 8441: Bootstrapping WebSockets with HTTP/2][RFC 8441]
* [RFC 9110: HTTP Semantics](https://datatracker.ietf.org/doc/html/rfc9110)
* [RFC 9220: Bootstrapping WebSockets with HTTP/3](https://datatracker.ietf.org/doc/html/rfc9220)
* [WHATWG WebSockets Standard](https://websockets.spec.whatwg.org/)
* [WHATWG Fetch Standard](https://fetch.spec.whatwg.org/)
* [IANA WebSocket Protocol Registries][iana-websocket]

[iana-websocket]: https://www.iana.org/assignments/websocket
[RFC 6455]: https://datatracker.ietf.org/doc/html/rfc6455
[RFC 7692]: https://datatracker.ietf.org/doc/html/rfc7692
[RFC 8441]: https://datatracker.ietf.org/doc/html/rfc8441
