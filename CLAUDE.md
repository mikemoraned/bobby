# Bobby

See [README.md](README.md) for what Bobby is and what version 1.0 does. This file covers how to work on it.

## Notes

The notes under `.claude/shared/memory/` come from
[claude-dev](https://github.com/mikemoraned/claude-dev), with its rules and skills. Read the
relevant note before working in its area:

- [`.claude/shared/memory/working-with-claude.md`](.claude/shared/memory/working-with-claude.md) —
  committing only on explicit instruction, staging only the files the work changed, recording each
  step as a tree until it is committed, keeping a slice's decomposition to a plan the user can
  check, keeping formatting out of feature commits, tracing a repeat to its source before
  memoising it, keeping an optimisation only once a measurement justifies it, committing a spike
  before removing it, keeping every memory and setting in a repo, verifying a change with an
  integration test, keeping shell plain, clearing prose that states a rejected design, and
  writing a changed design as though it had been there from the start
- [`.claude/shared/memory/test-expectations.md`](.claude/shared/memory/test-expectations.md) — a
  test writes its expected values as literals, never through the code's own constants or helpers,
  and names a literal that stands for something in a test-local `const`
- [`.claude/shared/memory/docs-style.md`](.claude/shared/memory/docs-style.md) — reference docs
  are written abstractly and in dry language, a README change cites the sources behind it, another
  project is linked at its first mention, and a doc records nothing of its own history
- [`.claude/shared/memory/open-source-dependencies.md`](.claude/shared/memory/open-source-dependencies.md)
  — prefer community-governed open-source libraries and formats over a vendor's
- [`.claude/shared/memory/python-conventions.md`](.claude/shared/memory/python-conventions.md) —
  keep Python minimal, in a uv project dir, and use polars rather than pandas

bobby's own notes are in `.claude/memory/`, indexed by `.claude/memory/MEMORY.md`.

A change to `.claude/shared/` gets a commit of its own, which `/claude-dev-push` sends to
claude-dev. Guidance for bobby alone goes in `.claude/` outside `shared/`.

## Prose

Any turn that writes or edits prose a human reads starts by invoking both writing skills with the
Skill tool, before the first draft:

- `softaworks-agent-toolkit-writing-clearly-and-concisely`
- `technical-writing`

Prose covers the READMEs, `docs/`, slice docs, commit messages, comments, and every string in the
code that a person reads, such as an error message or a CLI argument's help. Spelling is British.

A Stop hook enforces this. [prose-gate](https://github.com/mikemoraned/prose-gate) is the gate,
`.claude/settings.json` wires it, and `just prerequisites` installs it, once per machine.

## Prerequisites

```
just prerequisites
```

## Key Commands

- `just prune` — run skeet-prune (listens to firehose, classifies images, saves matches)
- `just clippy` — always run after completing each task
- `just test` — run all unit + integration tests (integration tests spin up local dependencies via testcontainers; requires Docker)
  - **Claude:** you run in a sandbox without Docker — use `just test-no-docker` instead
- `just test-no-docker` — same as `just test` but omits testcontainers-based tests; safe to run without Docker
- `just end_to_end_test` — run tests that require live external APIs (OpenAI, Cloudflare, staging)
- `just mutants-on-diff` — run mutation testing on changed code, **scoped to core logic**: pure, invariant-bearing code and domain/value types (e.g. `shared`, `model`-layer types, and any pure function you'd proptest — wherever it lives). Run it after a non-trivial change to such code. **Skip it for IO/glue/wiring** — store/redis/network adapters, HTTP handlers, pipeline orchestration, telemetry emit, CLI bins — where surviving mutants are usually equivalent or only killable by integration tests, so chasing them burns slow compute for no real signal. "Core" is by *nature*, not a fixed crate/path list; CLI bins and build scripts are excluded mechanically in `.cargo/mutants.toml`, the rest is this judgment.
  - **Claude:** you run in a sandbox without Docker — use `just mutants-on-diff-no-docker` (its per-mutant test runs omit `_docker` tests) instead. Note the whole-diff run may exceed the sandbox's background-task window during its initial build; if so, scope it (e.g. `cargo mutants --in-diff … -f <file> --re <fn-names> -- -E 'package(<crate>) and kind(lib)'`) to the changed core.
- `just validate-storage` — validate store read/write works

## Methodology

We follow a Walking Skeleton approach: incremental end-to-end slices.

### Test-Driven Development

When doing TDD, always keep the code compiling at every step:
1. Write a stub that compiles but returns a wrong/trivial value (e.g. `0`, `false`, `""`)
2. Write tests asserting the correct behaviour — they should **fail** (wrong value, not compile error)
3. Implement correctly — tests should now pass

## Reference Docs

Read whichever are relevant before starting work:

Slice tracking:

- `@docs/current-slice.md` — currently active slice, its milestone, and remaining tasks
- `@docs/next-slices.md` — upcoming slices, grouped by milestone
- `@docs/completed-slices-v1.md`, `@docs/completed-slices-v2.md` — summaries of each milestone's
  completed slices

Architecture:

- `@docs/architecture.md` — background, target architecture, constraints, technology choices
- `@docs/skeet-prune-pipeline.md` — the staged stream-processing pipeline `skeet-prune` runs
- `@docs/skeet-store-architecture.md` — `skeet-store`'s ports-and-adapters (hexagonal) layout
- `@docs/versioning.md` — versioning and the production / staging separation
- `@docs/remote-setup.md` — the Hetzner k3s cluster the production components run on

Models (see the Models invariant below):

- `@docs/ocrs-text-detection.md` — ocrs text detection & recognition models
- `@docs/yunet-face-detection.md` — YuNet face detection model

## Shell Commands

Never re-issue a build or test command if one is already running or has just completed. If a command is taking a while, wait for it rather than spawning duplicates.

## Committing

- **Never `git commit` (or `git push`) without explicit approval.** Make the changes, then stop.
- At a natural commit point (or when asked to stop), propose a **pithy** commit message — minimal, capturing intent plus any significant changes — and show it for review. Do not commit yet.
- Commit only after the user says to. "Give me a commit message" / "what's the commit" means **show** the message, not run the commit.

## Security

Never generate shell commands that capture secrets in a variable — always use `op run --env-file` patterns so credentials flow through the process environment without touching the LLM context.

## Invariants / Style

- **Models:** download to `models/` dir; document each in `docs/` (origin, purpose, rationale)
- **Code over comments:** write no comment by default, as
  [`.claude/shared/rules/does-it-bring-joy.md`](.claude/shared/rules/does-it-bring-joy.md)
  describes. Substantive docs go in `docs/`
- **Stability:** no `-pre` dependency versions; no direct git dependency versions
  - Exception: `jetstream-oxide` (pre-1.0) is allowed as the best available Rust Jetstream client
- **CLI apps:** all config via named CLI params (e.g. `--long-form VALUE`); no env vars except `RUST_LOG` and secrets (which use `BOBBY_`-prefixed env vars injected via `op run --env-file bobby-local.env` or a per-service staging file like `bobby-feed-staging.env`)
- **Justfile:** capture all command-line invocations in the Justfile
