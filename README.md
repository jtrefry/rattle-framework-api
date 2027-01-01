<p align="center">
  <img src="docs/brand/banner.jpg" width="100%" alt="Rattle API: Describe the API. Let AI write it. Let the compiler check it. The picture is of Stardust, a violet rattlesnake under a meteor shower.">
</p>

<h1 align="center">Rattle API</h1>

<p align="center">
  <b>Describe the API. Let AI write it. Let the compiler check it.</b><br>
  An open source API framework for <a href="https://github.com/anthropics/rattle">Rattle</a>, designed for building with AI coding agents.
</p>

<p align="center">
  <a href="https://github.com/jtrefry/rattle-framework-api/actions/workflows/test.yml"><img src="https://github.com/jtrefry/rattle-framework-api/actions/workflows/test.yml/badge.svg?branch=main" alt="Tests"></a>
  <img src="https://img.shields.io/badge/never_panics-proved-12a071" alt="Never panics: proved">
  <img src="https://img.shields.io/badge/status-research_preview-orange" alt="Status: research preview">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
</p>

<p align="center">
  <a href="#the-design">The design</a> · <a href="#a-complete-api">A complete API</a> · <a href="#start-your-own">Start your own</a> · <a href="#how-do-i-add-this-library-to-my-app">How do I add this library to my app?</a> · <a href="docs/reference.md">Reference</a> · <a href="llms.txt">For AI agents</a> · <a href="https://rattletrail.com"><b>Play the showcase</b></a>
</p>

---

## The design

Rattle API is a framework for JSON APIs. You describe your data as types, write one function for each route, and list the routes in one table. The framework does the rest: it checks API keys, checks every request against your types, and generates the documentation.

