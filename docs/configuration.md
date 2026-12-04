# Configuration and exporting

## Settings

Every setting is an environment variable, so you can put it in your application's `.env`:

| Variable | Default | Means |
| --- | --- | --- |
| `API_DOCS_ENABLED` | unset | Serve the documentation. Unset, it is served in the `local` environment only. |
| `API_DOCS_PATH` | `docs/api` | Where the page is served; the document is this path with `.json`. |
| `API_DOCS_API_PATH` | `api` | The prefix of the routes to document. Empty documents every route. |
| `API_DOCS_TITLE` | `APP_NAME` | The API's name. |
| `API_DOCS_VERSION` | `0.1.0` | The API's version. |
| `API_DOCS_DESCRIPTION` | unset | An introduction for the overview. |
| `API_DOCS_UI` | `scalar` | The page: `scalar`, or `stoplight` for Stoplight Elements. |
| `API_DOCS_SOURCE` | `src` | Your application's source directory. |
| `API_DOCS_CRATE` | `app` | Your application's library name, which its handler paths start with. |

The document's server URL is your `APP_URL` followed by the API prefix, so set `APP_URL` to the address you open the application at for the request client to reach it.

For example, the todo API in the screenshots uses:

```ini
APP_NAME="Todo API"
APP_URL=http://127.0.0.1:8000
API_DOCS_DESCRIPTION="The JSON API behind the todo list. The page at / uses it to list, add, rename, complete and delete todos."
```

## Serving the documentation outside `local`

The generator reads your source files when the document is requested, so it is meant for development. If you set `API_DOCS_ENABLED=true` on a server, the server needs your `src/` directory at `API_DOCS_SOURCE`, and the documentation is public unless your routes protect it. For anything other than development, export the document instead.

## Exporting the document

The crate adds an `api-docs:export` console command that writes the document to a file:

```shell
laravel api-docs:export --path api.json
```

It prints how many operations it documented. Without `--path` it writes `api.json` in the current directory.

Use the file to:

- commit it, so API changes show up in code review;
- publish it to a documentation host or API portal;
- generate client libraries with an OpenAPI generator;
- import it into an API client such as Postman or Insomnia.

The export reads the routes from the application itself, so it doesn't need `remember_routes`.
