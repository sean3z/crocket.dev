# Responses

The return type is the response. crocket maps a fixed set of types. Anything else is a compile error unless you specialize `Responder`.

## Return types

| You return | The client gets |
|---|---|
| `std::string`, `std::string_view`, `const char*` | 200, `text/plain; charset=utf-8` |
| A plain struct, `Json<T>`, `std::vector<T>` | 200, `application/json` |
| `std::optional<T>` | 200, or 404 when it is empty |
| `std::expected<T, ApiError>` (`Result<T>`) | The value, or that error |
| `Created<T>` | 201, with `Location` when you set one |
| `NoContent` | 204, empty body |
| `Cacheable<T>` | The payload, plus validators and optional ranges |
| `Task<T>` | Whatever `T` is, after the task finishes |
| `Response` | Exactly what you built |

```cpp
[[= http::post("/heroes")]]
auto create(Db& db, Json<Hero> body) -> Created<Hero> {
  auto hero = db.insert(*body);
  return {hero, "/heroes/" + std::to_string(hero.id)};
}
```

An empty `optional` is a 404. You don't write the status yourself. `Status<T>` sets a status code on a successful payload when none of the wrappers fit.

## Errors

Error bodies are RFC 9457 problem details (`application/problem+json`): `title`, `status`, `detail`, `code`, `request_id`, and `errors` when a validation failure has per-field notes.

```json
{"title":"Unprocessable Content","status":422,
 "detail":"field '/email': must be an email address",
 "code":"json.validation","request_id":"5f0c"}
```

Codes are stable and dotted: `path.invalid`, `query.invalid`, `json.invalid`, `auth.expired`, `body.too_large`. An uncaught exception is 500 `internal`. Its `what()` never reaches the client, except in the dev profile, where `ApiError::detail` is included.

Return `std::unexpected(ApiError::bad_request("hello.name", "name is required"))` when the handler wants a specific code. The status, the message, and the code are the whole error.

## Caching and ranges

Every 200 answer to GET or HEAD carries an ETag, a hash of the body, unless the handler set its own. Bodies longer than `limits.etag_max_bytes` (1 MiB) get no automatic ETag. Hashing is about a microsecond per 10 KiB. A client that sends the tag back in `If-None-Match` gets 304 with no body.

Wrap the payload in `Cacheable` for the rest:

```cpp
[[= http::get("/reports/{id}")]]
auto report(std::uint64_t id, State<Store> store) -> Cacheable<std::string> {
  auto r = store->find(id);
  return {r.contents, {.last_modified = r.updated_at, .ranges = true}};
}
```

`last_modified` is sent as `Last-Modified` and answers `If-Modified-Since`. When the client sends `If-None-Match`, that decides instead. `ranges = true` serves one byte range as 206. A range past the end is 416 `range.unsatisfiable`. Several ranges in one request get the whole body.

## Static files

`.mount(prefix, files{...})` serves a directory, or bytes embedded with `#embed`, under that URL prefix. Routes match before files, whichever you mount first, so a handler never waits on the filesystem. A path no route claims and no file covers is the ordinary 404, unless that mount sets `fallthrough`. That is how `/` can serve a frontend next to an API without swallowing `/healthz`.

The mount's first argument is the URL prefix. `/static` matches `/static` and `/static/...`. `/staticfile` is a different path. When several mounts match, the longest prefix is tried first. A route at the same path wins even when the files were mounted first.

A directory on disk is the shortest version. `root` is opened once at ignite and held for the life of the process. A file added inside it shows up on the next request. Replacing the directory itself, by removing it and creating another at the same path, does not retarget the server. Set one of `root` and `assets`. Setting both fails ignite, and so does setting neither.

```cpp
.mount("/", files{
    .root = "public",
    .precompressed = true,
    .cache = {{"*.html", "no-cache"},
              {"assets/*", "public, max-age=31536000, immutable"}}})
```

`precompressed` is off by default. When it is on, a sibling `app.js.br` is served before `app.js.gz` when `Accept-Encoding` allows it, so you compress once at build time. `q=0` rejects that coding. A missing `Accept-Encoding` stays uncompressed. The response keeps the original file's `Content-Type`, sets `Content-Encoding`, and sets `Vary: Accept-Encoding`, including on the uncompressed response from that mount. Each encoding has its own ETag, with `-br` or `-gzip` inserted before the closing quote, so `If-None-Match` for the plain file does not match the encoded one. A compressed response is sent whole, status 200, with no `Accept-Ranges`. An uncompressed response from the same mount still honors one range. Edits to a file show up without a restart.

