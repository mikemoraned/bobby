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

The second pass ordered the changes, after the survey. The user confirmed its decisions on
2026-12-24 and 2026-12-25.

- **The changes run in five phases, and each phase groups its tasks by rule.** Groundwork comes
  first, so the later work lands on the upgraded dependencies. Types, errors and structure come
  next. Comments come after them, because a comment often states what a new name or type can
  carry. Lints follow, because `just clippy` denies warnings. The toolchain moves last, because
  the Docker base image for `1.101` must exist first, and no earlier change needs the new
  compiler. A phase per crate
  was the alternative. Each commit would then mix every rule, which makes it harder to review.
- **`detected_text` becomes an `Option`, and a migration rewrites each existing `""` to null.**
  The column then means one thing in every row, and the decoder needs no special case. Reading
  `""` as `None` needs no migration, but it keeps that special case in the decoder.
- **`Band::is_visible_in_feed` stays in `shared`.** `skeet-publish` and `skeet-refine` both need
  the same answer to which bands the feed shows, and one definition keeps them in step. A copy
  in each crate lets the two drift apart.
- **The config types in `shared` keep their text parsing and formatting, and their callers own
  the file I/O.** `shared` then holds no I/O, and each type keeps one parser. Moving the types
  out of `shared` was the alternative, but four crates besides `test-support` read them.
- **The slice adopts `M-STATIC-VERIFICATION`'s lints, except the `cargo` group and five lints
  that ask for doc comments or `#[must_use]`.** It takes the `[lints.rust]` set, the restriction
  lints and `clippy::pedantic`. `missing_errors_doc`, `missing_panics_doc`, `doc_markdown` and
  `too_long_first_doc_paragraph` ask for the doc comments that `does-it-bring-joy.md` rules out.
  `must_use_candidate` raises 197 warnings for little gain. After the `#[allow]` and `Debug` tasks,
  about 255 warnings remain, and 116 of them are casts. Adopting only the restriction lints
  leaves the casts unchecked. Adopting every lint means about 180 doc comments.
- **`cot` goes to `0.8` in this slice.** The upgrade fixes neither the TLS workaround on
  `deadpool-redis` nor the `RootHandler` that `Project::middlewares` returns. The Redis session
  store therefore starts in the binary, before the project. Deferring the upgrade to a later
  slice was the alternative.
- **The slice tries `burn` `0.22`, to delete the pins in `face-detection`.** If it fails to build
  without them, the crate stays on `0.20` and keeps its pins.

#### Rejected / deferred

- **`smartcore` metrics in place of `eval/src/confusion.rs`.** In `smartcore` `0.7`, `get_score`
  panics on inputs of different lengths, and returns a bare `f64`. A precision with no positive
  predictions then has no `None` to return. A release that returns a `Result` or an `Option`
  would bring it back.
- **The `clippy::cargo` group.** It asks for the metadata that crates.io needs, and bobby
  publishes no crate. Its run over the workspace also exceeded 15 minutes. Publishing a crate
  would bring it back.

#### Already holds

A count at the start of the slice found none of these, so the survey has no task for them:
`#[allow(dead_code)]`, `macro_rules!`, `src/main.rs` or a binary in a `src/bin/` subdirectory, a
`&mut Vec<_>` parameter, or a constructor that takes `mut` arguments.

#### Open questions

- **The tools that `M-STATIC-VERIFICATION` names**, such as `cargo-audit`, `cargo-hack`,
  `cargo-udeps` and `miri`. No task in this slice needs them.
- **Whether `burn` `0.22` builds without the pins** decides whether the pins and their comment
  in `crates/face-detection/Cargo.toml` go.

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
* [x] survey the two `Uuid::from_u128` constants for derivation from a name, or a `uuid!` literal

Types and errors:

