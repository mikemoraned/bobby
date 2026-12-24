# Current Slice: follow the shared rules

Milestone: V2

### Target

bobby's code follows every rule that [claude-dev](https://github.com/mikemoraned/claude-dev)
shares in `.claude/shared/rules/`, and its tests and `cargo clippy` pass. A survey of the code
against each rule comes first, and lists the changes it finds as tasks. The changes follow only
once the survey lands.

### Decisions

Decisions taken before starting, as each changes what gets built. The user confirmed them on
2026-12-24.

- **The survey covers `rust.md`'s baselines as well as its bullets.** `rust.md` extends the
  [Rust API Guidelines](https://rust-lang.github.io/api-guidelines/checklist.html) and the
  [Microsoft Pragmatic Rust Guidelines](https://microsoft.github.io/rust-guidelines/), so following
  it means following them too. The alternative was to check only the bullets and the `C-*` codes
  they cite. That survey is smaller, but it leaves the baselines unchecked.
- **The comment rule becomes one task per crate.** At the start of the slice, the crates hold 624
  `//` lines, 2,062 `///` lines and 205 `//!` lines. Of these, 2,563 are under `src/` and 319 are
  under `tests/`. A task per crate gives a commit small enough to review. A task per file gives
  more than 90 tasks. A task per comment kind cuts across every crate at once.
- **The survey covers the Justfiles, the Python and JS, and the slice docs, as well as the
  crates.** `does-it-bring-joy.md` governs `Justfile`, `just/*.just`, `model-conversion/*.py` and
  `crates/skeet-appraise/static/*.js`. `slices.md` governs the slice docs.
- **A survey task is ticked once it lists its changes.** Each change becomes a task under
  `#### Changes`, in the group for its rule. A rule with nothing to change gets a one-line note
  in place of a group.
- **Generated code stays out.** The `include!` in `crates/face-detection/src/lib.rs` pulls in a
  generated binding. That binding keeps its `#![allow]`, as `rust.md` describes.

#### Already holds

A count at the start of the slice found none of these, so the survey has no task for them:
`#[allow(dead_code)]`, `macro_rules!`, `src/main.rs` or a binary in a `src/bin/` subdirectory, a
`&mut Vec<_>` parameter, or a constructor that takes `mut` arguments.

#### Open questions

- **What `#### Changes` holds** waits on the survey. Its groups, and their order, come from what
  the survey finds. A second pass of this decomposition writes them, and the changes start only
  once that pass is committed.

### Tasks

#### Survey

Comments:

* [x] count the `//`, `///` and `//!` lines in each crate under `crates/`, and add one task per crate that has any
* [x] survey the recipe comments in `Justfile` and `just/*.just` for help that spans more than one line, and for comments in recipe bodies or above variables
* [x] survey `model-conversion/*.py` and `crates/skeet-appraise/static/*.js` for comments
* [x] survey the comments in each crate's `Cargo.toml` for any that do not mark a deviation from the workspace

Lints and panics:

* [x] survey `[workspace.lints]` in `Cargo.toml` for the missing `allow_attributes` and `allow_attributes_without_reason`, and each crate's `Cargo.toml` for `[lints] workspace = true`
* [x] survey the 35 `#[allow(clippy::expect_used)]` and `#[allow(clippy::unwrap_used)]` attributes, each to become an `#[expect]` with a reason or to go
* [x] survey the `#![allow]` in `crates/skeet-store/src/test_utils.rs` and `crates/face-detection/src/lib.rs` against the cases `rust.md` allows
* [x] survey the `.unwrap()` and `.expect(` calls outside tests, across 91 files, for each one to become a `thiserror` error, an `unwrap()` under an `#[expect]`, or a `const fn checked`
* [ ] survey the two `Uuid::from_u128` constants for derivation from a name, or a `uuid!` literal

Types and errors:

* [ ] survey public structs and function parameters for a bare `String`, `f32` or `f64` that wants a newtype, and each newtype parsed from a string for `FromStr` and `new`
* [ ] survey function parameters for a bare `bool` or `Option` whose meaning is opaque at the call site
* [ ] survey public types for `Debug`, and for the common traits that apply but are not derived
* [ ] survey functions that return `bool` for success, and return enums that hold a failure variant
* [ ] survey library crates for errors that are not `thiserror` enums
* [ ] survey for sentinel values (`0`, `-1`, `""`) that stand for absence where an `Option` fits
* [ ] survey the 16 `filter_map` and 25 `unwrap_or_default` calls for a failure dropped or replaced with a default

Structure:

* [ ] survey `crates/shared` for policy or business-logic methods on its types
* [ ] survey each `lib.rs` against the 300-line cap, with `face-detection` at 299 lines and `shared` at 287
* [ ] survey the 90 `pub use` lines for re-exports that keep an old path alive
* [ ] survey the 8 `continue` statements
* [ ] survey parallel and async work (`buffered`, `buffer_unordered`, `join_all`) for outputs aligned by position rather than keyed by identity
* [ ] survey for hand-rolled logic, such as statistics, metrics, parsing or time, that a published crate covers
* [ ] survey for a feature's on/off switch derived from whether its config is present

Binaries and flags:

* [ ] survey duration flags and config values for a count of seconds or minutes, in `skeet-prune/src/bin/pruner.rs`, `skeet-publish/src/bin/skeet_publish.rs`, `skeet-refine/src/bin/live_refine.rs`, the two `prom.rs` files, `observability/src/tempo.rs` and `skeet-feed/src/handlers.rs`
* [ ] survey binaries, the library code they call, and tests for messages that name a recipe or other caller, starting from the two string literals that contain `just <recipe>`

Toolchain and dependencies:

* [ ] survey `rust-toolchain.toml` (`1.94`) against the latest stable Rust, and the workspace edition against the latest edition
* [ ] survey crate dependencies that two or more crates share but `[workspace.dependencies]` does not hold

Tests:

* [ ] survey tests for `_docker` names on every testcontainers test, for proptest where an invariant fits, and for integration tests that bypass a public HTTP endpoint

Baselines and docs:

* [ ] survey each crate against the [Rust API Guidelines checklist](https://rust-lang.github.io/api-guidelines/checklist.html), leaving out what the tasks above already cover
* [ ] survey each crate against the [Microsoft Pragmatic Rust Guidelines](https://microsoft.github.io/rust-guidelines/), leaving out what the tasks above already cover
* [ ] survey `docs/next-slices.md` and `docs/completed-slices-*.md` against `slices.md`

#### Changes

Each survey task adds its changes here, in the group for its rule. A second pass orders the
groups, once the survey lands.

Comments, one task per crate. Each count covers whole-line comments and comments after code.
No crate holds a doctest or commented-out code.

* [ ] absorb or delete the comments in `bluesky`: 126 lines in 8 files
* [ ] absorb or delete the comments in `build-support`: 5 lines in 1 file
* [ ] absorb or delete the comments in `cloudflare-exporter`: 10 lines in 2 files
* [ ] absorb or delete the comments in `eval`: 147 lines in 9 files
* [ ] absorb or delete the comments in `face-detection`: 53 lines in 5 files
* [ ] absorb or delete the comments in `observability`: 13 lines in 3 files
* [ ] absorb or delete the comments in `openai-exporter`: 8 lines in 2 files
* [ ] absorb or delete the comments in `shared`: 275 lines in 19 files
* [ ] absorb or delete the comments in `skeet-appraise`: 311 lines in 19 files, 153 of them under `tests/`
* [ ] absorb or delete the comments in `skeet-feed`: 434 lines in 16 files, 73 of them under `tests/`
* [ ] absorb or delete the comments in `skeet-prune`: 315 lines in 19 files, 5 of them under `tests/`
* [ ] absorb or delete the comments in `skeet-publish`: 539 lines in 22 files, 95 of them under `tests/`
* [ ] absorb or delete the comments in `skeet-refine`: 237 lines in 17 files
* [ ] absorb or delete the comments in `skeet-store`: 337 lines in 39 files
* [ ] absorb or delete the comments in `skin-detection`: 18 lines in 1 file
* [ ] absorb or delete the comments in `test-support`: 22 lines in 1 file
* [ ] absorb or delete the comments in `text-detection`: 21 lines in 3 files
* [ ] absorb or delete the comments in `web-support`: 53 lines in 2 files

Justfile comments. Fourteen recipes have one line of help and keep it. No recipe body holds a
comment.

* [ ] cut the help for `generate-fallback-preview` (`just/feed.just`), `publish-r2` (`just/publish.just`) and `train-replicated` (`just/refine.just`) to one line each, and move the rest to `docs/`
* [ ] absorb or delete the comments above `LOCAL_OTEL_RESOURCE_ATTRS` (`Justfile`) and `NAMESPACE` (`just/cluster.just`)
* [ ] turn the free-standing comment above `prune` (`just/prune.just`) into its one-line help
* [ ] absorb or delete the section dividers in `Justfile`, `just/cluster.just` and `just/cluster-deploy.just`
* [ ] move the file-header notes in `just/cluster.just`, `just/cluster-deploy.just`, `just/container.just`, `just/local.just`, `just/observability.just`, `just/refine.just`, `just/secrets.just` and `just/store.just` to `docs/`, or delete them, with the promotion note in `just/refine.just` going to `docs/versioning.md`

Python and JS. `model-conversion/*.py` holds no comment or docstring. The only JS file,
`crates/skeet-appraise/static/htmx.min.js`, is a vendored copy of [htmx](https://htmx.org), and
stays out. The survey found a placeholder that `uv init` left, which no rule covers.

* [ ] delete `model-conversion/main.py`, and the placeholder `description` and the `readme` that names a missing file in `model-conversion/pyproject.toml`

`Cargo.toml` comments. Three entries carry one. The pins on `lzma-rust2` and `candle-core` in
`crates/face-detection/Cargo.toml` keep theirs, which states what would break.

* [ ] cut the comment on `deadpool-redis` in the workspace `Cargo.toml` to what would break without its TLS features, dropping the `HACK:` label and the commentary
* [ ] replace the pointer comment on `deadpool-redis` in `crates/skeet-appraise/Cargo.toml` with what would break, or delete it, now that `src/available_feeds.rs` imports the crate

Workspace lints. `[workspace.lints.clippy]` denies `unwrap_used` and `expect_used`, and 16 of the
18 crates take it.

* [ ] give `crates/build-support/Cargo.toml` `[lints] workspace = true`
* [ ] give `crates/test-support/Cargo.toml` `[lints] workspace = true`, allowing `unwrap_used` and `expect_used` once at the root of `src/lib.rs`, since only tests use the crate
* [ ] add `allow_attributes` and `allow_attributes_without_reason` to `[workspace.lints.clippy]`, only after the `#[allow]` tasks land, since `just clippy` denies warnings

`#[allow]` attributes. All 35 allow `expect_used` or `unwrap_used`, and most cover a whole
function. Each `expect("...")` that stays becomes an `unwrap()` under an `#[expect]`, on the
narrowest item, with its message turned into the reason.

* [ ] move the calls that cannot fail, under 20 of the attributes, to an `#[expect]`: the static regexes in `skeet-publish/src/limit.rs` and `shared/src/query_plan.rs`, the static base URLs in `shared/src/skeet_id.rs` and `bluesky/src/image_url.rs`, and the calls in `shared/src/base_url.rs`, `skeet-publish/src/effective_band.rs`, `skeet-store/src/adapters/lance/open.rs`, `skeet-prune/src/classify.rs`, `skeet-prune/src/status.rs`, `skin-detection/src/lib.rs`, `eval/src/metrics.rs`, `eval/src/split.rs`, `build_image_message` in `skeet-refine/src/refining.rs`, `face-detection/src/postprocess.rs`, `face-detection/src/lib.rs` and `skeet-refine/src/bin/sample_costs.rs`
* [ ] move the rustls `install_default` calls in the `skeet_publish`, `skeet_feed`, `generate_fallback_preview` and `skeet_appraise` binaries under an `#[expect]`, as a once-per-process startup install
* [ ] build `training_loop_threshold` in `skeet-refine/src/train/gate.rs` as a `const` item, through a new `const fn checked` on `Threshold` in `shared/src/score.rs`
* [ ] replace the `#[allow]` on `main` in `crates/text-detection/build.rs` with one allowance of both lints at the build script's root
* [ ] return an error naming the bad row from `micros_to_datetime` in `skeet-store/src/adapters/lance/arrow.rs`, which panics on a timestamp read from the store
* [ ] return an error from `load_text_detector` in `skeet-prune/src/pipeline/prune_image_stage.rs` when the bundled models fail to load
* [ ] return an error from `middlewares` in `skeet-appraise/src/project.rs` when the Redis session store fails to start, if cot's `Project` trait allows it
* [ ] return an error from `create_client` in `skeet-refine/src/refining.rs` when the OpenAI client fails to build
* [ ] return an error from `targets_filter` and `init` in `shared/src/tracing.rs` for a default filter that fails to parse, since the caller passes it in
* [ ] return an error naming the missing image from `labelled_scores` in `skeet-refine/src/train/scoring.rs`, which panics when the scores lack one
* [ ] return an error from `skeet-prune/src/bin/classify_examples.rs` for a path with no file name
* [ ] delete the `#[allow(clippy::unwrap_used)]` on `flush_and_collect` in `test-support/src/lib.rs`, once the crate allows both lints at its root

Module-level `#![allow]` attributes. Two modules carry them, and both fit a case `rust.md`
allows. `allow_attributes` passes over an inner attribute, but
`allow_attributes_without_reason` does not.

* [ ] merge the two `#![allow]` attributes on `model` in `crates/face-detection/src/lib.rs` into one that also names `allow_attributes` and `allow_attributes_without_reason`, with its comment turned into the reason
* [ ] give the `#![allow(clippy::expect_used)]` in `crates/skeet-store/src/test_utils.rs` a reason, in place of its four-line comment, since only tests and the `test-helpers` feature build the module

`unwrap()` and `expect()` calls outside tests: nothing more to change. `just clippy` passes with
`unwrap_used` and `expect_used` denied, so each call outside a test sits under an attribute above,
in `crates/text-detection/build.rs`, or in `test-support`.

#### Wrap-up

* [ ] run `just clippy`
* [ ] run `just test-no-docker`
* [ ] run `just test-doc-links`
* [ ] run `just mutants-on-diff-no-docker`, scoped to the core code the changes touched