`fallthrough` is off by default. A missing file is then a 404, and a later mount is not tried. With it on, the next files mount whose prefix matches is tried, longest prefix first. The next mount sees the original path, so a `/` mount looks up `app/missing.js` under its own root when `/app` fell through.

```cpp
.mount("/app", files{.root = "app", .fallthrough = true})
.mount("/", files{.root = "public"})
```

A dotfile, a `..` segment, or a decoded name that is not a single component stops the search. The response is 404.

Embedding puts the frontend inside the binary instead, so there's nothing to copy next to it when you ship:

```cpp
static constexpr unsigned char index_html[] = {
#embed "web/index.html"
};

.mount("/", files{
    .assets = {asset("index.html", index_html)},
    .cache = {{"*.html", "no-cache"}},
    .headers = {{"*.html", {{"content-security-policy",
                             "default-src 'self'"}}}}})
```

`asset()` points at the array. A string literal's trailing NUL would be part of the file, so embed the file rather than quoting it. Only GET and HEAD read files.

A few fields you'll use immediately:

- `index` defaults to `index.html`. A directory URL that ends in `/` serves it. Without the slash the response is 308 to the path with a slash, and that 308 carries `cache_control`. An empty `index` means a directory is not a file.
- `cache_control` is the `Cache-Control` used when no `.cache` rule matches. Empty means `no-cache`.
- `*` in a cache or header glob matches any run of characters except `/`. `*.html` matches `index.html` and not `dir/index.html`. The first matching rule wins.
- `.headers` sets those fields on the file response, not on a directory redirect. The first matching rule wins. Shield leaves a header the response already carries, so a rule replaces Shield's content security policy for files that match. Shield's default is `default-src 'none'`, which blocks a page from loading its own scripts and styles. Set a policy the page can live with.
- Dotfiles are hidden unless `.dotfiles` is set. A symlink is followed only when the target stays inside the root. `%2e%2e%2f` is a miss.
- `max_bytes` defaults to 32 MiB. A larger file on disk is 500 `static.too_large`. A larger embedded asset fails ignite.
- `.spa` serves the index for a GET or HEAD that missed and whose last segment has no dot. A missing `app.js` stays a 404. Routes, including `/healthz`, still win. `spa` needs the index to exist at ignite.
- `.types` adds or replaces a content type by extension, with no leading dot (`{{"weba", "audio/webm"}}`). The built-in table covers the usual web types. Text types include `charset=utf-8`. `application/json` has no charset, matching crocket's other JSON responses. An unknown extension, or a file with no extension, is `application/octet-stream`.

Small disk files are kept in memory so a repeat hit can stay on the event loop. `memory` is on outside the dev profile. `memory_file` is the largest file it holds (256 KiB) and `memory_bytes` is the cap for the whole mount (8 MiB). The key is the path relative to the mount, plus the encoding, so a `.br` sibling is a different entry from the plain file. A hit newer than `memory_revalidate` (1 second) is served with no syscall. After that, one `fstat` compares size and mtime. A match keeps the cached bytes. A change or a delete drops the entry. Inside that window a changed or deleted file can still be served. `memory_revalidate` of 0 checks on every request. A write that changes neither size nor mtime is the same file, which is also what the ETag means. The dev profile ignores these fields and reads the disk on every request, including `HEAD`, then drops the body.

A disk open runs on a worker, so a slow disk stays off the event loop. A fresh memory hit stays on the loop, and so does an embedded file. Logs and metrics label the mount as `/{path}` or `/static/{path}`.

Embedded files send a strong ETag, the same hash crocket generates for other bodies, and no `Last-Modified`. Disk files send an ETag of size and mtime, with nanoseconds, and `Last-Modified`. `If-None-Match` and `If-Modified-Since` answer 304. Outside the dev profile that decision uses the size and mtime from `fstat`: the body is not read, and a compressed sibling is not opened. One `Range` is 206 once the file fits in `max_bytes`. Several ranges in one request get the whole file. `HEAD` sends no body. Outside dev, `Content-Length` comes from the stat and the file is not read. In dev, `HEAD` still reads the file, then drops the body, so `Content-Length`, `ETag`, and `Last-Modified` match that read. An ETag built from size and mtime stays the same when the bytes change without either of those changing.

h2o's own file handler is not used. It can't serve embedded bytes, and that code stays out of the binary.