It is written in [Rattle](https://github.com/anthropics/rattle), Anthropic's research language. Rattle looks like Rust, and its compiler can prove things about your code.

## Why it is built this way

AI agents can write an API in minutes. The difficult part comes afterwards: is every route protected? Can an unexpected request crash the server? Does the documentation match the code? Someone has to check, and people miss things.

This framework answers those questions with the compiler instead:

- **Every route needs an API key,** unless you mark it `public`. If you forget, the app does not build. Each key has a name, so your code knows who is calling.
- **Your code cannot panic.** A panic is a crash caused by a coding mistake, such as an index that is out of range. With `#![never_panics]` at the top of your app, the compiler proves that this cannot happen, or it does not build the app.
- **The documentation is always correct.** It is generated from your types and comments, and your API serves it at `/openapi.json`.

When the build fails, your agent reads the error, fixes the code, and tries again. You can spend your review on what the API does.

Building a website instead? Use [rattle-framework-web](https://github.com/jtrefry/rattle-framework-web). Both frameworks use the same small libraries, and one app can use both.

## A complete API

This API stores notes. Every caller has their own notes and cannot see anyone else's.

```rust
#![dialect(Rust)]
#![never_panics]

use std::io;
use std::path::Path as FilePath;
use std::process::ExitCode;
use std::sync::Arc;

use json::{FromJson, Schema, ToJson};
use store::{Folder, Store};
use store_files::Files;
use api::axum::{self, FromForm, HttpError, Json, Path, Query, State};
use api::{routes, run, setting, Api, ApiKey, Config};

#[derive(Clone)]
struct App {
    config: Arc<Config>,
    store: Arc<Store<Files>>,
}

impl Api for App {
    const TITLE: &'static str = "Notes";
    const VERSION: &'static str = "1.0.0";

    fn config(&self) -> &Config {
        &self.config
    }

    fn ready(&self) -> io::Result<()> {
        self.store.ready()
    }
}

#[derive(FromJson, ToJson, Schema)]
struct Note {
    /// Plain text.
    text: String,
}

#[derive(FromForm)]
struct Page {
    /// The last id of the page before.
    after: Option<String>,
}

/// Everybody has a folder of their own.
fn notes_of(who: &str) -> io::Result<Folder> {
    Folder::root().folder("notes")?.folder(who)
}

fn notes(ApiKey(me): ApiKey, State(app): State<App>, Query(page): Query<Page>) -> Result<Json<Vec<(String, Note)>>, HttpError> {
    Ok(Json(app.store.list(&notes_of(&me)?, &page.after.unwrap_or_default(), 100)?))
}

fn note(ApiKey(me): ApiKey, State(app): State<App>, Path(id): Path<String>) -> Result<Json<Note>, HttpError> {
    app.store.get(&notes_of(&me)?.key(&id)?)?.map(Json).ok_or_else(|| HttpError::not_found("no such note"))
}

fn save(ApiKey(me): ApiKey, State(app): State<App>, Path(id): Path<String>, Json(note): Json<Note>) -> Result<Json<Note>, HttpError> {
    let key = notes_of(&me)?.key(&id)?;
    app.store.change(|change| change.put(&key, &note))?;
    Ok(Json(note))
}

fn delete(ApiKey(me): ApiKey, State(app): State<App>, Path(id): Path<String>) -> Result<&'static str, HttpError> {
    let key = notes_of(&me)?.key(&id)?;
    app.store.change(|change| {
        if change.get::<Note>(&key)?.is_none() {
            return Err(HttpError::not_found("no such note"));
        }
        change.remove(&key);
        Ok("deleted")
    })
}

routes! { App {
    /// My notes, 100 at a time
    GET "/notes" => notes,
    /// Read a note
    GET "/notes/{id}" => note,
    /// Write a note
    PUT "/notes/{id}" => save,
    /// Delete a note
    DELETE "/notes/{id}" => delete,
} }

fn start() -> io::Result<()> {
    let config = Arc::new(Config::from_env()?);
    let files = Files::open(FilePath::new(&setting("DATA_DIR", "data")))?;
    run(App { config, store: Arc::new(Store::new(files)) })
}

fn main() -> ExitCode {
    axum::exit(start())
}
```

CI builds this program on every change. In about 100 lines you get:

- Routes to list, read, write and delete notes
- An API key on every route
- Requests that are checked against your types, with errors such as `$.text: expected a string`
- Documentation at `/openapi.json`, and health checks at `/health` and `/ready`
- Logs, request IDs, size limits, timeouts, and a clean shutdown

The notes are saved with [rattle-framework-store](https://github.com/jtrefry/rattle-framework-store), a separate library. If your API does not store anything, leave it out and your program is smaller.

## What the framework takes care of

| Easy to forget | What happens here |
|---|---|
| Checking who is calling | The app does not build, unless the route is marked `public` |
| Code that can crash, such as an index out of range | The app does not build |
| A route that can never run, because an earlier one matches first | The app does not build |
| Checking the request body | The caller gets an error that names the wrong field, and your function does not run |
| Updating the documentation | It is generated from your code |
| Limits on size, time and connections | They are on by default. You can change them with environment variables |
| Hiding internal details in errors | The caller sees only the message that you chose, as `{"error":"..."}` |

The names follow Rust's popular [axum](https://docs.rs/axum) library, so they look familiar to many people and AI agents.

## Start your own

You need x86-64 Linux, `git`, `python3`, and [Bazelisk](https://github.com/bazelbuild/bazelisk) installed as `bazel`. This creates a small API that already works, with tests:

```sh
git clone https://github.com/jtrefry/rattle-framework
python3 rattle-framework/scripts/app.py new my-api --api
cd my-api && bazel test //...
```

The first build takes 10 minutes or more, because it also checks the proofs of Rattle's own library. Later builds are much faster. [Start an app](https://github.com/jtrefry/rattle-framework/blob/main/docs/start.md) explains how to add data storage, background jobs, email and more.

### Let an AI agent build it

Give this to Claude Code, Cursor, or another coding agent on the same machine:

```text
Build me an API for [your idea] with Rattle API, on this x86-64 Linux
machine. First read
https://raw.githubusercontent.com/jtrefry/rattle-framework-api/main/llms.txt and
start the app with the script named there. Keep #![never_panics] at the top.
When the build refuses something, fix the code, and never remove the check.
List any route you mark `public`, and why. Test it with curl.
```

## How do I add this library to my app?

Rattle API is the Bazel module `rattle_framework_api`. How you add it depends on how the app was created. An app created with the rattle-framework script keeps its libraries as git submodules, and the script adds this library for you. A hand-built app can clone this library and point Bazel at that folder. The shared registry and clone instructions are on [Start an app](https://github.com/jtrefry/rattle-framework/blob/main/docs/start.md).

### How do I add it with the script?

If you created your app with [rattle-framework](https://github.com/jtrefry/rattle-framework/blob/main/docs/start.md), run this command in the app's folder:

```sh
python3 libs/rattle-framework/scripts/app.py add api
```

The script also adds any other libraries that this one needs.

### How do I add it by cloning the library?

If you set up your app by hand, clone this repository next to the app. Then add this to `MODULE.bazel`, and add `@rattle_framework_api//:api` to the `deps` in `BUILD.bazel`:

```
bazel_dep(name = "rattle_framework_api")
local_path_override(
    module_name = "rattle_framework_api",
    path = "../rattle-framework-api",
)
```

The `local_path_override` tells Bazel to use that clone. For the shared registry and clone instructions, see [Start an app](https://github.com/jtrefry/rattle-framework/blob/main/docs/start.md).

## Run the example above

Put the compiler and the libraries next to each other in one folder:

```sh
mkdir rattle-dev && cd rattle-dev
git clone https://github.com/anthropics/rattle
git -C rattle checkout 3237c1496bb7566637d2bacf51c67d8c984d4e56
for name in base http json crypto axum store store-files api; do git clone https://github.com/jtrefry/rattle-framework-$name; done

# Download the compiler, so that you do not have to build it
mkdir -p rattle/rattle/build
curl -fsSL -o rattle/rattle/build/rattle https://github.com/jtrefry/rattle-framework-api/releases/download/rattle-3237c14/rattle
echo "f33002fbf311d44a0c1d4df229dbcbed5bdb06e401a992fb12f615fdc35747e0  rattle/rattle/build/rattle" | sha256sum -c
chmod +x rattle/rattle/build/rattle
```

Then build the example and start it with an API key:

```sh
cd rattle-framework-api && bazel build //:notes
export KEY=$(openssl rand -hex 32)
API_KEYS=me:$KEY bazel-bin/notes
```

In another terminal, set the same `KEY` and try it:

```sh
curl -X PUT localhost:8080/notes/1 -H "Authorization: Bearer $KEY" \
  -H 'Content-Type: application/json' -d '{"text":"Hello"}'
curl localhost:8080/notes/1 -H "Authorization: Bearer $KEY"
curl localhost:8080/openapi.json -H "Authorization: Bearer $KEY"  # the documentation
curl localhost:8080/notes/1  # refused, because there is no key
```

## See it in a real game

[![A hiker on a forest path at a coiled golden rattlesnake, with a red ring that shows how far it can bite.](https://raw.githubusercontent.com/jtrefry/rattle-trail/main/docs/images/trail.jpg)](https://rattletrail.com)

**[Play Rattle Trail now](https://rattletrail.com)**, free in your browser. It is a multiplayer 3D game, and [its code](https://github.com/jtrefry/rattle-trail) is open. Its accounts, passkeys, scores and collected snakes are stored through an API that is built on this framework. That API has 20 routes in a 1 MB program, and it is proven never to panic.

## Before you use it in production

- **Rattle is a research preview.** Anthropic says that it is not maintained, has not been security audited, and should not be used in production. The same is true of this framework. Use it to learn and to build prototypes.
- **Know what the proof covers.** The compiler proves that your code is memory safe and can never panic. It does not prove that the code does the right thing, so you still need tests. Some parts of the library are proved to do that too: without any setting, an API has no keys, so nobody gets in, and `Config::serve` gives the server exactly the limits of your `Config`.
- **An API key opens every route.** The framework tells you who is calling. Your code decides what that caller may see. The easiest way is a separate folder for each caller, as in the example.
- **There is no TLS.** Put a proxy such as Caddy or Cloud Run in front of your API to get HTTPS. A `Dockerfile` for [Cloud Run](docs/reference.md#cloud-run) is included. Your API cannot call `https://` addresses yet.
- **Running out of memory** still stops the program, so use something that restarts it.
- **It runs on x86-64 Linux only.**

## More

- [Reference](docs/reference.md): everything in the framework, and all the settings
- [Architecture](docs/architecture/README.md): how a request travels through the code
- [rattle-framework](https://github.com/jtrefry/rattle-framework): [the goals](https://github.com/jtrefry/rattle-framework/blob/main/docs/goals.md), [how the libraries fit together](https://github.com/jtrefry/rattle-framework/blob/main/docs/dependencies.md), and [every feature you can use today](https://github.com/jtrefry/rattle-framework/blob/main/docs/features.md)
- [AGENTS.md](AGENTS.md): how to work on the framework itself

The snake at the top is Stardust, one of the rare ones to be found in [Rattle Trail](https://github.com/jtrefry/rattle-trail).

If you like the idea of a compiler that checks your AI's work, a star helps other people find it.

MIT License. See [LICENSE](LICENSE). An independent project, not affiliated with Anthropic.
