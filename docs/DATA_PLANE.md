# Forward proxy data plane

`src/data_plane.atto` is a forward proxy for HTTP requests in absolute form
(`GET http://host:port/path`) and for CONNECT tunnels. It is a second program beside `src/main.atto`, which
still only checks YAML and exits 78. The two are not connected: the data plane does not read the YAML file.

## Status

**Works on all five backends with a compiler from `main`.** It uses the host operations in
[atto-spec `language/hosted-http-proxy-v1.md`](https://github.com/atto-lang/atto-spec/blob/main/language/hosted-http-proxy-v1.md),
which reached `main` of the five compilers on 2027-01-02. Checked on Linux x64 with LLVM `5354cb64`, Cranelift `0cef332c`
([run](https://github.com/the1mills/atto-ci-mirror-test/actions/runs/53258972310)), Java `042fa3fa`, Graal `db0e129a` ([run](https://github.com/the1mills/atto-ci-mirror-test/actions/runs/53259335849)) and .NET `67d710eb`
([run](https://github.com/the1mills/atto-ci-mirror-test/actions/runs/53259335834)): all 23 wire checks pass on each.

The results below are from the earlier run on the compiler branches.

On Linux x64 all 23 wire checks of [proxy-lab](https://github.com/atto-lang/atto-platform-conformance/tree/main/tools/proxy-lab)
pass on LLVM, Cranelift, .NET, Java and Graal ([run](https://github.com/the1mills/atto-ci-mirror-test/actions/runs/53211102768)).
Replacing the worker under load was tested with the
[reverse proxy](https://github.com/atto-poc/atto-reverse-proxy-demo.atto/blob/feat/native-data-plane-20270101/docs/DATA_PLANE.md),
not with this program.

Commits of this run: Cranelift `5aac6142`, .NET `daa83d87`, Java `3c5bcb45`, Graal `89a57de1`, and LLVM `76561f7e`, which
is the proxy branch plus [atto-source.llvm #2940](https://github.com/atto-lang/atto-source.llvm/pull/2940). Cranelift programs use the same
LLVM runtime.

## Speed

Measured on a shared 4-core Linux runner with 64 clients, median of three rounds, no errors ([run](https://github.com/the1mills/atto-ci-mirror-test/actions/runs/53211102768)).
The load program and the origins run on the same machine, so compare only numbers from this table.

| Proxy | 1 KiB, requests/s | 64 KiB, requests/s |
|---|--:|--:|
| LLVM | 35,622 | 20,569 |
| Cranelift | 35,218 | 21,042 |
| Java | 25,157 | 16,198 |
| .NET | 22,423 | 15,290 |
| Graal | 19,769 | 13,307 |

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
