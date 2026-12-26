# Rails Universal API

> **⚠️ Deprecated: this project is no longer maintained.**
> It was built in 2020 and remains here for reference. Please don't use it for new work. See [Why it's deprecated](#why-its-deprecated) and [What to use instead](#what-to-use-instead).

## What it is

A small Rails service that puts calls to third-party APIs behind one consistent interface.

When several projects use the same external APIs, each one tends to end up with its own client library, its own copy of the credentials, and its own way of checking parameters. This project explored moving all of that into one place. Each external endpoint is described once, as a database record, and any project can then call it by name over HTTP.

The goals were to:

- reuse API integrations across projects without writing a new client each time
- keep credentials in one service instead of copying them into every project
- validate parameters before a request is sent
- keep third-party client libraries, and their upgrades, out of the calling projects

## How it works

1. An **endpoint** record holds a name, client, HTTP method, URL path, parameters (type and whether each is optional), and an optional body template.
2. A caller sends flat key/value arguments to `/call/:client_tag/:request_name`.
3. The service validates the arguments, fills in the URL, and converts values to their declared types. If there is a body template, it places the values into that nested structure.
4. It sends the request using the client's stored credentials and returns the status, body and timing as JSON.

For example, using [HTTPie](https://httpie.io):

```
http POST localhost:3003/call/github/get_pull_requests owner=mabiesen repo=rails_universal_api state=closed
```

All API routes use `POST`:

| Route | Purpose |
|---|---|
| `/list_endpoints` | List endpoints, optionally filtered by `client_tag` or `request_name` |
| `/call/:client_tag/:request_name` | Call an endpoint |
| `/validate_params/:client_tag/:request_name` | Validate a full set of arguments |
| `/validate_param/:client_tag/:request_name` | Validate one argument (used by the UI) |
| `/build_params/:client_tag/:request_name` | Preview the parameters that would be sent |
| `/build_urlpath/:client_tag/:request_name` | Preview the URL path that would be called |

A basic web UI at `/` lists the endpoints and provides a form for calling each one. The included endpoints cover GitHub, Mailboxlayer, NewsAPI and WeatherAPI.

## Why it's deprecated

The problem is real, but this is not a good way to solve it today:

- **Endpoints are maintained by hand.** Each one is a database migration, so adding or changing an endpoint means writing code and deploying. Many vendors now publish OpenAPI specifications that tools can read directly.
- **It has no authentication.** Anyone who can reach the service can use every credential it holds. There are no per-caller permissions, audit logs or rate limits.
- **It is a single point of failure.** Every integration depends on this one service, which also adds a network hop and another place to debug.
- **Its request support is limited.** Arguments are expected to be strings, variable-length lists aren't supported, and all non-path parameters are sent in the query string, even for methods that normally use a request body.
- **Its foundations are out of date.** Ruby 2.6 and Rails 6.0 no longer receive security updates.
- **Better options exist.** Mature tools now cover each part of this problem.

## What to use instead

| Need | Consider |
|---|---|
| Reusing API clients across projects | Official vendor SDKs, clients generated from [OpenAPI](https://www.openapis.org) specs, or a shared internal library |
| Storing and rotating credentials | [HashiCorp Vault](https://www.vaultproject.io) or your cloud provider's secrets manager |
| Central routing, authentication and rate limits | An API gateway such as [Kong](https://konghq.com) |
| Giving AI agents access to APIs | [Model Context Protocol](https://modelcontextprotocol.io) servers |

For a handful of projects, a shared library and a secrets manager are usually enough, with no extra service to run.

## Running it for reference

These are the original setup steps. They have not been re-tested recently, and the old dependencies may no longer install cleanly.

```
docker-compose up --build
```

The app listens on `localhost:3003`. The container **drops and recreates its database every time it starts**.

Credentials are read from environment variables, which can be set in `.env.local`: `GITHUB_USER`, `GITHUB_PASSWORD`, `MAILBOXLAYER_KEY`, `NEWSAPI_KEY` and `WEATHERAPI_TOKEN`.