* [x] survey public structs and function parameters for a bare `String`, `f32` or `f64` that wants a newtype, and each newtype parsed from a string for `FromStr` and `new`
* [x] survey function parameters for a bare `bool` or `Option` whose meaning is opaque at the call site
* [x] survey public types for `Debug`, and for the common traits that apply but are not derived
* [x] survey functions that return `bool` for success, and return enums that hold a failure variant
* [x] survey library crates for errors that are not `thiserror` enums
* [x] survey for sentinel values (`0`, `-1`, `""`) that stand for absence where an `Option` fits
* [x] survey the 16 `filter_map` and 25 `unwrap_or_default` calls for a failure dropped or replaced with a default

Structure:

* [x] survey `crates/shared` for policy or business-logic methods on its types
* [x] survey each `lib.rs` against the 300-line cap, with `face-detection` at 299 lines and `shared` at 287
* [x] survey the 90 `pub use` lines for re-exports that keep an old path alive
* [x] survey the 8 `continue` statements
* [x] survey parallel and async work (`buffered`, `buffer_unordered`, `join_all`) for outputs aligned by position rather than keyed by identity
* [x] survey for hand-rolled logic, such as statistics, metrics, parsing or time, that a published crate covers
* [x] survey for a feature's on/off switch derived from whether its config is present

Binaries and flags:

* [x] survey duration flags and config values for a count of seconds or minutes, in `skeet-prune/src/bin/pruner.rs`, `skeet-publish/src/bin/skeet_publish.rs`, `skeet-refine/src/bin/live_refine.rs`, the two `prom.rs` files, `observability/src/tempo.rs` and `skeet-feed/src/handlers.rs`
* [x] survey binaries, the library code they call, and tests for messages that name a recipe or other caller, starting from the two string literals that contain `just <recipe>`

Toolchain and dependencies:

* [x] survey `rust-toolchain.toml` (`1.94`) against the latest stable Rust, and the workspace edition against the latest edition
* [x] survey crate dependencies that two or more crates share but `[workspace.dependencies]` does not hold

Tests:

* [x] survey tests for `_docker` names on every testcontainers test, for proptest where an invariant fits, and for integration tests that bypass a public HTTP endpoint

Baselines and docs:

