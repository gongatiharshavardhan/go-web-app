<!-- .github/copilot-instructions.md: Guidance for AI coding agents working on this repo -->
# Quick repo guide for AI coding agents

This repository is a minimal Go web application that serves static HTML from the `static/` folder using the standard `net/http` package.

Keep guidance concise and actionable. Only modify files when a change is small and obvious (typo fixes, small refactors, tests). For larger features, propose a short plan and request confirmation.

Key files and where to look
- `main.go` — server entrypoint and HTTP handlers (see `homePage`, `coursePage`, `aboutPage`, `contactPage`). Handlers simply call `http.ServeFile` with files in `static/`.
- `static/` — HTML templates and `static/images/` for assets. Changes here are live-served by the app.
- `main_test.go` — a small handler unit test using `httptest` that verifies status code and Content-Type for `/home`.
- `README.md` — contains run instructions (`go run main.go`). Use this when adding or updating developer docs.
- `Dockerfile` — currently incomplete; if adding Docker configs, follow Go best-practices (use pinned official golang image, multi-stage build, set `WORKDIR`, `COPY`, `go build`, and serve the resulting binary).

Architecture & intent (big picture)
- Single-process HTTP server. No framework. Routes are registered in `main()` with `http.HandleFunc` and serve static HTML. There's no templating, DB, or external services.
- Keep changes aligned to the static-site + tiny server model. If proposing dynamic behavior (templates, DB), document reasons and add tests.

Developer workflows & commands
- Run locally: `go run main.go` (starts on 0.0.0.0:8080). See `README.md`.
- Run tests: `go test ./...` or `go test` in repo root. Tests use only the stdlib and `httptest`.
- Build for production (suggested): use `go build -o app .` then run `./app` or implement a Docker multi-stage build.

Project-specific conventions and patterns
- Static-first: handlers serve static files directly with `http.ServeFile(w, r, "static/<name>.html")`. Mirror this pattern when adding new routes.
- Minimal dependencies: the module uses the standard library only. Avoid adding external libraries unless necessary; if you add them, update `go.mod` and keep the changes minimal.
- Tests: unit tests are small and focused on handlers. When adding tests, prefer `httptest.NewRecorder()` and `http.NewRequest` (see `main_test.go`). Verify status codes and headers rather than full HTML content to keep tests stable.

Examples and snippets from this repo
- Registering a route (from `main.go`):

- Handler test pattern (from `main_test.go`): prefer checking `rr.Code` and `Content-Type` header.

Editing and PR guidance for AI
- Small fix PRs: include a one-line summary and update `README.md` if you change run/build steps.
- For any change that modifies runtime behavior (ports, endpoints, binary name), add/adjust tests.
- If you modify `Dockerfile`, create a working multi-stage Dockerfile and mention the build command in `README.md`.

What not to do (unless requested)
- Don't introduce frameworks, ORMs, or complex infra without a clear plan and tests.
- Don't refactor to templates or dynamic rendering without adding tests and updating README.

If anything is ambiguous, ask a clarifying question and propose 2 small alternatives.

----
Please review and tell me if you'd like extra examples (Dockerfile template, an additional route + test, or small CLI build script).
