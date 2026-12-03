ZPL-injection model and the changes that need extra scrutiny.

Every value in a `label.Data` ends up verbatim inside ZPL sent to a printer, where
`^`/`~` start new commands — `CompanyName`/`AssetURL` (from `zplkit.toml`), `Tag` (from
`print`'s positional `TAG` argument or `-f Tag=...`), and any other field a template
references, set via `print -f Field=value`. `label.Render`'s `validateFieldValues`
enforces the `^`/`~` rejection on every key in `Data` in one place, so this is now
structural rather than something each value's source needs to remember — see conventions.md.
`Tag` specifically also gets the stronger `tagRE` shape check
(`^[A-Z]{2,4}-[0-9]{6}$`) in `print.go`, applied whenever `Data["Tag"]` is set, from
either source. Apply extra scrutiny to any change that:

- Adds a path where a value reaches `label.Render` without going through `Data` (and
  therefore without going through `validateFieldValues`) — e.g. any future templating
  that doesn't route through `label.Data`.
- Loosens or removes `label.Render`'s `.Option("missingkey=error")` or
  `validateFieldValues` call.
- `admin.go`'s raw-file fallback (anything not matching a name in `adminActions`) is the
  one deliberate exception to all of this: it reads an arbitrary local file and sends
  its bytes to the printer completely unvalidated — no `tagRE`, no `label.Resolve`'s
  path-traversal check, no field validation. That's intentional (it's an explicit
  operator action on a file they chose, not something driven by a scanned tag or other
  external input), not an oversight — don't add `print`-style validation to it, and
  don't let `print.go` grow a "send raw file" mode that skips validation the way
  `admin.go` does. `admin_actions.go`'s builders are different: they never touch a file
  or `label.Data`, and only ever accept a bounded integer (via `strconv.Atoi` + a range
  check) or no argument at all, so there's no string-interpolation path for `^`/`~` to
  reach them — adding a new action that accepts free-text input would need its own
  `^`/`~` check, since none of this file's validation covers it.
- Changes `label.Resolve`'s name/path validation — this is what stands between a
  `-t` argument and reading an arbitrary file via `TEMPLATE_DIR/../../...`.
