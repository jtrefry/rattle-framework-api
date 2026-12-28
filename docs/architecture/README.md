# How is Rattle API put together?

## What is the design?

An app built with Rattle API is one program. That program contains the server, the framework, and your own code. The framework is a library, so your API lives in its own repo and depends on this one.

```mermaid
flowchart TB
    client[Client]
    cloudRun[Cloud Run]
    app[Your API, on rattle-framework-api]
    records[Files or PostgreSQL]
    client --> cloudRun --> app --> records
    classDef box fill:none,stroke:#64748b,stroke-width:1.5px
    class client,cloudRun,app,records box
```

## Why is it built this way?

One program is easy to run. You copy one file to a server, or you put that file in a container.

HTTPS is left to a proxy, such as Cloud Run or Caddy, because Rattle does not support TLS yet.

The framework does not store data. Your API chooses a library for that, or it chooses none. An API without data stays small.

## How does a request travel through the code?

A request arrives at the server, then the route table chooses a handler, then your function returns a value. The diagram shows that path. The steps below name the library that does each part.

```mermaid
flowchart TB
    client[Client]
    cloudRun[Cloud Run]
    run[run]
    routes[Route table]
    handler[Handler]
    response[Response]
    client --> cloudRun --> run --> routes --> handler --> response
    classDef box fill:none,stroke:#64748b,stroke-width:1.5px
    class client,cloudRun,run,routes,handler,response box
```

1. `run` or `run_until`, in `rattle-framework-axum`, accepts the connection. `rattle-framework-http` reads the request and checks its size and timing.
2. The table of routes finds the function that handles the request.
3. The function's first argument, `ApiKey`, checks the caller's key. The other arguments read the path, the query, and the body.
4. Your function runs and returns a value, which the server sends back as the response.

If any step fails, the caller gets an error, and the later steps do not run.

## Where do handlers save data, and how do they call other APIs?

Your handlers save data through `rattle-framework-store`. You choose where the data is kept when you build the app: in files, or in PostgreSQL. Tests use a store in memory. `Remote`, in `rattle-framework-axum`, calls other JSON APIs.

```mermaid
flowchart TB
    handler[Handler]
    store[rattle-framework-store]
    files[Files]
    postgres[PostgreSQL]
    memory[Memory, in tests]
    remote[Remote]
    other[Another API]
    handler --> store
    handler --> remote --> other
    store --> files
    store --> postgres
    store --> memory
    classDef box fill:none,stroke:#64748b,stroke-width:1.5px
    class handler,store,files,postgres,memory,remote,other box
```

## How is the code tested?

There are two kinds of tests. Unit tests check functions such as parsing and routing without a network. Integration tests start a real server on a free port and check its responses.

## Where can I read more?

- [How the libraries fit together](https://github.com/jtrefry/rattle-framework/blob/main/docs/dependencies.md)
- [Coding patterns](patterns.md)

If you add a diagram, use Mermaid without a theme, with `fill:none`, strokes only, and no label `color`, so that it is readable in both light and dark mode.
