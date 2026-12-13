# metrics

Request metrics for [turbine](https://github.com/turbineserver/turbine): a middleware that counts and
times the requests of a router's subtree, labelled by the route that answered them, and a handler that
exposes them to Prometheus. The metrics are kept in an `avin.metrics` registry from avin's standard
library, which may hold the program's own counters, gauges and histograms beside them.

```hocon
dependencies {
  metrics { git = "github.com/turbineserver/metrics", version = "0.0.1" }
}
```

## Using it

A `Metrics` holds the request families. Its `middleware` is a turbine `Middleware`, attached with
`use` like any other, and its `handler` answers the exposition, mounted as a route:

```avin
import avin.net.http
import avin.net.http.{Response, ServerRequest}
import dev.turbineserver.metrics.Metrics
import dev.turbineserver.turbine.{get, put, router, scope, use}

user(r: ServerRequest) -> Response = Response.text(200, s"user ${r.param("id")}")

saveUser(r: ServerRequest) -> Response = Response.text(200, s"saved ${r.param("id")}")

val requests = Metrics()

val app = router
  get("/metrics", requests.handler)
  scope("/api")
    use(requests.middleware)
    get("/users/:id", user)
    put("/users/:id", saveUser)

main()
  val table = app.compile().ok.get
  val server = http.serve("127.0.0.1", 8080, table.handle).ok.get
  server.join()
```

After `GET /api/users/7`, `GET /api/users/8` and `GET /api/nothing`, `GET /metrics` answers, among
its lines:

```text
http_requests_total{method="GET",route="/api/users/:id",status="2xx"} 2
http_requests_total{method="GET",route="unmatched",status="4xx"} 1
```

As a builder, the same router is
`router().get("/metrics", requests.handler).mount("/api", router().use(requests.middleware).get("/users/:id", user).put("/users/:id", saveUser))`.

## What is counted

The middleware keeps three families in its registry:

| Family | Kind | Labels | Meaning |
|---|---|---|---|
| `http_requests_total` | counter | `method`, `route`, `status` | Requests answered. |
| `http_request_duration_seconds` | histogram | `method`, `route` | Time from the request reaching the middleware to its response. |
| `http_requests_in_flight` | gauge | | Requests being answered now. |

`route` is the full pattern of the route that matched, mount prefixes included, so `/api/users/7` and
`/api/users/8` are both `/api/users/:id`, and the series stay as few as the routes however many paths
clients ask for. A request no route matched, which the route table answers `404` or `405` itself, is
counted under `unmatched`. `method` is the request's method where HTTP defines it (`GET`, `HEAD`,
`POST`, `PUT`, `DELETE`, `CONNECT`, `OPTIONS`, `TRACE`, `PATCH`) and `_other` otherwise; a `HEAD`
answered by a `GET` route is `HEAD` on that route's pattern. `status` is the status class, `2xx`.

`Metrics(...)` takes these options, each with a default:

| Option | Default | Meaning |
|---|---|---|
| `buckets` | `defaultBuckets`, 5 ms to 10 s | The histogram's upper bounds, in increasing order, each above zero. |
| `clock` | `monotonic` | The clock read before and after the handler. |
| `registry` | a new `Registry()` | Where the families are kept. |
| `maxSeries` | `defaultMaxSeries` of `avin.metrics` | The most series a family holds. |
| `unmatched` | `"unmatched"` | The route label of a request no route matched. |

Buckets out of order, or one not above zero, trap where the `Metrics` is made, and so does a second
`Metrics` in one registry, as making any name twice does. `observe(method, route, status, took)`
counts a request answered some other way, `inFlight` is the gauge's value and `render` the registry in
the Prometheus text format. `metricsHandler(registry)` exposes any registry without a `Metrics`,
answering `200` of the type `MetricsContentType`.

## Where it applies

The middleware covers every request under the prefix where its router is mounted, the route table's
own `404` and `405` included. Used in the root router it counts every request the server answers,
scrapes of `/metrics` among them when that route is declared there too. A router mounted at `/`
shares its parent's prefix, and a `404` there runs only the middleware the two share: to count every
`404`, `use(requests.middleware)` in the root router. Wrapping the table's `handle` in the middleware
instead counts every request as `unmatched`, since it runs before any route is matched.

A handler that traps is answered `500` by the server, outside the middleware, which never returns. The
middleware registers a failure observer on each request, which the server tells: the request is counted
as `5xx` under the route it matched, and leaves `http_requests_in_flight`, as any other. With nested
routers each using the middleware, each counts the trapped request it covers.
