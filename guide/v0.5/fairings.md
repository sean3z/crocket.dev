# Fairings

Fairings are structured middleware. A fairing is any movable type with one or more of the hooks below. There is no base class and no `info()` function.

## Hooks

| Hook | When | Can |
|---|---|---|
| `on_ignite(Ignite&)` | During ignite, in attach order | Inspect state, config, and routes. `ig.fail` aborts launch. |
| `on_request(Request&)` | Before routing, in attach order | Rewrite the request, or return a `Response` and stop the chain. |
| `on_response(const Request&, Response&)` | After the response exists, in reverse attach order | Rewrite the response. |
| `on_shutdown()` | After the drain, in reverse attach order | Flush and close. |

`on_request` can answer the request. Returning a `Response` stops the chain, which is how maintenance mode and CORS preflights work. `on_response` runs on every response, including the engine's 413, 503, and 504, so logs and metrics don't miss a request. The first fairing you attach sees the request first and the response last.

Fairings run concurrently on worker threads. Keep shared state thread-safe. They are short and synchronous. They don't parse request bodies.

A response timer:

```cpp
struct Timer {
  auto on_response(const Request& rq, Response& rs) -> void {
    auto us = std::chrono::duration_cast<std::chrono::microseconds>(
                  Clock::now() - rq.received)
                  .count();
    rs.headers.set("x-response-time", std::format("{} us", us));
  }
};
```

## Shield

Shield is attached by default, last, so its `on_response` runs first. It sets:

- `X-Content-Type-Options: nosniff`
- `X-Frame-Options: DENY`
- `Content-Security-Policy: default-src 'none'; frame-ancestors 'none'`
- `Referrer-Policy: no-referrer`
- `Strict-Transport-Security: max-age=31536000` on HTTPS, never for localhost

A header the response already carries is left alone. That is how a handler, or a static-file `.headers` rule, replaces the content security policy for HTML and leaves every other response on the default. `Shield::none()` sends nothing. Attach your own to change one field:

```cpp
app.attach(Shield{}.set("content-security-policy", "default-src 'self'")
               .remove("x-frame-options"));
```

The default policy blocks a browser page from loading its own scripts and styles. A page you serve has to set a policy it can live under. This site's HTML uses `default-src 'self'` with no inline script or style.

## CORS, logs, and metrics

`Cors` is deny-by-default. `Cors::allow_origins({...})` takes methods, headers, exposed headers, credentials, and a max age. It answers preflights itself, or 403 `cors.denied` for an origin that is not on the list. It refuses at ignite to combine credentials with `*`. Without `Cors`, no cross-origin headers are sent.

`Logger` writes one line per request: request and trace ids, method, route template (never the raw path), handler, status, error code, duration, bytes, protocol, client, user agent, and the authenticated subject. `Authorization`, `Proxy-Authorization`, and `Cookie` are removed from log lines. Field names that look like credentials are redacted, and `-` and `_` count as the same character, so `X-Api-Key` matches `api_key`.

`Metrics` serves Prometheus text at `GET /metrics`, labeled by route template. The series include `crocket_http_requests_total`, a duration histogram, in-flight requests, extractor failures, connections, worker gauges, and `crocket_build_info{version,commit,compiler,hostname}`. `crocket_saturation` (0 to 1) combines the capacity signals for an HPA or KEDA target; see [Scaling](/guide/v0.5/scaling/). Scrape each pod from one Prometheus. Two scrapers would each see half of a counter that is not shared.

`CROCKET_METRICS_LABELS` adds labels. A Kubernetes Service named `crocket` injects `CROCKET_PORT=tcp://...`, which crocket refuses to start with. Set `enableServiceLinks: false`, or name the Service something else.

## Logging

`log::debug`, `log::info`, `log::warn`, and `log::error` write structured lines from anywhere: a handler, code it calls, a fairing, or outside any request.

