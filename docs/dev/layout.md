Full repository layout and package import rules for zplkit.

```text
cmd/
  zplkit/
    main.go            ← dispatch on os.Args[1] only; var version; tagRE
    print.go            ← printCmd: render a template and send/dry-run/list it
    admin.go             ← adminCmd: dispatch a known action (adminActions) or read a raw
                             .zpl file, then send/dry-run it — no template rendering either way
    admin_actions.go      ← adminActions map + buildClockZPL/buildDarknessZPL/
                             buildCalibrateZPL/buildSpeedZPL: build ZPL/SGD for a known
                             admin action from validated numeric args, no file needed
    resolve.go              ← envOr/envOrInt + resolveBackend/resolveEndpoint/resolveDocumentFormat,
                               shared by printCmd and adminCmd
    usage.go                 ← usage() (top-level) and usageFor(sub) (per-subcommand help text)
    main_test.go               ← tests for the resolve* precedence functions
    admin_actions_test.go       ← tests for each adminActions builder, including arg validation
internal/
  config/
    config.go          ← Config struct (company_name/asset_url/printer/aliases/categories), toml tags
    load.go             ← Load(path): decode + DisallowUnknownFields + ZPL-injection check
    load_test.go
  label/
    label.go            ← Resolve (alias/path lookup), Render (text/template + field validation), List
    label_test.go
  printer/
    send.go              ← Backend type + Send(backend, endpoint, documentFormat, zpl, timeout) dispatcher
    socket.go             ← sendSocket: raw TCP via net.DialTimeout
    socket_test.go
    ipp.go                 ← sendIPP: IPP Print-Job via github.com/phin1x/go-ipp's low-level API
    ipp_test.go
templates/
  <category>/            ← one directory per label category, e.g. "asset-tag" — what the label is for
    <size>/                ← one directory per physical label size, e.g. "2x1", "2.25x1.25"
      <NNN>.zpl              ← catalog number, not a descriptive name — see README's "Templates" section
      <NNN>.png               ← Labelary-rendered preview, same name as the .zpl file
```

`internal/config`, `internal/label`, and `internal/printer` do not import each other.
`cmd/zplkit`'s `print.go`/`admin.go` are the only places that wire `config.Load`'s output
into `label.Resolve`/`label.Render` (print.go only — admin.go never touches `label`) and
into `printer.Send`.
