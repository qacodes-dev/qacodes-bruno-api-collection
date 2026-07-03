# qacodes-bruno-api-collection

[![CI](https://github.com/qacodes-dev/qacodes-bruno-api-collection/actions/workflows/ci.yml/badge.svg)](https://github.com/qacodes-dev/qacodes-bruno-api-collection/actions/workflows/ci.yml)

A **git-native API testing collection** built with [Bruno](https://www.usebruno.com/).
Every request is a plain-text `.bru` file committed to the repo — no cloud
account, no proprietary export step — so every change shows up as a readable diff
in a pull request and the whole collection is versioned alongside the code it
tests. Requests are organised into folders by resource, target the public
[reqres.in](https://reqres.in) demo API, carry assertions in a `tests` block, and
run headless with the Bruno CLI (`bru`) in CI, emitting JUnit + HTML reports.

> Sample page: **https://qa.codes/practice/project-samples/bruno-api-collection**

## Why Bruno

- **One request per `.bru` file** → small, readable PR diffs. Resolve merge
  conflicts in plain text; never re-export from a GUI.
- **The desktop app and the CLI read the same tree.** Edit interactively in
  [Bruno](https://www.usebruno.com/downloads), run headless in CI — one source of
  truth.
- **Assertions live next to the request** in a `tests` block, so a broken API
  contract fails the build.

## Prerequisites

- **Node.js 18+** and **npm 9+**
- **Git**, and a **GitHub account** for CI
- A **reqres.in API key** — reqres now requires one. The old shared demo key
  (`reqres-free-v1`) has been retired; mint a free personal key at
  [app.reqres.in](https://app.reqres.in) and drop it into your environment file
  (see [Environment](#environment)).
- *(Optional)* the [Bruno desktop app](https://www.usebruno.com/downloads) for
  interactive editing
- Basic HTTP/JSON familiarity

## Install

```bash
git clone https://github.com/qacodes-dev/qacodes-bruno-api-collection.git
cd qacodes-bruno-api-collection

npm install                      # installs @usebruno/cli as a dev dependency
# or install globally instead:
npm install -g @usebruno/cli

npx bru --version                # verify the CLI is available

# Create your local environment from the template, then set your values:
cp environments/local.bru.example environments/local.bru
# edit environments/local.bru — set apiKey (from app.reqres.in) and baseUrl
```

Open the folder in the Bruno desktop app (**File → Open Collection**) for
interactive editing (optional).

## Run

```bash
npx bru run --env local                                   # whole collection against local env; evaluates every tests block
npx bru run users --env local                             # run only the users/ folder
npx bru run users/get-user.bru --env local                # run a single request file
npx bru run --env ci                                      # run against CI env (reads base URL + tokens from process env)
npx bru run --env ci --reporter-junit results/junit.xml   # JUnit XML report
npx bru run --env ci --reporter-html results/report.html  # self-contained HTML report
npx bru run --env ci --reporter-junit results/junit.xml --reporter-html results/report.html   # both in one run
```

Or via npm scripts:

```bash
npm test           # bru run --env local
npm run test:users # bru run users --env local
npm run test:ci    # bru run --env ci with JUnit + HTML reports
```

The CLI exits **non-zero when any assertion fails**, so a broken API contract
fails the build.

## Environment

Per-target values live in `environments/*.bru` and are selected at run time with
`--env`. Secrets in CI are read via `{{process.env.*}}` so nothing sensitive is
committed. `.env.example` documents every variable.

| Variable  | Required | Description | Example |
|-----------|----------|-------------|---------|
| `baseUrl` | yes | Root URL of the API under test; referenced as `{{baseUrl}}` in requests | `https://reqres.in/api` |
| `token`   | no  | Bearer token for the `Authorization` header; set by the login request or injected in CI | `{{process.env.API_TOKEN}}` |
| `apiKey`  | yes | reqres.in API key, sent as the `x-api-key` header; kept in the environment, never in a request | `{{process.env.API_KEY}}` |
| `userId`  | no  | Default user id used by get/update requests | `2` |

Environments shipped:

- **`local.bru`** — your machine (git-ignored; copied from `local.bru.example`).
- **`staging.bru`** — staging target; reads `apiKey` from `process.env`.
- **`ci.bru`** — CI target; reads `apiKey` and `token` from `process.env`.

The `x-api-key: {{apiKey}}` header is declared once in `collection.bru`, so every
request inherits it — no request hardcodes the key.

## Folder structure

```
bruno.json               Collection manifest — name, version, Bruno settings
collection.bru           Collection-level headers/vars shared by all requests
auth/
  login.bru              POST login; saves the returned token into a variable
  login-negative.bru     POST login with no password; asserts 400 (negative case)
users/
  list-users.bru         GET paginated users; asserts 200 and a non-empty data array
  get-user.bru           GET one user by id; asserts the id and email fields
  create-user.bru        POST a new user from data/new-user.json; asserts 201 and echoed name
  update-user.bru        PUT a user; asserts 200 and the updatedAt timestamp
  get-user-not-found.bru GET a missing id; asserts 404 (negative case)
posts/
  create-post.bru        POST a post built from env vars, reusing the auth token
environments/
  local.bru.example      Template — copy to local.bru
  staging.bru            Staging target
  ci.bru                 CI target; secrets via {{process.env.*}}
data/
  new-user.json          Static JSON fixture used as a request body
results/                 Generated JUnit + HTML reports (git-ignored)
package.json             @usebruno/cli dev dependency + run scripts
```

## Chaining requests

`auth/login.bru` saves the returned token with `bru.setVar("token", ...)`, and
`posts/create-post.bru` reuses it in the `Authorization` header via `{{token}}` —
no token is hardcoded. Folder ordering (`auth` → `users` → `posts`, set in each
`folder.bru`) guarantees login runs before the requests that depend on it.

## Reporting

- **JUnit XML** via `--reporter-junit results/junit.xml` for CI test-result views.
- **Self-contained HTML** via `--reporter-html results/report.html`, uploadable as
  a CI artifact.
- Pass both reporters in one `bru run` → a single run yields machine- and
  human-readable output.
- `results/` is git-ignored.

## CI

[`.github/workflows/ci.yml`](.github/workflows/ci.yml) runs on every `push` and
`pull_request`:

1. `actions/setup-node@v4` pinned to Node 20, then `npm ci`.
2. `npx bru run --env ci --reporter-junit results/junit.xml --reporter-html results/report.html`.
3. `API_KEY` and `API_TOKEN` are mapped from **repository secrets** into the
   step's `env:` block, so `environments/ci.bru` reads them via
   `{{process.env.*}}`.
4. `results/` is uploaded with `actions/upload-artifact@v4` using `if: always()`,
   so the HTML report is downloadable from every run.
5. A failed assertion → non-zero exit → the job fails automatically.

**Set up the secret before the first CI run:** in the repository, go to
**Settings → Secrets and variables → Actions** and add `API_KEY` (your key from
[app.reqres.in](https://app.reqres.in)). Add `API_TOKEN` too if a request needs a
pre-injected bearer token.

## License

[MIT](LICENSE) © qa.codes