```cpp
#include <crocket/crocket.hpp>

#include <cstdint>
#include <string>
#include <thread>

using namespace crocket;

namespace api {

struct Order {
  std::int64_t id;
  std::string plan;
};

[[= http::post("/orders")]]
auto create(Json<Order> body) -> Order {
  log::info("created order {order_id} on plan {plan}", body->id, body->plan);
  auto ctx = log::context();
  std::thread([ctx, plan = body->plan] {
    log::Scope scope{ctx};
    log::info("queued welcome email for plan {plan}", plan);
  }).detach();
  return *body;
}

}  // namespace api

auto main() -> int {
  return build(Config::from_env())
      .attach(Logger{})
      .mount("/", reflect_routes<^^api>())
      .launch();
}
```

In the release profile, the first line comes out as JSON:

```json
{"ts":"2026-12-16T14:03:07.250Z","level":"info","msg":"created order 42 on plan pro",
 "request_id":"5f0c…","trace_id":"4bf92f35…","route":"/orders","handler":"api::create",
 "order_id":42,"plan":"pro"}
```

Each `{name}` is a field as well as part of the message. Arguments can be anything JSON can encode, structs included. A placeholder count that doesn't match the arguments, a repeated name, or a name crocket writes itself (`ts`, `level`, `msg`, `request_id`, `trace_id`, `route`, `handler`, `subject`) is a compile error. Write `{{` and `}}` for literal braces.

While crocket runs a handler and its fairings, every line carries that request's id, trace id (from a W3C `traceparent` header), route, handler, and authenticated subject, at any depth of the call stack. Outside a request, lines carry none of these and go to the last app that ignited. A thread the handler starts doesn't inherit the context. Copy it with `log::context()`, then make it current on that thread with a `log::Scope`, which lasts until the scope ends.

A field whose name contains `password`, `secret`, `token`, `authorization`, `cookie`, or `api_key` is written as `"[redacted]"`, in the message too and inside structs. Case doesn't matter, and `-` and `_` count as the same character. A secret logged under some other name, such as `{value}`, isn't scanned. The header scrubbing described under [Logger](#cors-logs-and-metrics) applies to these lines too.

Lines are written by a background thread, so a slow terminal or log shipper never holds up a request. Under load it collects lines in batches, about a millisecond apart, and writes them in the order they were logged across all threads. `LocalClient` waits until the log lines are written before `dispatch()` returns, and `app.flush_logs()` waits for everything logged so far.

In the dev profile, lines are readable text instead of JSON: `14:03:07.250 INFO  created order 42 on plan pro [5f0c…]`.

`Config::log` controls the rest:

| Option | Default | Meaning |
|---|---|---|
| `level` | `info` (`debug` in dev) | Lines below it are skipped, request lines included. Successful requests are logged at `info`, 4xx at `warn`, 5xx at `error`. Env: `CROCKET_LOG_LEVEL` |
| `sample` | `1.0` | Share of `Logger` request lines kept for responses below 400, chosen by request id, so the same request is kept on every instance. Errors are always kept, and so are requests slower than `slow`. Env: `CROCKET_LOG_SAMPLE` |
| `slow` | 500 ms | With `sample` below 1, a request that takes at least this long is logged whatever the sample decides. `0` turns that off. Env: `CROCKET_LOG_SLOW` |
| `redact` | `password`, `secret`, `token`, `authorization`, `cookie`, `api_key` | Field names written as `"[redacted]"` |
| `buffer` | 10,000 | Lines waiting for the writer. Env: `CROCKET_LOG_BUFFER` |
| `when_full` | `drop` | `drop` discards new lines while the buffer is full, then writes a warning with the count and adds it to `crocket_log_lines_dropped_total`. `block` makes the logging thread wait instead |
| `sink` | stderr | Called on the writer thread with each line, for example to ship it somewhere else |

```cpp
Config cfg = Config::from_env();
cfg.log.level = log::Level::debug;
cfg.log.sample = 0.1;
cfg.log.redact = {"password", "card"};
cfg.log.when_full = log::WhenFull::block;
```

## Health checks

Every app gets two built-in routes.

- `GET /healthz` answers 200 `{"status":"ok"}` while the process is serving. Use it for liveness.
- `GET /readyz` answers 200 `{"status":"ready","checks":{...}}` when every readiness check passes, and 503 `not_ready` when one fails. The checks are each managed type with `bool ready() const`, and the database pool's `select 1`. During the drain on shutdown it answers 503 `server.draining`.

Static files mounted at `/` do not swallow these. Routes match first.
