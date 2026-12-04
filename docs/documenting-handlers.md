# Writing documentable handlers

The documentation is only as good as what your source says. This guide shows what the generator reads from each part of a handler, using the todo API from [Getting started](getting-started.md).

For every route under the API prefix, the generator takes the handler path from the route table (such as `app::http::handlers::api::todos::store`), parses the files under `src/` with `syn`, follows that path and your `use` statements to the handler, and reads its signature, body and doc comments.

## Summaries and descriptions

A handler's `///` comment becomes the operation's text. The first sentence is the summary shown in the sidebar and as the heading; the rest is the description:

```rust
/// Lists the todos, open ones first, then newest first.
///
/// Filter by state with `completed`, or by title with `search`.
pub async fn index(Query(filters): Query<TodoFilters>) -> laravel::Result<Json<Vec<Todo>>> {
    // ...
}
```

Doc comments on your structs and their fields become the schema and property descriptions.

Operations are grouped by the module the handler lives in: `handlers::api::todos` becomes the **Todos** group.

## Query and path parameters

A `Query<T>` argument becomes one query parameter per field of `T`, with its type, its doc comment, and its validation rules:

```rust
#[laravel::query]
pub struct TodoFilters {
    /// Only todos that are done (`true`) or still open (`false`).
    pub completed: Option<bool>,
    /// Only todos whose title contains this text.
    #[validate(max_length(100))]
    pub search: Option<String>,
}
```

![The list operation, with its query parameters and response](images/scalar-operation.png)

Every `{parameter}` in the route's URI becomes a required path parameter. A `Path<T>` argument gives it a type.

## Request bodies

The body a handler validates becomes the request body: `Valid<T>` (from `#[laravel::input]`), `Json<T>`, or `Form<T>`. Each field's `#[validate(..)]` rules become constraints in the schema, and `required` marks the field as required:

```rust
/// A new todo.
#[laravel::input(fills = Todo)]
#[validate(anyone)]
pub struct StoreTodo {
    /// What needs doing.
    #[validate(required, max_length(255))]
    pub title: String,
}

/// Adds a todo.
pub async fn store(Valid(input): Valid<StoreTodo>) -> laravel::Result<(StatusCode, Json<Todo>)> {
    let todo = create!(Todo { ..input }).await?;

    Ok((StatusCode::CREATED, Json(todo)))
}
```

![The add operation, with its request body and 201 response](images/scalar-request-body.png)

The rules it turns into schema constraints are `required`, `min_length`, `max_length`, `min_value`, `max_value`, `between`, `multiple_of`, `one_of`, `regex`, `email`, `url`, `uri`, `uuid`, `ulid`, `ip`, `date`, `datetime`, `timezone`, `hex_color`, `alpha`, `alpha_dash`, `alpha_num`, `digits`, `min_items`, `max_items`, `distinct`, `image`, `mimes`, `min_kilobytes` and `max_kilobytes`.

A struct with an `UploadedFile` field becomes a `multipart/form-data` upload, with the file shown as a binary field:

```rust
#[laravel::input]
#[validate(anyone)]
pub struct StoreAttachment {
    /// A PDF or image, up to 5 MB.
    #[validate(required, mimes("pdf", "png", "jpg"), max_kilobytes(5120))]
    pub file: UploadedFile,
}
```

## Responses

The success response comes from the handler's return type:

| The handler returns | The response is |
| --- | --- |
| `Json<T>` | `200` with `T`'s schema |
| `(StatusCode::CREATED, Json<T>)` | `201` with `T`'s schema |
| `StatusCode` (such as `NO_CONTENT`) | that status, with no body |
| `Json<Value>` built with `json!({..})` | the shape of the `json!` body |

Wrapping it in `laravel::Result<..>` or `Result<.., E>` doesn't change the success response.

Your own structs and enums become reusable schemas under **Models**, and serde's `rename`, `rename_all`, `skip` and `flatten` are applied. Models declared with `#[model]` work the same way, so `Json<Vec<Todo>>` documents an array of `Todo`.

For `Json<Value>`, the generator reads the `json!({..})` body the handler builds. It knows the types of variables the handler declares with a type (`let size: u64 = ..`) or from a call it can follow (`let todo = Todo::find(..)`), so prefer those to untyped values.

## Errors

Each operation also lists the errors it can answer with:

- **`422 Validation error`** for any route that validates input, with Laravel's `{ "message": .., "errors": { field: [..] } }` body.
- **Your error type's status**, for a handler that returns `Result<_, E>`. Give `E` a status with `#[derive(Status)]` and `#[status(..)]`, or return a `StatusCode` from its `IntoResponse`. Its `#[error("..")]` message becomes the example:

  ```rust
  /// The post was not found.
  #[derive(Debug, thiserror::Error, Status)]
  #[error("No such post.")]
  #[status(404)]
  pub struct PostMissing;
  ```

- **The route's middleware**, which can answer before the handler runs:

  | Middleware | Response |
  | --- | --- |
  | `Throttle` | `429 Too many requests` |
  | `LimitUploads`, `LimitBody` | `413 The request body or upload is too large` |
  | `Timeout` | `503 The request took too long` |
  | `Authenticate`, `Auth`, `RequireAuth` | `401 Unauthenticated` |
  | `Authorize`, `Can` | `403 Forbidden` |
  | `EnsureEmailIsVerified`, `Verified` | `409 The email address is not verified` |

## Checklist

- Give each handler a `///` comment whose first sentence works as a summary.
- Validate input with a `#[laravel::input]` struct, and put the rules and doc comments on its fields.
- Return `Json<YourType>` where you can, rather than `Json<Value>`.
- For `json!` bodies, build them from variables whose types the handler shows.
- Give error types a status and an `#[error("..")]` message.

Next: [The documentation page](documentation-page.md)
