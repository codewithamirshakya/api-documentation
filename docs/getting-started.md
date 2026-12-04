# Getting started

`laravel-api-docs` turns a [Laravel for Rust](https://laravel.com/rust/docs) application's API routes into an OpenAPI 3.1 document and serves it as an interactive page. There is nothing to annotate: it reads the route table and your handlers' source.

## Requirements

- Rust 1.99 or later
- `laravel-rust` 0.2

## Install

Add the crate to your application:

```shell
cargo add laravel-api-docs
```

Register its service provider in `src/app.rs`:

```rust
pub fn configure() -> ApplicationBuilder {
    Application::configure()
        // ...
        .with_providers(|providers| {
            providers.add(laravel_api_docs::ApiDocsServiceProvider);
        })
}
```

Then give it your routes when the application starts, in `src/main.rs`. A request handler can't read the application's route table, so the crate keeps a copy:

```rust
fn main() -> ExitCode {
    let app = app::create();
    laravel_api_docs::remember_routes(&app);

    app.run()
}
```

If you leave this out, `/docs/api.json` answers `503` with a message saying so.

## Open the documentation

Start your application as usual:

```shell
laravel dev
```

and visit `http://127.0.0.1:8000/docs/api`. The page lists every route under `/api`, grouped by the module its handler lives in:

![The overview of the todo API's documentation](images/scalar-overview.png)

The raw OpenAPI document is at `/docs/api.json`. Both are served only while `APP_ENV=local`, unless you set `API_DOCS_ENABLED` (see [Configuration](configuration.md)).

The document is built from your source on every request, so after you change a handler, reload the page to see the change.

## An example: a todo list API

The screenshots in these guides come from an application with these routes in `src/routes/api.rs`:

```rust
use crate::http::handlers::api::todos;

pub fn routes(route: &mut Router) {
    route.get("/todos", todos::index);
    route.post("/todos", todos::store);
    route.get("/todos/{todo}", todos::show);
    route.patch("/todos/{todo}", todos::update);
    route.delete("/todos/{todo}", todos::destroy);
}
```

Its handlers are ordinary Laravel for Rust handlers with doc comments, typed input, and `Json` responses. [Writing documentable handlers](documenting-handlers.md) walks through them.

Next: [Writing documentable handlers](documenting-handlers.md)
