# Forward proxy data plane

`src/data_plane.atto` is a forward proxy for HTTP requests in absolute form
(`GET http://host:port/path`) and for CONNECT tunnels. It is a second program beside `src/main.atto`, which
still only checks YAML and exits 78. The two are not connected: the data plane does not read the YAML file.

## Status

**Not yet runnable with a compiler from `main`.** The program uses host operations proposed in
[atto-spec `language/hosted-http-proxy-v1.md`](https://github.com/atto-lang/atto-spec/blob/docs/hosted-http-proxy-20270101/language/hosted-http-proxy-v1.md).
Support is being added on the `feat/proxy-data-path-20270101` branches of the LLVM, Cranelift, .NET,
Graal and Java compilers. Until a wire run on a backend is recorded here, treat that backend as unproven.

## What it does

| Request | Result |
|---|---|
| `http://127.0.0.1:18181/...` | forwarded, response streamed back |
| `CONNECT 127.0.0.1:18181` or `:18183` | tunnel, closed after 60 s without traffic |
| any other destination | 403, no outbound connection |
| a target that is only a path | 400 |
| origin unreachable or broken before the response starts | 502 |
| origin broken after the response starts | the client connection is closed, so a cut body cannot look complete |

It listens on `127.0.0.1:18190` with 128 pooled worker actors. The source chooses the destination and the
headers. The runtime copies the bytes, so no body byte becomes an Atto value.

A destination needs two approvals: the source lists it, and the launcher grants it with
`--allow-net-connect`. The source compares exact IPv4 addresses and ports and does no DNS lookup.

## Limits

No proxy authentication, DNS, TLS to the origin, HTTP/2, caching or access log. Keep it on loopback.

## Changing the code while it runs

Every response carries `X-Proxy-Version`. A hot upgrade replaces the whole `ForwardWorker` actor. A
worker switches only when it has no receive running, so open tunnels finish on the code that started them.
