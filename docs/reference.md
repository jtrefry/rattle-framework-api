# Reference

Everything in the framework, and how to configure it. If you are new here, start with the [README](../README.md).

- [Describe your API](#describe-your-api)
- [Know who is calling](#know-who-is-calling)
- [Routes](#routes)
- [Settings](#settings)
- [Save data](#save-data)
- [Test your API](#test-your-api)
- [Cloud Run](#cloud-run)
- [Work on the framework](#work-on-the-framework)

## Describe your API

Your app's state is a struct that implements the trait `Api`:

| Part of `Api` | What it is for |
|---|---|
| `TITLE`, `VERSION` | The name and version in the documentation |
| `config` | The settings, from `Config::from_env()` |
| `ready` | Whether the API can work right now. If it stores data, check the store here. `/ready` returns the answer |

`run(app)` starts the server. When it receives `SIGINT` or `SIGTERM`, it stops accepting requests and finishes the ones that are running.

## Know who is calling

Start each handler with `ApiKey(me): ApiKey`. `me` is the name that belongs to the caller's key. It contains only letters, digits, `-` and `_`, so you can use it as the name of a folder in your store.

A request without a valid key gets `401`. The answer is the same for routes that do not exist, so a stranger cannot find out which routes you have.

If you have a website on [rattle-framework-web](https://github.com/jtrefry/rattle-framework-web) with a few routes for other programs, you can use `ApiKey` there too. Implement `HasKeys` on the site's state.

## Routes

`routes!` lists your routes. The comment above each route becomes its documentation. A route marked `public` works without a key.

The framework adds three routes:

| Route | What it returns | Needs a key |
|---|---|---|
| `/health` | Whether the server is running | No |
| `/ready` | Whether the API can work, from your `ready` function | No |
| `/openapi.json` | The documentation, as OpenAPI 3.1 | Yes |

To make the documentation public, add this route: `GET "/docs.json" public => api::document::<App>`.

To run a check before every request, put it in a list in front of the routes: `routes! { App, [limit] { ... } }`. [rattle-framework-rate-limit](https://github.com/jtrefry/rattle-framework-rate-limit) has such a check.

The arguments and return values of handlers are described in [rattle-framework-axum](https://github.com/jtrefry/rattle-framework-axum#what-is-included). It also has `Remote`, for calling another JSON API.

## Settings

The settings are environment variables. If one has a value that cannot be used, the server does not start and tells you why.

| Variable | Default | What it does |
|---|---|---|
| `API_KEYS` | None | The names and keys of your callers, as `NAME:KEY,NAME:KEY`. Without it, only public routes work |
| `BIND_ADDRESS` | `127.0.0.1` | Which network address to listen on. The default accepts connections only from the same machine |
| `PORT` | `8080` | The port |
| `MAX_HEADER_BYTES` | `8192` | The largest size of a request's headers |
| `MAX_BODY_BYTES` | `1048576` | The largest size of a request's body |
| `REQUEST_TIMEOUT_MS` | `30000` | How long a caller may take to send a request, and how long an unused connection stays open |
| `MAX_CONNECTIONS` | `256` | How many connections can be open at once. Others get `503` |

**Keys** need at least 16 characters. Create one with `openssl rand -hex 32`. To replace a key without an interruption, add the new key under the same name, switch your callers to it, and then remove the old one.

**Be careful with `BIND_ADDRESS=0.0.0.0`,** which accepts connections from other machines. The server does not encrypt anything, so use this only behind a proxy that provides HTTPS, with a firewall or private network that blocks direct access.

For your own settings, use `setting(name, default)`.

## Save data

The framework does not store data itself, so that an API without data stays small. Add [rattle-framework-store](https://github.com/jtrefry/rattle-framework-store), and either [rattle-framework-store-files](https://github.com/jtrefry/rattle-framework-store-files) or [rattle-framework-store-postgres](https://github.com/jtrefry/rattle-framework-store-postgres). The example in `examples/notes` keeps its notes in files.

To accept files, add [rattle-framework-upload](https://github.com/jtrefry/rattle-framework-upload). A route that uses it is listed in the documentation with a `multipart/form-data` body.

## Test your API

You can test without a network and without a database:

- `axum::call(&app, &request)` runs a request and returns the response.
- `Keys::parse("ana:0123456789abcdef")` creates keys for a test.
- `Store::memory()` creates a store in memory.

## Cloud Run

Build your API on x86-64 Linux, copy the program next to this repo's `Dockerfile`, and build the image:

```
cp bazel-bin/my_api my_api
docker build --platform linux/amd64 --build-arg BINARY=my_api -t my-api .
```

- Cloud Run provides HTTPS and passes the requests to your API.
- The image sets `BIND_ADDRESS=0.0.0.0`, because Cloud Run needs it. If you write your own `Dockerfile`, set it there too.
- The program does not run as an administrator.
- Files in the container are lost when it restarts. Keep your data in PostgreSQL.

## Work on the framework

Run the tests with `bazel test //:api_test //:notes`. GitHub Actions runs the same command for every pull request.

CI uses a prebuilt compiler from the [`rattle-3237c14`](https://github.com/jtrefry/rattle-framework-api/releases/tag/rattle-3237c14) release and checks its SHA-256 before using it. It uses one fixed commit of each library. To move them all to the newest versions, run `../rattle-framework/scripts/pins.py update .`.

Rattle does not have a package registry yet. A library is published as a git tag, such as `v0.4.0`.
