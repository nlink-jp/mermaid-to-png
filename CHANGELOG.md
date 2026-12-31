# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.1.1] - 2026-12-31

### Changed

- `make package` runs `govulncheck ./...` first (`make vuln`) and stops on a
  finding, so a release cannot be built past one.
- `make vuln` — and so `make package` — scans every platform in `PLATFORMS`,
  with the environment `build-all` builds each with. It scanned the host's
  build alone, so an advisory in a Linux- or Windows-only package could not
  stop a release.

### Fixed

- Release archives no longer contain the absolute paths of the machine that built
  them (`go build -trimpath`), and `make verify-release` refuses an
  archive that does.
- Linux archives record `root:root` as the owner of every file. They named the
  account that built them.
- Built with Go 1.27.5, which `go.mod` now requires (it was 1.26.2). The
  published binaries were built with Go 1.27.3, whose standard library has
  GO-2026-6859, GO-2026-7037, GO-2026-7038, GO-2026-7039, GO-2026-7049,
  GO-2026-7051 and GO-2026-7052.

## [0.1.0] - 2026-11-08

### Added

- First release: `mermaid-to-png`, a command-line front end to
  [mermaid-render](https://github.com/nlink-jp/mermaid-render) that turns one
  mermaid diagram into one PNG with no browser. Reads a file or standard
  input, writes a file or standard output (`-o -`), takes flags before or
  after the file name, and exits 0 (written), 1 (the engine refused the
  diagram, as `<input>:<line>: <kind>: <message>`, or `<input>: <kind>:
  <message>` when no one line is at fault), 2 (usage) or 3 (input, output or
  font).
- The bundled `mermaid-to-png` skill: when to draw with this command, how to
  act on each exit status and engine refusal, and when the work belongs to
  report-studio. Released as its own asset, `mermaid-to-png-vX.Y.Z.zip`.
