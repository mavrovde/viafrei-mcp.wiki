# Run the server yourself

Most people never need this: the hosted server at `https://mcp.viafrei.de/mcp`
needs no key and no account (see [[Connecting your assistant]]). This page is for
running your own copy of the same server, for example behind your own firewall or
to try a build.

The server holds no data of its own. Every answer comes from the **ViaFrei API**;
the server turns API responses into MCP tools, resources and prompts. So a copy
of the server needs two things: somewhere to run, and an API to read.

## What you need

| | |
|-|-|
| The API | `VIAFREI_API_URL`, default `https://api.viafrei.de` |
| An API key | `VIAFREI_API_KEY`, sent as the `x-api-key` header. Without it the server starts, but every tool call is refused with `not_configured` and no request is sent; only the API's health, readiness and meta calls work without a key |
| Optional | `VIAFREI_API_TIMEOUT_MS`, the per-request timeout in milliseconds |

The key is issued by whoever runs the API you point at. The hosted server at
`mcp.viafrei.de` holds its own; it is not shared.

## Run the container image

Each release is an image, `ghcr.io/mavrovde/viafrei-mcp:<version>`, for
linux/amd64 and linux/arm64, signed keyless with cosign. Verify it, then run it
(replace `<version>` with a release from the
[releases page](https://github.com/mavrovde/viafrei-mcp/releases)):

```sh
cosign verify ghcr.io/mavrovde/viafrei-mcp:<version> \
  --certificate-identity https://github.com/mavrovde/viafrei-mcp/.github/workflows/image.yml@refs/tags/v<version> \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com

docker run --read-only --tmpfs /tmp -p 127.0.0.1:8787:8787 \
  -e MCP_HOST=0.0.0.0 -e MCP_ALLOW_PUBLIC=1 \
  -e VIAFREI_API_URL=https://api.viafrei.de \
  -e VIAFREI_API_KEY \
  ghcr.io/mavrovde/viafrei-mcp:<version>
```

`-e VIAFREI_API_KEY` with no value passes the variable from your shell, so the key
does not land in your shell history. The image runs as uid 10001 with a read-only
root file system, writes only log lines to stdout, and listens on port 8787.

`MCP_HOST=0.0.0.0` is needed inside the container so the published port reaches
it, and a bind beyond loopback is refused unless `MCP_ALLOW_PUBLIC=1` is set,
because `/mcp` has no authentication of its own. The `-p 127.0.0.1:8787:8787`
above keeps it on your machine; put a proxy in front before you expose it.

## Check that it runs

```sh
curl -s http://127.0.0.1:8787/healthz   # {"status":"ok"}  liveness, no I/O
curl -s http://127.0.0.1:8787/readyz    # {"status":"ok"}  asks the API's own /readyz
```

- `/healthz` answers from the process alone. The image's Docker `HEALTHCHECK`
  uses it.
- `/readyz` asks the API. It answers `200` with `ok`, or `503` with `slow` (the API
  did not answer within the deadline) or `degraded` (it refused or was
  unreachable).

Then connect a client to `http://127.0.0.1:8787/mcp` (Streamable HTTP). The legacy
HTTP+SSE pair is `/sse` and `/messages`. The same server also runs over stdio.

On SIGTERM the server stops listening, writes its last usage counts and exits 143.

## Behind a proxy

Set the public origin in two places, and tell the server which proxies to
believe:

```sh
-e MCP_PUBLIC_URL=https://mcp.example.org \
-e MCP_ALLOWED_ORIGINS=https://mcp.example.org \
-e MCP_TRUSTED_PROXY_CIDR=10.0.0.0/8
```

## Settings

All are environment variables. A value out of its bounds stops the server at start
and names the key. `HOST`, `PORT` and `LOG_LEVEL` are read when their `MCP_`
twins are unset.

| key | default | what it bounds |
|-|-|-|
| `MCP_HOST`, `MCP_PORT` | `127.0.0.1`, `8787` | the bind |
| `MCP_ALLOW_PUBLIC` | `0` | `1` allows a bind beyond loopback |
| `MCP_PUBLIC_URL` | none | the public URL; its host is an accepted `Host` header |
| `MCP_ALLOWED_ORIGINS` | the loopback origins | browser `Origin`s, comma-separated; any other is 403 |
| `MCP_LOG_LEVEL` | `info` | log level |
| `MCP_MAX_BODY_KB` | `64` | request body size (8 to 1024); larger is 413 |
| `MCP_SESSION_TTL_S`, `MCP_SESSION_SWEEP_S` | `1800`, `60` | idle session lifetime and its sweep |
| `MCP_MAX_SESSIONS`, `MCP_MAX_SESSIONS_PER_ADDRESS` | `500`, `0` (no cap) | open sessions in all and per address |
| `MCP_IP_MAX_INFLIGHT`, `MCP_IP_RATE_PER_MIN`, `MCP_IP_RATE_BURST` | `8`, `240`, `60` | per client address; past it 429 with `Retry-After` |
| `MCP_TRUSTED_PROXY_CIDR` | none | addresses or CIDR blocks whose `X-Forwarded-For` is believed |
| `VIAFREI_API_URL` | `https://api.viafrei.de` | the API to read |
| `VIAFREI_API_KEY` | none | the API key |
| `VIAFREI_API_TIMEOUT_MS` | the client's default | per-request timeout to the API |

## Data terms

A copy of the server serves the same data under the same conditions. Show the
attribution line of every result and any `purposeNote` or `conditionNote` it
carries; the licences are listed in
[SOURCES.md](https://github.com/mavrovde/viafrei-mcp/blob/main/SOURCES.md).
The full table is also in the
[README](https://github.com/mavrovde/viafrei-mcp#the-server-itself).
