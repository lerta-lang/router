# router

An HTTP router for [Lerta](https://lerta.org)'s `std:http`: handlers by method and path pattern.

```lerta
import Response, serve from 'std:http'
import Router from 'router'

router := Router()
router.get '/notes', (_) -> Response(body: 'all notes')
router.get '/notes/:id', ({ params }) -> Response(body: "note #{params['id']!}")
router.post '/notes', ({ request }) -> Response(status: 201, body: (await request.text())!)

server := serve(router.handle)
print "listening on #{server.port}"
```

## Install

In `package.llit`:

```lerta
dependencies:
  'router': 'github.com/lerta-lang/router@0.2.0'
```

## Handlers

A handler takes the request, the values of its pattern's parameters, and those of the query, and takes apart what it uses: `({ request, params }) -> ...`, `({ query }) -> ...`, or `(_) -> ...`. It gives a `Response`, or a `Promise` of one.

- `params` and `query` are maps of names to values, decoded.
- `query` reads the query as an HTML form encodes it, `+` for a space; of a name given more than once, the last value is taken. A request that a route takes whose query does not decode gets 400; one that no route takes gets 404 or 405 as any other. A handler that needs every value of a repeated name reads them from `request.url`, as `URL.parse(request.url)!.query_pairs()` of std:url gives them.

## Patterns

A pattern is `/` and segments between `/`s:

| Segment | Takes |
|---|---|
| `notes` | that segment |
| `:id` | one segment that is not empty, as `params['id']` |
| `*path` | last only: what is left of the path, maybe nothing, as `params['path']`; `/files/*path` takes `/files` too |

- The most specific pattern of the request's method answers, whatever order the routes were added in: at each segment a literal, then a parameter, then a rest.
- Parameters are percent-decoded; a path that does not decode gets 400.
- The query is not matched: a handler reads it from `query`.
- `/notes` and `/notes/` are different paths.

## Answers of the router itself

- 404 for a path that no pattern takes.
- 405, with `Allow`, for a path that patterns take for other methods only, naming every method that they take.
- `HEAD` takes the handler of `GET`.

## Mounting

`router.mount('/teams/:team', other)` gives the paths under the prefix to another router, as the path after it (`/` for the prefix itself, with or without its `/` at the end), with the prefix's parameters among its own; one of the other router's of the same name takes its place.

- The router's own routes under the prefix answer first.
- The other router answers with the routes it has when a request comes, those added after it was mounted too.
- A prefix has no rest, nor `/` at its end but `/` itself, and a router cannot be mounted where a rest would take its paths, nor in itself.

## License

MIT or Apache-2.0, at your option.
