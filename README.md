# Website Cloner — Learning Prototype

A Node.js and Express prototype that accepts a website URL, retrieves its HTML, records clone requests in MongoDB, and exposes basic clone-list and preview routes.

> **Scope:** This repository currently contains a basic proof of concept. It does not reproduce a complete website or download and rewrite all dependent assets.

## Technology Stack

- Node.js and Express
- MongoDB with Mongoose
- Axios for HTTP requests
- Cheerio for parsing HTML
- CORS and dotenv middleware

## Current API

| Method | Route | Purpose |
|---|---|---|
| POST | `/api/clone` | Checks an API key, creates a clone record, fetches the supplied URL's HTML, and updates the request status |
| GET | `/api/clones?apiKey=...` | Lists clone records associated with the API-key owner |
| GET | `/preview/:id` | Displays a basic preview page for a stored clone record |

The server also serves the frontend from its configured static directory.

## Request Flow

1. The client submits a URL and API key to `POST /api/clone`.
2. The server looks up the user and checks the remaining clone allowance.
3. A clone record is created in MongoDB.
4. Axios fetches the page and Cheerio parses the HTML.
5. The record is marked completed or failed and the remaining allowance is updated after a successful fetch.

## Run Locally

The server source expects Node.js dependencies for Express, Mongoose, Axios, Cheerio, CORS, and dotenv, plus a running MongoDB instance.

Configure `MONGODB_URI` and `PORT` through environment variables before starting the server. The source defaults to a local MongoDB database named `sitecloner` and port `3000`.

Install the dependencies in your local project and start the server with:

```bash
node server.js
```

## Current Limitations and Security Considerations

- The current clone function returns fetched HTML but does not persist the HTML or download linked CSS, JavaScript, fonts, and images.
- The preview route is explicitly a simulated preview using an iframe.
- The current user schema includes password and API-key fields; authentication, password hashing, API-key protection, and authorization need a security review before real use.
- Fetching arbitrary URLs needs SSRF protections, URL validation, timeouts, size limits, and network egress controls.
- Do not deploy this prototype publicly with real user data or credentials in its current form.

## Potential Next Steps

- Store generated HTML and assets in controlled storage.
- Add URL allow/block rules and SSRF protections.
- Implement secure authentication and hashed credentials.
- Add request validation, rate limiting, and automated tests.
- Build a reliable preview and downloadable archive workflow.

---

Maintained by [Nandish Kudupudi](https://github.com/NandishKudupudi).
