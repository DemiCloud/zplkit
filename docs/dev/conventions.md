Go coding conventions for zplkit, with reasons.

- **Always `CGO_ENABLED=0`.**
- Version is injected at link time via `-ldflags "-X main.version=$(VERSION)"` (see
  `Makefile`) into the package-level `var version` in `main.go` — mirrors `xp-calc`'s
  pattern, not `config-watch`'s fuller `internal/version` package, since there's no
  install step whose metadata needs Commit/BuildDate/BuiltBy.
- CLI flags use `github.com/spf13/pflag`, one `pflag.NewFlagSet` per subcommand
  (`print.go`/`admin.go`) — there's no top-level flag set, since `print`/`admin` take
  different arguments. `usage()`/`usageFor(sub)` in `usage.go` hold the actual help
  text; each subcommand's `FlagSet.Usage` is wired to `usageFor` so `-h`/`--help`
  prints the right subcommand help. When adding a flag, update both the `FlagSet` and
  its `usageFor` case — they aren't generated from each other.
- Flag defaults that have an env var equivalent but no config-file equivalent
  (`ZPLKIT_TEMPLATES`, `ZPLKIT_CONFIG`, `ZPLKIT_TIMEOUT`) are computed via `envOr`/
  `envOrInt` in `resolve.go` *before* being passed as the flag's default, so precedence
  is always CLI flag > env var > built-in default. Don't add a second env-reading pass
  after `fs.Parse()` for these.
- The printer settings (`--backend`/`--endpoint`/`--document-format`, flags on *both*
  `print` and `admin`) have a fourth source below the env var — `zplkit.toml`'s
  `[printer]` table — so they can't use the `envOr` default trick (the config has to be
  loaded first, and loading it needs `--config`, which is itself one of the `envOr`-style
  flags). Their flags default to `""` and are resolved *after* `config.Load` via
  `resolveBackend`/`resolveEndpoint`/`resolveDocumentFormat` in `resolve.go`, which walk
  flag → env → config → built-in default explicitly. If you add another setting that
  should be config-overridable, follow this pattern, not `envOr`'s.

- Config is TOML via `github.com/pelletier/go-toml/v2`, decoded with
  `DisallowUnknownFields()` — a typo'd key in `zplkit.toml` is a load error, not a
  silently-ignored field.
- `config.Load` rejects `^`/`~` in `company_name`/`asset_url` at load time, for an early,
  specific error pointing at `zplkit.toml` — those are ZPL command prefixes. This is
  belt-and-suspenders with `label.Render`'s own check (see "label.Render also runs" below), which is what's
  actually relied on now that field values can also come from `print -f`.
  `label.Resolve` separately validates the `-t` name/alias itself (character allowlist,
  no `..`) so a crafted `-t` can't escape `TEMPLATE_DIR`.
- `label.Data` is `map[string]string`, not a fixed struct — see decisions.md
  for why. `label.Render` parses templates with `.Option("missingkey=error")`, so a
  placeholder that doesn't resolve to a key in `Data` (typo'd, or simply a field nobody
  supplied via `-f`) is still a hard template-execution error, the same guarantee the
  old struct gave for free. Don't drop that `Option` call when touching `Render`.
- `label.Render` also runs every `Data` value through `validateFieldValues` (same
  `^`/`~` ZPL-breaker check as `config.Load`'s, kept as a separate copy rather than a
  shared helper — see layout.md) before executing the
  template. This is now the one enforced choke point for "does this value end up
  verbatim in ZPL," regardless of whether it came from config or a CLI `-f` flag — see security.md.
- `label.Render`'s template gets three custom funcs beyond Go's defaults, all in
  `label.go` and all reusable — not `name`-category-specific logic, so any future
  template needing the same behavior should call these rather than duplicating the
  math:
  - `fitfont` (backed by `fitFont`) returns an `^A0` font size that keeps text within a
    given width, shrinking between a max/min. `a0CharWidthRatio` is an empirical
    estimate (Labelary-measured, biased high so the width estimate never undershoots) —
    recalibrate it, not the call sites, if it turns out wrong for a particular
    font/size. If the text has a line break, `fitFont` sizes to its longest line.
  - `zplbreak` (backed by `zplLineBreak`) converts a literal `\n` in a field's value
    into ZPL's `\&` explicit-break sequence, for use inside an `^FB` field. A raw
    newline byte substituted straight into `^FD...^FS` isn't reliably handled by ZPL
    parsers — observed breaking Labelary's entirely — so any template whose field might
    contain a real newline must route it through `zplbreak`, never `{{.Field}}`
    directly, before putting it in `^FD`.
  - `linecount` (backed by `lineCount`) returns how many lines a string has, for
    templates that need to pick different field-origin coordinates depending on whether
    a field rendered 1 or 2 lines (see the `{{if gt $n 1}}` in
    `templates/name/2.25x1.25/*.zpl`).
