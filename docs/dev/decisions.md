Settled design decisions and the reasons behind them; do not revisit without cause.

- **The repo's real contribution surface is `templates/`, not Go code.** Adding a label
  layout — even for a brand-new category — is "drop a `.zpl` file + a preview PNG,
  maybe add a TOML alias" — see the README's "Adding a template" section. Don't make
  template changes require touching Go; this is also why `label.Data` is a generic
  `map[string]string` rather than a fixed struct (see conventions.md) — a
  per-category struct would mean a Go change every time a template needed a new field.

Templates are **not** `go:embed`-ed into the binary — they're read from disk at runtime
(`--templates`/`ZPLKIT_TEMPLATES`, default `./templates`) specifically so a new template
can be added without a rebuild or release. Don't change this to embedding.

- `internal/printer` is a `Backend`-dispatched package, not just a socket sender:
  `Send(backend, endpoint, documentFormat, zpl, timeout)` routes to `sendSocket`
  (`socket.go`) or `sendIPP` (`ipp.go`). `sendIPP` deliberately bypasses `go-ipp`'s
  high-level `PrintJob`/`PrintDocuments` — those hardcode a CUPS-style
  `/printers/<name>` resource path via `adapter.GetHttpUri("printers", printer)`,
  which doesn't match LPrint's PAPPL-style routes (e.g. `/ipp/print/<name>`) — and
  instead builds a `*ipp.Request` and calls `client.SendRequestContext(ctx, endpoint,
  req, nil)` directly against the caller-supplied endpoint. Don't "simplify" this back
  to `PrintJob`; it would silently stop working against LPrint.
