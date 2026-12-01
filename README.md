# ci-profiler

An offline, job-level timing profiler for saved GitHub Actions data. It is meant to show where
pipeline minutes go. It never calls an API, never handles a token and never executes anything
from its input. Go standard library only; `go.mod` has no requirements.

## Status

Work in progress. Phases 1 to 3 of `REQUIREMENTS.md` are implemented as library packages under
`internal/`. **There is no command-line tool yet**: no `cmd/` directory, no text, JSON or CSV
output, no `--budget-p95` gate and no `--diff` mode (phase 4 and 5). The YAML-based flags
(jobs without `timeout-minutes`, workflows without concurrency cancellation) are deferred
(`DECISIONS.md`, D30). `REQUIREMENTS.md` is marked DRAFT.

## What exists

| Package | Purpose |
|---|---|
| `internal/model` | Data model for runs, jobs, steps and the loaded dataset |
| `internal/load` | Reads a directory of saved runs, jobs and an optional `needs.json`, with input caps |
| `internal/analyze` | Queue and run time, critical path over the `needs` graph, slowest steps, waste (reruns and cancelled runs), job shares, p50 and p95 |

Input layout (see `docs/DESIGN.md`):

```
<dir>/runs/*.json      one run object per file (runs API)
<dir>/jobs/*.json      one {"jobs":[...]} response per (run, attempt) (jobs API)
<dir>/needs.json       optional: {"<workflow path>": {"<job>": ["<dep>", ...]}}
```

Without a `needs.json` entry for a workflow, the critical path is reported as unavailable rather
than guessed. Input is treated as untrusted: files are opened through `os.Root`, only regular
files are read, and size and count caps apply (10 MiB per file, 200 MiB total, 5,000 files by
default). The build is Unix-only (`O_NONBLOCK`). `testdata/sample` is synthetic data, not a
capture from GitHub; a real capture is still needed to confirm the field shapes (D11).

## Build and test

Requires the Go version in `go.mod`.

```bash
go vet ./...
go test -race ./...
bash scripts/check.sh      # validation gate; prints CHECK PASSED or CHECK FAILED
```

`scripts/check.sh` runs the profiles listed in `.pairing-profiles` (here, `scripts/checks/go.sh`:
gofmt, `go vet`, `govulncheck` if installed, and `go test`).

## CI and Dependabot

`.github/workflows/ci.yml` runs on pushes to `main` and on pull requests, with
`permissions: contents: read`. It installs Go from `go.mod`, checks `gofmt`, and runs `go vet ./...` and
`go test -race ./...`. Action versions are pinned to commit SHAs.

`.github/dependabot.yml` checks the `gomod` and `github-actions` ecosystems weekly with a 7-day
cooldown.

## Project documents

`REQUIREMENTS.md` (draft requirements), `docs/DESIGN.md` (input layout and method),
`DECISIONS.md` (decision log), `plans/` (one plan per step), `CLAUDE.md` and `AGENTS.md`
(working agreements), `scripts/` (pairing-kit review helpers).
