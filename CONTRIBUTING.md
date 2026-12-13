# Contributing to mole

Thanks for helping. Bug reports, documentation fixes, and code are all welcome.

## Reporting bugs and proposing changes

- **Bug:** open an issue with the bug template. Include `mole version`, your OS,
  the command you ran, and the output of `mole doctor` and `mole logs`.
- **Feature:** open an issue first for anything non-trivial, so the design can be
  agreed before you write code.
- **Security:** do not open a public issue. See [SECURITY.md](SECURITY.md).

## Repository layout

| Path | Contents |
|------|----------|
| `cmd/mole` | CLI entry point, commands, flags |
| `internal/` | Tunnel, discovery, config, transfer, proxy, DNS and other packages |
| `desktop/` | Optional desktop app (separate Go module, Wails) |
| `landing/` | Static Astro + Tailwind site |
| `scripts/` | Installers and their tests |

## Development setup

You need Go 1.26.12+ (see `go.mod`). Node.js 22.12+ is only needed for `landing/`
and the desktop frontend.

```bash
git clone https://github.com/Luqueee/mole.git
cd mole
make build      # -> ./dist/mole
make test       # go test ./...
```

## Checks

CI runs these on every pull request; run them locally first:

```bash
go vet ./...
go test -race ./...
go run honnef.co/go/tools/cmd/staticcheck@v0.8.2 ./...
go run golang.org/x/vuln/cmd/govulncheck@v1.9.0 ./...
```

Mole supports Linux, macOS, Windows and FreeBSD. Code behind build tags is
checked per OS in CI; `GOOS=windows staticcheck ./...` reproduces that locally.

For the landing site: `cd landing && pnpm install && pnpm lint && pnpm typecheck && pnpm build`.

For the desktop app, see [desktop/README.md](desktop/README.md). It is its own
module, so the root `go test ./...` does not cover it.

## Pull requests

1. Fork the repository and branch from `main`.
2. Keep the change focused; avoid unrelated refactors.
3. Add or update tests for behavior changes, especially reconnect, cancellation,
   failure and cleanup paths. Tests must be deterministic.
4. Update the README or `--help` text when you change documented CLI behavior,
   flags, or configuration.
5. Make sure the checks above pass, then open the pull request and fill in the
   template.

Review priorities are listed in [CODE_REVIEW.md](CODE_REVIEW.md): correctness,
security, reliability and backwards compatibility come before style. SSH,
networking, process lifecycle and credential handling get extra scrutiny.

Commit messages: a short imperative subject (`fix reconnect leak on cancel`),
with a body when the reason is not obvious.

## License

By contributing you agree that your contributions are licensed under the
[MIT License](LICENSE).
