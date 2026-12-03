# zplkit — Agent / Contributor Instructions

`zplkit` renders a ZPL label template and sends it to a network label printer (raw TCP
or IPP), and handles printer provisioning (`admin`: a built-in action or a raw `.zpl`
file). Go 1.25, `CGO_ENABLED=0`, single static binary from `cmd/zplkit/`, cross-platform
one-shot CLI (`print`/`admin`/`version`/`help`). The real contribution surface is
`templates/<category>/<size>/<NNN>.zpl` (+ preview PNG), not Go code.

Use independent technical judgment: raise concerns and advocate for the approach that fits
the ZPL spec and Go idioms better, rather than agreeing passively.

## Commands

- `make build` (-> `build/`), `make test`, `make vet`, `make release` (-> `dist/`), `make clean`
- Never build into the repo root; binaries live only in gitignored `build/` or `dist/`.

## Git

- Commit after every meaningful change (fixes, features, refactors, docs, build, templates).
- Run `make test && make vet` first; never commit on failure. Add/update tests with logic changes.
- Never push unless the user asks.
- Conventional commits: `feat:` `fix:` `refactor:` `docs:` `build:` `chore:` `template:` (`.zpl`/preview only, no Go).

## Layout

- `cmd/zplkit/` — CLI: `main.go` dispatch, `print.go`, `admin.go`, `admin_actions.go`, `resolve.go`, `usage.go`
- `internal/config` (TOML load), `internal/label` (Resolve/Render/List), `internal/printer` (socket/IPP); these do not import each other
- `templates/<category>/<size>/<NNN>.zpl` + `<NNN>.png`

## Rules

- Keep template changes Go-free; `label.Data` stays `map[string]string`.
- Templates are read from disk at runtime; never `go:embed` them.
- Version is injected via `-ldflags -X main.version`; no `internal/version` package.
- One `pflag.FlagSet` per subcommand; adding a flag means updating both the FlagSet and its `usageFor` case in `usage.go`.
- Env-only flag defaults (`ZPLKIT_TEMPLATES`/`CONFIG`/`TIMEOUT`) use `envOr`/`envOrInt`; no second env pass after `Parse()`.
- Printer settings (`--backend`/`--endpoint`/`--document-format`) default to `""` and resolve flag > env > config > default via `resolve*` in `resolve.go`; copy this for any config-overridable setting.
- `sendIPP` must keep building its own `ipp.Request`; never switch it to go-ipp `PrintJob` (breaks LPrint).
- Config decodes with `DisallowUnknownFields()`.
- Keep `.Option("missingkey=error")` and `validateFieldValues` in `label.Render`.
- Route any field that may contain a newline through `zplbreak` before `^FD`; use `fitfont`/`linecount` instead of duplicating the math.
- Every `label.Data` value reaches ZPL verbatim: `^`/`~` must be rejected. `admin` raw-file mode is intentionally unvalidated; do not add validation there or a raw mode to `print`. New free-text `admin` actions need their own `^`/`~` check.
- Do not weaken `label.Resolve` name/path validation (blocks `-t` path traversal).
- Tests use real temp files, loopback listeners and `httptest.Server`; do not mock the network layer.

## Read when relevant

| Situation | Path |
|---|---|
| Full file tree, package wiring | docs/dev/layout.md |
| Touching flags, config, `resolve.go`, `label.Render`, template funcs | docs/dev/conventions.md |
| Anything that puts a value into ZPL, `admin` raw files, `label.Resolve` | docs/dev/security.md |
| Writing or changing tests | docs/dev/testing.md |
| Tempted to embed templates, change `label.Data`, simplify `sendIPP` | docs/dev/decisions.md |
