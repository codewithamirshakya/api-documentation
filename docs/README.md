# laravel-api-docs documentation

These guides use a small todo list API as their example: a Laravel for Rust application with five routes under `/api/todos`, whose React page calls the API to list, add, rename, complete and delete todos. Every screenshot is that application's own documentation, generated from its source with no annotations.

- [Getting started](getting-started.md): install the crate, register it, and open the page.
- [Writing documentable handlers](documenting-handlers.md): what the generator reads from your handlers, and how to write them so it can.
- [The documentation page](documentation-page.md): Scalar and Stoplight Elements, search, and the request client.
- [Configuration and exporting](configuration.md): every setting, and writing the document to a file.

![Browsing the todo API's documentation and sending a request from it](images/demo.gif)
