How each package is tested.

- `internal/config`'s tests are table-driven over raw TOML strings written to a temp
  file (see `writeTemp` in `load_test.go`) — valid case, unknown-field rejection, and
  each ZPL-breaker-character case.
- `internal/label`'s tests exercise `Resolve`/`Render`/`List` against real temp-dir
  template files, not mocks — covers alias lookup, explicit-path lookup, flat-name
  fallback, path-traversal rejection, an unknown-placeholder render failure, a field
  nobody supplied (`missingkey=error`), and each ZPL-breaker-character case in a
  field value.
- `internal/printer`'s socket tests (`socket_test.go`) run a real `net.Listen`
  loopback listener and assert on the bytes it received, plus a connection-refused
  case. Its IPP tests (`ipp_test.go`) run a real `httptest.Server` that decodes the
  request with `ipp.NewRequestDecoder` and asserts on the `document-format`/
  `printer-uri` attributes and the document body, then replies with an encoded
  `ipp.Response` — not a mock of `go-ipp`'s types, an actual wire-format round trip.
  Neither package mocks the network/HTTP layer, since the whole point of `printer` is
  getting that layer right.
