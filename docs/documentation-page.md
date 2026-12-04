# The documentation page

`/docs/api` serves one of two interactive pages for the document at `/docs/api.json`. Both load their scripts from a CDN, so the browser viewing the page needs internet access.

## Scalar (the default)

[Scalar](https://scalar.com) shows every operation on one scrolling page, with the request parameters and body on the left and a code sample and example response on the right.

![Browsing the operations and sending a request from Scalar](images/demo.gif)

![An operation in Scalar](images/scalar-operation.png)

- **Search**: press <kbd>⌘</kbd> <kbd>K</kbd> (or <kbd>Ctrl</kbd> <kbd>K</kbd>) to search operations, descriptions, parameters and schemas.
- **Code samples**: the sample panel shows the request as `curl` by default; switch it to another language or HTTP client from its menu.
- **Models**: the schemas of your request and response types are listed at the bottom of the page and in the sidebar.
- **Download**: the overview links to the OpenAPI document.

### Sending requests

**Test Request** opens a request client filled in from the operation: the URL, an `Accept: application/json` header, the query and path parameters, and an example body. Fill in the values and press **Send** to call your running application:

![Scalar's request client after listing the todos](images/scalar-request-client.png)

For an upload, the client lets you pick the file to send. Requests go to `APP_URL` with the API prefix, such as `http://127.0.0.1:8000/api`.

## Stoplight Elements

Set `API_DOCS_UI=stoplight` to use [Stoplight Elements](https://stoplight.io/open-source/elements) instead. It shows one operation at a time, with the endpoints and schemas in a sidebar and **Send API Request** to try it:

![An operation in Stoplight Elements](images/stoplight.png)

Next: [Configuration and exporting](configuration.md)
