# Coding patterns

These rules keep the code of our libraries consistent, safe, and easy to test. The first part is for anyone who builds an API. The second part is for people who work on the libraries.

## For your API

**List all routes in `routes!`.** Write a comment above each one, because the comments become the documentation. Mark a route `public` only if strangers may use it.

**Let the arguments do the checking.** Take data from a request with `Path`, `Query` and `Json`, and never read it by hand. The framework then checks it before your function runs.

**Return `Result<Json<T>, HttpError>`.** Never build JSON as text. Derive `Schema` on your types, so that they appear in the documentation.

**Start each handler with `ApiKey(me): ApiKey`,** and keep each caller's records in a folder named `me`. Callers then cannot reach each other's data.

**Do all the reading and writing for one task in one `change`.** If two requests arrive at the same moment, neither one can overwrite the other's work.

**Keep `#![never_panics]` at the top of your app.** If the compiler says that something could panic, fix the code instead of removing the line.

## For the libraries

**Make mistakes impossible, or at least hard to make.** If an app can use something wrongly, the best answer is that it does not compile. If that is not possible, make the default safe. Give anything unsafe a name that makes the risk obvious, such as `allow_cleartext`.

**Keep each library focused on one job.** Anything that every API needs belongs in the framework: settings, limits, logs and keys. Anything that only some APIs need belongs in a library of its own.

**Prove that everything is free of panics.** Trait objects (`dyn`) cannot carry that proof, so use an enum or a generic type instead.

**Return errors, and turn them into responses in one place.** Functions that read, parse or save return a `Result`. Only the outer layer decides on an HTTP status.

**Limit everything that comes from outside.** Headers, bodies, times and connections all have a maximum.

**Separate the logic from the network.** Functions for parsing, routing and JSON take plain values, so you can test them without a connection.

**Test every public function and every route.** Tests are ordinary `#[test]` functions that run with `rattle_test`. A change is done when `bazel test` passes.

## Files and style

- Every repo has the same layout: `src/`, `proofs/`, `BUILD.bazel` and `MODULE.bazel`.
- Each file is about one thing, and every public item has a comment.
- Follow the names of Rust's axum where our code does the same thing.
- Start each source file with `SPDX-License-Identifier: MIT`. Do not add a copyright notice of our own, and keep the notices of other projects.
- Prefer adding new names to changing old ones, so that existing apps keep working.
