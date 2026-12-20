# shelver

A CLI that groups files into directories based on filename patterns.

## Directory Structure

- Follow the standard Go project layout.

## Documentation

- @README.md – User guide

## Build Commands

- `make build` – build the binary to `build/shelver`.
- `make test` – run the full test suite.
- `make check` – run fmt, vet, and test.

## Development Guidelines

- Use the red/green/refactor TDD cycle.
- Test file operations in both dry-run and actual modes; integration tests use temporary directories and never modify `testdata/`.
- Keep error handling consistent with Unix `mv` behavior.
- Do not add a footer to commit messages.
- Use `git ai-commit` to create commits.
  - Always include a short, clear summary in English using the `--context` option.