* [x] survey each crate against the [Rust API Guidelines checklist](https://rust-lang.github.io/api-guidelines/checklist.html), leaving out what the tasks above already cover
* [x] survey each crate against the [Microsoft Pragmatic Rust Guidelines](https://microsoft.github.io/rust-guidelines/), leaving out what the tasks above already cover
* [x] survey `docs/next-slices.md` and `docs/completed-slices-*.md` against `slices.md`

#### Changes

The survey's changes, in five phases. Within a phase, the groups follow one rule each.

##### Phase 1: groundwork

The later phases land on the upgraded dependencies, so this phase comes first.

Upgrades:

* [x] raise `cot` from `0.6` to `0.8` in `skeet-appraise` and `skeet-feed`
* [ ] raise `burn`, `burn-store` and `burn-import` in `crates/face-detection/Cargo.toml` to `0.22`, delete the `lzma-rust2` and `candle-core` pins and their comment if it builds without them, and stay on `0.20` otherwise

Shared dependencies:

* [ ] declare `async-trait` in `skeet-store`, and `futures` in `skeet-store` and `skeet-refine`, through the workspace entries that the other crates use
* [ ] move `prometheus-reqwest-remote-write`, which `cloudflare-exporter` and `openai-exporter` both declare, to `[workspace.dependencies]`
* [ ] move `skeet-store`, which five crates declare by path, and `face-detection`, `skin-detection` and `text-detection`, which `skeet-prune` declares by path, to `[workspace.dependencies]`
* [ ] add `humantime` to `[workspace.dependencies]`, for the duration tasks in phase 2

Workspace lints. `[workspace.lints.clippy]` denies `unwrap_used` and `expect_used`, and 16 of the
18 crates take it. Phase 4 adds the other lints.

* [ ] give `crates/build-support/Cargo.toml` `[lints] workspace = true`
* [ ] give `crates/test-support/Cargo.toml` `[lints] workspace = true`, allowing `unwrap_used` and `expect_used` once at the root of `src/lib.rs`, since only tests use the crate

##### Phase 2: types, errors and structure

The paths change first, so the later changes in this phase land on the final paths.

Re-exports and paths. The other `pub use` lines re-export a crate's own modules, as part of its
API.

* [ ] delete the re-exports of `shared` types from `skeet-store/src/lib.rs`, `eval/src/metric_types.rs`, `skeet-refine/src/model.rs` and `face-detection/src/lib.rs`, and import each from `shared` at its call sites
* [ ] make private each module whose items its `lib.rs` re-exports, so each item has one path (`M-SINGLE-ITEM-PATH`): three in `bluesky`, six in `shared`, `versioned_cache` in `skeet-store` and `conditional_get` in `web-support`
* [ ] rename `VersionedCache::get_cached_if_current` (`skeet-store/src/versioned_cache.rs`) to drop its `get_` prefix (`C-GETTER`)

Policy in `shared`. Its other methods construct, parse, convert or format.

* [ ] delete `DiscoveredAt::is_within_hours` (`shared/src/timestamps.rs`) and `RefineModel::is_positive` (`shared/src/refine_model.rs`), which only their own tests call
* [-] decide whether `Band::is_visible_in_feed` (`shared/src/band.rs`) moves out of `shared`, since `skeet-publish` uses it to publish and `skeet-refine` uses it to label training data — moot: it stays, as Decisions records
* [ ] replace `PruneConfig::from_file` (`shared/src/lib.rs`), `BlocklistConfig::from_file` and `save` (`shared/src/blocklist.rs`), and `RefineModels::load`, `load_or_empty` and `save` (`shared/src/refine_model.rs`) with a parse from text and a format to text, and read and write the files in their callers

`lib.rs` size: nothing to change. No `lib.rs` exceeds 300 lines. The comment tasks shorten
`face-detection` (299 lines) and `shared` (287).

`#[allow]` attributes. All 35 allow `expect_used` or `unwrap_used`, and most cover a whole
function. Each `expect("...")` that stays becomes an `unwrap()` under an `#[expect]`, on the
narrowest item, with its message turned into the reason.

* [ ] move the calls that cannot fail, under 20 of the attributes, to an `#[expect]`: the static regexes in `skeet-publish/src/limit.rs` and `shared/src/query_plan.rs`, the static base URLs in `shared/src/skeet_id.rs` and `bluesky/src/image_url.rs`, and the calls in `shared/src/base_url.rs`, `skeet-publish/src/effective_band.rs`, `skeet-store/src/adapters/lance/open.rs`, `skeet-prune/src/classify.rs`, `skeet-prune/src/status.rs`, `skin-detection/src/lib.rs`, `eval/src/metrics.rs`, `eval/src/split.rs`, `build_image_message` in `skeet-refine/src/refining.rs`, `face-detection/src/postprocess.rs`, `face-detection/src/lib.rs` and `skeet-refine/src/bin/sample_costs.rs`
* [ ] move the rustls `install_default` calls in the `skeet_publish`, `skeet_feed`, `generate_fallback_preview` and `skeet_appraise` binaries under an `#[expect]`, as a once-per-process startup install
* [ ] build `training_loop_threshold` in `skeet-refine/src/train/gate.rs` as a `const` item, through a new `const fn checked` on `Threshold` in `shared/src/score.rs`
* [ ] replace the `#[allow]` on `main` in `crates/text-detection/build.rs` with one allowance of both lints at the build script's root
* [ ] return an error naming the bad row from `micros_to_datetime` in `skeet-store/src/adapters/lance/arrow.rs`, which panics on a timestamp read from the store
* [ ] return an error from `load_text_detector` in `skeet-prune/src/pipeline/prune_image_stage.rs` when the bundled models fail to load
* [ ] build the Redis session store in `skeet-appraise/src/bin/skeet_appraise.rs` before the project starts, and return its error there, since `Project::middlewares` in `skeet-appraise/src/project.rs` returns a `RootHandler` in `cot` `0.8` too; only after the `cot` upgrade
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

`Uuid::from_u128`: nothing to change. Both calls build arbitrary IDs in proptest strategies in
`shared/src/image_id.rs`, and no UUID constant exists elsewhere.

Newtypes. Parsers and constructors that take `&str` as their input stay as they are.

* [ ] give `Face` (`face-detection/src/lib.rs`) and `Detection` (`face-detection/src/postprocess.rs`) a typed box and score in place of five `f32` fields each
* [ ] parse the HTTP query structs into domain types where they enter: `AdminQuery`, `AppraiseQuery`, `CallbackQuery` and `LoginQuery` in `skeet-appraise`, and `FeedSkeletonQuery` in `skeet-feed`
* [ ] carry typed values instead of formatted strings in `AdminRow` (`skeet-appraise/src/admin.rs`) and `HomeEntry` (`skeet-appraise/src/handlers.rs`), with each optional band reaching the template as an `Option` instead of `""`
* [ ] type the URLs and secrets in `OAuthConfig`, `AppraiseProject`, `StoreArgs` and `FeedParams`, and the `url` that `connect` takes in `skeet-publish/src/redis_client.rs`
* [ ] type the IDs and times in the Tempo response structs in `observability/src/tempo.rs`, parsing `start_time_unix_nano` and `end_time_unix_nano` where they enter instead of defaulting a failure to 0
* [ ] type `CostEntry` in `openai-exporter/src/openai.rs`: `amount_usd` as money, and `line_item` and `project_id` as `Option`s instead of `""`
* [ ] take `ModelName` from `shared` in place of a model `&str` or `String` in `temperature_for`, `build_candidate_model`, `LlmMetrics::record_success`, `LlmMetrics::record_error` and `TrainingInputs`, all in `skeet-refine`
* [ ] take a typed value in place of `&str` in `PublishMetrics::record_list_size`, `OAuthConfig::is_allowed`, `set_etag` and `RefineModels::insert_unverified`
* [ ] give `ModelName`, `RefinePrompt`, `Label` and `ModerationLabel` in `shared` a `FromStr`, and a `new` that refuses an empty string

Parameters:

* [ ] replace the `bool` parameters of `ConfusionMatrix::record` (`eval/src/confusion.rs`), `missing_note` (`skeet-appraise/src/handlers.rs`) and `FeedSource::skeleton` (`skeet-publish/src/source.rs`) with two-variant enums

The `Option` parameters read clearly at their call sites, and stay.

Traits:

* [ ] implement `Debug` on the 41 public types in `skeet-appraise` and `skeet-feed` that lack it, mostly middleware layers, services and extractors
* [ ] implement `Debug` on the 33 public types in the other crates that lack it, mostly clients, metrics handles and pipeline stages
* [ ] derive `Hash` on the value newtypes in `shared`, `eval` and `cloudflare-exporter` that lack it, and `PartialEq` on `Percentage`
* [ ] derive `Clone`, `PartialEq` and `Eq` on the error types that lack them, in `shared`, `eval`, `skeet-publish`, `skeet-refine` and `skeet-appraise`
* [ ] replace the `Deref` on `RejectionCategories` (`shared/src/rejection.rs`), which is no smart pointer, with methods (`C-DEREF`)

Outcomes and errors:

* [ ] return an outcome that keeps an inconclusive check apart from a definite answer, in place of a `bool` that folds in a failure, from `probe_one_skeet` (`bluesky/src/existence/skeet_prober.rs`) and `already_exists` (`skeet-prune/src/persistence.rs`)
* [ ] move `MetaFilterOutcome::FetchFailed` in `skeet-prune/src/pipeline/prune_meta_stage.rs` to the `Err` side of a `Result`
* [ ] replace `Box<dyn std::error::Error>` with a `thiserror` enum in the library code of `bluesky/src/firehose.rs` and `skeet-refine/src/train/refinement.rs`
* [ ] convert errors through `From` in place of the nine `map_err` calls in `skeet-feed/src/feed_config.rs`, `skeet-appraise/src/auth_config.rs` and `text-detection/src/lib.rs`, where the variant wraps its source (`M-FROM-ERROR`)
* [ ] give `OtelGuard` and `MetricsGuard` (`shared/src/tracing.rs`) a `shutdown` that returns its error, since their `Drop` blocks while it flushes (`C-DTOR-BLOCK`)

Failures replaced with a default. The other `filter_map` and `unwrap_or_default` calls look up
keys or join maps, where a missing entry is expected.

* [ ] keep the parse failure in `skeet-prune/src/bin/add_to_blocklist.rs`, where a blocklist that fails to parse becomes an empty one, which the binary then saves over the file
* [ ] return an error from `CdnSkeetProber::new` and `CdnImageProber::new` in `bluesky/src/existence/` when the HTTP client fails to build, in place of a default client with no timeout
* [ ] keep the read failure where an error path reads a response body with `text().await.unwrap_or_default()`, in `bluesky/src/post_thread.rs`, both `prom.rs` files and `openai-exporter/src/openai.rs`
* [ ] return an error for a bucket timestamp out of range in `openai-exporter/src/openai.rs`, in place of the epoch
* [ ] return an error or `None` from `Usd::ratio_as_f64` and `Usd::ratio_floor` (`eval/src/usd.rs`) for a ratio that does not fit, in place of 0
* [ ] refuse a `run_at` before 1970 in `RunId::from_run_at` (`eval/src/results.rs`), in place of clamping it to 0
* [ ] report the list names that `PublishedListCatalog` (`skeet-publish/src/published_list_catalog.rs`) fails to parse, in place of dropping them
* [ ] report the directory entries that fail to read in `skeet-prune/src/bin/classify_examples.rs`, in place of dropping them

Sentinels:

* [ ] make `detected_text` an `Option` in `ImageRecord` and `StoredImageSummary` (`skeet-store/src/model/image.rs`), and its column nullable in `skeet-store/src/adapters/lance/schema.rs`
* [ ] add a binary to `skeet-store`, with a recipe in `just/store.just`, that makes the `detected_text` column nullable and rewrites each `""` in it to null, only after the `Option` task
* [ ] run the `detected_text` migration against the staging store, then the production store, with the user's approval for each
* [ ] omit the `bucket` label in `cloudflare-exporter/src/prom.rs` when the operation has no bucket, in place of `""`
* [ ] return no score from `refine_image_resilient` (`skeet-refine/src/refining.rs`) after exhausted retries, in place of the `0.0` that `FallbackAfterRetries` marks

Fan-out. `skeet-refine/src/batch.rs`, `skeet-refine/src/train/scoring.rs` and
`skeet-feed/src/preview/tiles.rs` key each output by its input.

* [ ] key the scores from `score_all` in `skeet-refine/src/bin/refine_eval.rs` by image ID, in place of a `Vec` aligned by position
* [ ] collect every result in `download_candidate_images` (`skeet-prune/src/firehose.rs`), whose loop stops at the first image that fails to download, and report each failure
* [ ] report a probe task that panics in `bluesky/src/existence.rs`, in place of dropping its `JoinError`

`continue`:

* [ ] restructure the loops that use `continue` in `skeet-prune/src/bin/classify_examples.rs`, `skeet-prune/src/bin/eval.rs`, `observability/src/trace_analysis.rs`, `skeet-refine/src/llm_metrics.rs`, `face-detection/src/postprocess.rs` (two), `skeet-refine/src/bin/live_refine.rs` and `skeet-refine/src/bin/sample_costs.rs`

Hand-rolled logic. Retries and backoff use `backon`.

* [-] decide whether `smartcore` metrics replace the precision, recall and F1 in `eval/src/confusion.rs`, after checking the latest version's API — moot: the hand-rolled metrics stay, as Rejected / deferred records
* [ ] format durations with `humantime` in place of `fmt_ns` in `observability/src/trace_analysis.rs`

Feature switches:

* [ ] give GitHub OAuth in `skeet-appraise/src/bin/skeet_appraise.rs` a flag of its own, in place of switching it on when the client ID, secret and admin users are all present, and read `--admin-users` as a list
* [ ] give Plausible analytics in `skeet-feed/src/bin/skeet_feed.rs` a flag of its own, in place of switching it on when `--plausible-script-url` is present

Durations. The `timestamp_ms` fields in both `prom.rs` files and `target_epoch_ms` in
`skeet-feed/src/handlers.rs` are points in time on a wire format, and stay.

* [ ] read the duration flags as `humantime` text, renamed without their unit: `--status-interval-secs`, `--statistics-flush-secs` and `--drain-timeout-secs` in `skeet-prune/src/bin/pruner.rs`, `--interval-secs` and `--existence-ttl-secs` in `skeet-publish/src/bin/skeet_publish.rs`, and `--interval-secs` in `skeet-refine/src/bin/live_refine.rs`
* [ ] read `--lookback-minutes` in `observability/src/bin/trace-summary.rs` and `--minutes` in `skeet-store/src/bin/show-prune-statistics.rs` as `humantime` text, and change the recipe arguments in `just/observability.just` and `just/store.just` to match
* [ ] take a `Duration` in place of `lookback_secs` in `observability/src/tempo.rs` and `max_age_hours` in the `scored_view` port and its Lance adapter in `skeet-store`

Messages and logs:

* [ ] state only the missing env var in the error in `observability/src/bin/trace-summary.rs`, which names `op run` and an env file
* [ ] state only the missing blocklist JSON in the panic in `skeet-prune/tests/blocklist.rs`, which names the `cargo run` that writes it
* [ ] return the health report from `skeet-store/src/health.rs` for its binary to print, in place of printing from the library (`M-LOG-NOT-PRINT`)
* [ ] turn the five log calls that format their values into the message into structured fields, in `shared/src/tracing.rs`, `skeet-prune/src/pipeline/firehose_stage.rs`, `prune_meta_stage.rs`, `prune_image_stage.rs` and `skeet-prune/src/status.rs` (`M-LOG-STRUCTURED`)

`abort-multipart-uploads` names its own `--abort` flag, which a binary may do.

Tests. Every test that starts a container carries `_docker` in its name, and the integration
tests in `skeet-appraise` and `skeet-feed` drive and check the app through HTTP. They seed the
store or Redis directly only with data that no endpoint writes. `Order`, `Zone` and `Rejection`
already round-trip every variant in a test.

* [ ] add a proptest that each value round-trips through `Display` and `FromStr`, for `AccountTag` and `BucketName` (`cloudflare-exporter`), `BlueskyCid` (`shared`), `ImageUrl` (`bluesky`), `Limit` (`skeet-publish`), `ModelProvider` (`shared`), and `Purpose`, `RunId`, `SnapshotId` and `Usd` (`eval`)
* [ ] add a proptest for `ModelName`, `RefinePrompt`, `Label` and `ModerationLabel`, only after the task that gives them `FromStr`
* [ ] round-trip every `RejectionCategory` variant through `Display` and `FromStr` in a test in `shared/src/rejection.rs`

Baselines. The checklists are the Rust API Guidelines' 50 items and version 2026.6 of the
Microsoft Pragmatic Rust Guidelines' 90 items. The tasks above carry each item that adds a change,
with its code. Many items repeat a rule surveyed above, and add no task. These stay as they are:

- **Overridden by the shared rules.** The documentation items (`C-CRATE-DOC`, `C-EXAMPLE`,
  `C-FAILURE`, `M-MODULE-DOCS`, `M-CANONICAL-DOCS`, `M-FIRST-DOC-SENTENCE`, `M-DOC-INLINE` and
  `M-DOCUMENTED-MAGIC`) give way to `does-it-bring-joy.md`. `M-ERRORS-CANONICAL-STRUCTS` gives
  way to the `thiserror` enums, and `M-APP-ERROR` to `Box<dyn Error>` in binaries, that
  `rust.md` asks for.
- **For published crates.** No crate is published, so `C-METADATA`, `C-RELNOTES`, `C-STABLE`,
  `C-PERMISSIVE` and `C-SEALED` do not apply.
- **Nothing to check.** The code has no macros, FFI or `unsafe`.
- **Waiting on a measurement.** The performance items, `M-MIMALLOC-APPS` and `M-TARGET-CPU`.
- **By design.** The `dyn` ports that `M-DI-HIERARCHY` ranks last are the layout that
  `docs/skeet-store-architecture.md` describes. The extractor newtypes with a `pub` field guard
  no invariant.

Phase 4 carries `M-STATIC-VERIFICATION`.

Slice docs: nothing to change. `docs/next-slices.md` holds one milestone with its Target, then
`# Unassigned` last, and each milestone so far has its own completed-slices doc.

##### Phase 3: comments

A comment often states what a later name or type can carry. Phase 2 settles those names and
types, so the comments go after it.

Comments in the crates, one task per crate. Each count covers whole-line comments and comments
after code, at the start of the slice. No crate holds a doctest or commented-out code. The counts
include 136 `///` lines on clap arguments and commands, which clap prints as `--help`. Those stay,
held to the prose rules.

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
`crates/face-detection/Cargo.toml` keep theirs, which states what would break, unless the
`burn` upgrade deletes the pins.

* [ ] cut the comment on `deadpool-redis` in the workspace `Cargo.toml` to what would break without its TLS features, dropping the `HACK:` label and the commentary, only after the `cot` upgrade
* [ ] replace the pointer comment on `deadpool-redis` in `crates/skeet-appraise/Cargo.toml` with what would break, or delete it, now that `src/available_feeds.rs` imports the crate

##### Phase 4: lints

`just clippy` denies warnings, so each lint joins `[workspace.lints]` in the same commit that
clears its warnings. The counts come from a run at the start of this phase's planning, over the
hand-written code. Phase 2 clears some of them first.

* [ ] add `allow_attributes` and `allow_attributes_without_reason` to `[workspace.lints.clippy]`, only after the `#[allow]` tasks in phase 2
* [ ] add `ambiguous_negative_literals`, `missing_debug_implementations`, `redundant_imports`, `redundant_lifetimes`, `trivial_numeric_casts` and `unused_lifetimes` to `[workspace.lints.rust]`, only after the `Debug` tasks, which clear 64 of its 65 warnings
* [ ] add the restriction lints that `M-STATIC-VERIFICATION` names to `[workspace.lints.clippy]`, except `too_long_first_doc_paragraph`, and clear `clone_on_ref_ptr` (31), `map_err_ignore` (11), `semicolon_outside_block` (6), `if_then_some_else_none` (5) and `renamed_function_params` (4)
* [ ] add `clippy::pedantic` to `[workspace.lints.clippy]`, allowing `must_use_candidate`, `missing_errors_doc`, `missing_panics_doc` and `doc_markdown`, and the five cast lints until the next task, and clear the other 82 pedantic warnings
* [ ] remove the allowance of `cast_possible_truncation`, `cast_precision_loss`, `cast_sign_loss`, `cast_possible_wrap` and `cast_lossless`, and clear their 116 warnings with `try_from`, a lossless `From`, or an `#[expect]` with a reason
* [ ] add the lint set this slice adopts to `.claude/shared/rules/rust.md`, in a commit of its own for `/claude-dev-push`, only after the lint tasks above

##### Phase 5: toolchain

The `rust` base image tag in `deploy/Dockerfile.cluster` and `deploy/Dockerfile.fly` equals the
toolchain `channel`, as `.claude/rules/docker.md` describes. The toolchain moves only once Docker
publishes a `rust:1.101-bookworm` image.

Toolchain. `rust-toolchain.toml` pins `1.94`, and the latest stable is `1.101.0`, released on
2026-12-22. The workspace edition, `2024`, is the latest that stable offers.

* [ ] raise the `channel` in `rust-toolchain.toml` and the `rust` base image tag in `deploy/Dockerfile.cluster` and `deploy/Dockerfile.fly` to `1.101`, and fix what the new compiler and Clippy report, only once `rust:1.101-bookworm` exists

#### Wrap-up

* [ ] run `just clippy`
* [ ] run `just test-no-docker`
* [ ] run `just test-doc-links`
* [ ] run `just mutants-on-diff-no-docker`, scoped to the core code the changes touched
