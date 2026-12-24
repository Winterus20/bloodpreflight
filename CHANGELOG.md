# Changelog

## 0.1.0 - 2026-12-24

### Added

- Initial public release of `bloodpreflight` as a standalone universal Blood
  library.
- URL scheme validation, private/link-local host classification (IP literals
  and live DNS resolution using CPython 3.12 `ipaddress.is_global` rules), and
  Python 3.12-compatible `robots.txt` parsing and evaluation.
- Structured preflight policy API: `PreflightConfig`, `PreflightDenial`,
  `PreflightResult`, `preflight`, `robots_allowed`, `robots_permits` and
  `host_is_private`.
- Compiled example in `examples/preflight_example.blood` and deterministic
  offline tests covering the parser, DNS/private-host classification and
  robots request handling.
- Standalone package manifest with toolchain `0.0.22`, a Git dependency on
  `bloodtransport` `v0.1.0`, minimal grants for the transitive `http` stack,
  generated `package.lock`, MIT license and GitHub Actions CI workflow.

### Notes

- Consumers of the published package must add the grants for `bloodtransport`
  and the transitive `http` stack printed by `blood pkg lock`; see the README
  installation section.
