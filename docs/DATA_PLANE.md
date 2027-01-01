# Forward proxy data plane

`src/data_plane.atto` is a forward proxy for HTTP requests in absolute form
(`GET http://host:port/path`) and for CONNECT tunnels. It is a second program beside `src/main.atto`, which
still only checks YAML and exits 78. The two are not connected: the data plane does not read the YAML file.

## Status

**Works on all five backends, but not yet with a compiler from `main`.** It needs the host operations in
[atto-spec `language/hosted-http-proxy-v1.md`](https://github.com/atto-lang/atto-spec/blob/docs/hosted-http-proxy-20270101/language/hosted-http-proxy-v1.md),
which are on the `feat/proxy-data-path-20270101` branches of the five compilers.

On Linux x64 all 23 wire checks of [proxy-lab](https://github.com/atto-lang/atto-platform-conformance/tree/feat/proxy-lab-20270101/tools/proxy-lab)
pass on LLVM, Cranelift, .NET, Java and Graal
([run](https://github.com/the1mills/atto-ci-mirror-test/actions/runs/53197425319); that run is marked failed because its later speed step had a script error).
Replacing the worker under load was tested with the
[reverse proxy](https://github.com/atto-poc/atto-reverse-proxy-demo.atto/blob/feat/native-data-plane-20270101/docs/DATA_PLANE.md),
not with this program.

The commits of this run: LLVM `ebc42963`, Cranelift `5aac6142`, .NET `daa83d87`, Java `ab0695f7`, Graal `5064d2b5`.

## Speed

Measured on a shared 4-core Linux runner with 64 clients, median of three rounds, no errors
([run](https://github.com/the1mills/atto-ci-mirror-test/actions/runs/53203700151)). The load program and the origins run on the same machine, so compare only numbers
from this table.

| Proxy | 1 KiB, requests/s | 64 KiB, requests/s |
|---|--:|--:|
| LLVM | 32,039 | 20,082 |
| Cranelift | 31,561 | 20,455 |
| Java | 24,144 | 16,890 |
| .NET | 22,553 | 16,181 |
| Graal | 19,333 | 13,593 |

No other forward proxy was measured, so this table shows only how the backends compare.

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
