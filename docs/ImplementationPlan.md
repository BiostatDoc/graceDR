# graceDR: Implementation Plan

This plan turns `docs/Specification.md` into an R package named `graceDR`, a rewritten Journal
of Statistical Software (JSS) article, and two project documents. Each step under
**Build order** became one Jira card, written so Sonnet or Haiku could implement it
without seeing the planning conversation.

The plan is a living document. It records how the package is built, and it was brought into
line with the code released as version 0.1.0 on 2026-12-11. The specification says what the
product does and wins if the two disagree. The Stata version has its own design and plan:
`docs/superpowers/specs/2026-11-13-stata-addition-design.md` and
`docs/superpowers/plans/2026-11-13-stata-addition.md`.

The package is named `graceDR` because the name `grace` conflicts with an archived CRAN
package. The environment variable `GRACE_PASSPHRASE` and the class names that start with
`grace_` kept the older name.

## 0. Decisions and open questions

| Decision | Where |
|---|---|
| Package name `graceDR`, repository `BiostatDoc/graceDR` | Section 9 |
| Classes are plain S3 lists made by the main function (`grace_design()`), with checks in helper functions, not `new_*()` and `validate_*()` pairs | Section 1 |
| One `rng` list (`kind`, `state`) in the trial file instead of two fields | Section 3 |
| Records, codes, and audit rows carry an `event` number so replay knows which codes were unused at the time | Section 3 |
| Parallel simulation draws every trial's seed up front and passes `seed = NULL` to `furrr` | Section 3 |
| Minimization cuts continuous variables at terciles of 1000 draws from the generator | Section 3 |
| The root `make pre-pr` includes the Stata checks and fails without Stata | Section 5 |

Open questions not yet answered:

- The size vote has weight 1 while the balance weights add to 1, so one size vote can outweigh
  all balance votes. It is fixed on purpose and has not been compared with alternatives.
- Reviewer notes left open on merged pull requests have not been collected here. List them
  below when they are found.

## 1. Language and framework

- R 4.6 or higher (`Depends: R (>= 4.6.0)`).
- A standard R package that can go to CRAN, built with `devtools`, `usethis`, and
  `roxygen2` (Markdown roxygen on).
- Classes are S3 lists built by the main function (`grace_design()`, `create_trial()`,
  `simulate_trials()`), with validation in `check_*()` helpers that raise `cli` errors with a
  `grace_error_*` class.
- Runtime dependencies (`Imports`): `cli`, `rlang`, `tibble`, `dplyr`, `purrr`, `tidyr`,
  `ggplot2`, `sodium`, `askpass`, `withr`.
- Optional (`Suggests`): `testthat (>= 3.0.0)`, `vdiffr`, `furrr`, `future`, `knitr`,
  `rmarkdown`.
- Code style: native pipe `|>`, dplyr `.by =` grouping, `join_by()`, `purrr::map_*()`
  (never `sapply`), lines under 100 characters, no comments unless asked for.
- License: GPL-3 (`License: GPL (>= 3)` in `DESCRIPTION`, plus `LICENSE.md`).
- Package environment: `renv` locks the development environment (`renv.lock` is
  committed). Packages are installed with `pak`.
- The Stata 19 version lives in `stata/` and is built separately (see its design document).

## 2. Project layout

```
grace/
├── DESCRIPTION, NAMESPACE, LICENSE.md, README.md, NEWS.md, cran-comments.md
├── Makefile                      format, lint, test, check, pre-pr, cran-* targets
├── .lintr                        lintr config (line length 100)
├── .Rbuildignore                 keeps non-package files out of the build
├── .gitignore                    includes .env, .claude/worktrees/, renv/library/
├── renv.lock, renv/activate.R, .Rprofile
├── .github/workflows/            ci.yml (R), stata.yml (self-hosted), rhub.yaml (manual)
├── R/                            one subject per file (see below)
├── man/                          roxygen2 output; never edited by hand
├── tests/testthat.R
├── tests/testthat/               test-<R file name>.R for every file in R/
│   └── fixtures/                 small made-up designs, codes, and trial files
├── inst/extdata/example_codes.csv   example treatment codes shipped with the package
├── data-raw/                     scripts that build inst/extdata and data/
├── data/example_participants.rda    40 made-up participants for examples
├── vignettes/graceDR.Rmd         walkthrough of setup, randomize, status, simulate
├── docs/Specification.md         the living specification
├── docs/ImplementationPlan.md    this plan
├── docs/superpowers/             Stata design and plan
├── dev/                          CRAN release checks and RELEASE.md
├── stata/                        Stata 19 version (ado, help, data, cert, python)
├── SJarticle/                    Stata Journal article and replication package
├── JSSarticle/                   rewritten JSS manuscript (Quarto, jss format)
│   ├── article.qmd, references.bib
│   ├── run_simulations.R         produces results/*.rds read by the article
│   ├── results/
│   └── replication/              scripts that rebuild every table and figure
├── ProjectDescription.md
└── ProjectReport.md
```

`.Rbuildignore` lists `^docs$`, `^JSSarticle$`, `^SJarticle$`, `^stata$`, `^dev$`,
`^data-raw$`, `^Makefile$`, `^\.lintr$`, `^renv$`, `^renv\.lock$`, `^\.Rprofile$`,
`^\.github$`, `^\.claude$`, `^ProjectDescription\.md$`, `^ProjectReport\.md$`,
`^LICENSE\.md$`, `^cran-comments\.md$`, and the R project files.

### Files in `R/`

| File | Subject | Main functions |
|---|---|---|
| `graceDR-package.R` | package doc, imports | |
| `balance-vars.R` | balance-variable specs | `categorical_var()`, `continuous_var()` |
| `design.R` | trial design object | `grace_design()` |
| `checkpoints.R` | run-in size and targets | `runin_size()`, `arm_targets()`, `checkpoint_table()` |
| `rng.R` | isolated, replayable RNG | `new_trial_rng()`, `with_trial_rng()` |
| `crypto.R` | encryption, passphrase | `encrypt_object()`, `decrypt_object()`, `trial_passphrase()` |
| `trial-file.R` | read and write trial file | `create_trial()`, `read_trial()`, `write_trial()` |
| `values.R` | participant value cleaning | `clean_values()` |
| `codes.R` | treatment codes | `read_codes()`, `draw_code()`, `void_code()` |
| `data.R` | documentation of shipped data | `example_participants` |
| `audit.R` | append-only audit log | `new_audit()`, `append_audit()`, `audit_log()` |
| `state.R` | running counts and sums | `new_state()`, `update_state()`, `state_from_records()` |
| `votes.R` | MSB votes | `vote_categorical()`, `vote_continuous()`, `vote_size()`, `tally_votes()` |
| `tilt.R` | biased coin | `tilt_probs()` |
| `quota.R` | checkpoint-driven probabilities | `quota_probs()`, `bound_probs()` |
| `allocation-mmsb.R` | modified MSB rule | `mmsb_probs()` |
| `allocation-comparators.R` | comparison rules | `srs_probs()`, `block_probs()`, `minimization_probs()`, `msb_probs()` |
| `randomize.R` | live randomization | `randomize()` |
| `override.R` | overrides | `override_assignment()` |
| `replay.R` | audit replay | `replay_assignment()` |
| `smd.R` | standardized mean differences | `smd_by_var()` |
| `tables.R` | output tables | `group_size_table()`, `balance_table()` |
| `plots.R` | output plots | `imbalance_plot()`, `smd_plot()` |
| `filters.R` | status filters | `filter_records()` |
| `status.R` | status report | `trial_status()` |
| `generators.R` | synthetic participants | `design_generator()`, `example_design()`, `example_generator_iid()`, `example_generator_drift()` |
| `simulate.R` | simulation engine | `run_trial()`, `simulate_trials()` |
| `sim-metrics.R` | per-trial metrics | `trial_metrics()`, `correct_guess()`, `longest_forced_run()` |
| `sim-summary.R` | summaries | `summary.grace_sim()`, `print.grace_sim()` |
| `print.R` | print methods | `print.grace_design()`, `print.grace_assignment()`, `print.grace_status()` |

## 3. Data shapes and algorithm

### Design (`grace_design`)

```r
grace_design(
  n_total,
  balance_vars,
  arms = c("A", "B"),
  ratio = c(1, 1),
  weights = NULL,
  p_star = 0.30,
  xi = 0.65,
  runin_n = NULL,
  forced_at = NULL,
  size_bound = 3,
  runin_method = c("tilted", "rar")
)
```

- `balance_vars`: named list, for example
  `list(sex = categorical_var(c("male", "female")), age = continuous_var())`.
  Level names are lower-cased and trimmed.
- `weights`: positive numbers named like `balance_vars`. `NULL` means equal weights. Always
  rescaled to sum to 1.
- `ratio`: positive numbers, one per arm. Target proportions are `r = ratio / sum(ratio)`.
- `runin_n`: `NULL` means `runin_size(n_total, ratio)` (below). `0` turns the run-in off.
- `forced_at`: optional whole-number enrollment totals where proportions are forced.
- Constants (not arguments): size-vote limit 1, size-vote weight 1, base probability from
  the next checkpoint ("remaining").
- Validation errors: duplicate or missing names, `n_total < runin_n`, `forced_at`
  outside `1..n_total`, `xi` not in (0.5, 1), `p_star` not in (0, 1), weights ≤ 0.

### Run-in size and checkpoint quotas

- `runin_size(n_total, ratio)`: `n1 <- max(10, ceiling(0.10 * n_total))`. If every ratio
  is a whole number, round `n1` up to the next multiple of `sum(ratio)`. Cap at
  `n_total`. Examples with `ratio = c(1, 1)`: N = 60 gives 10, N = 200 gives 20,
  N = 1000 gives 100. With `ratio = c(2, 1)`: N = 60 gives 12.
- `arm_targets(n, r)`: whole-number counts that add up to `n`, using largest-remainder
  rounding of `n * r` (ties go to the earlier arm).
- `checkpoint_table(design)`: tibble with `n`, `type` (`"run-in"`, `"forced"`,
  `"final"`), and a list column `target` (from `arm_targets()`). The final checkpoint
  `n_total` is always present.

### Trial file (encrypted `.rds`)

The decrypted object, class `grace_trial`:

```r
list(
  format_version = 1L,
  package_version = <chr>,
  design = <grace_design>,
  seed = <integer>,
  rng = list(
    kind = c("Mersenne-Twister", "Inversion", "Rejection"),
    state = <integer vector>
  ),
  records = <tibble>,
  codes = <tibble or NULL>,
  audit = <tibble>
)
```

- `records`: `seq` (int), `id` (chr), one column per balance variable, `arm` (chr),
  `code` (chr or NA), `probs` (list of named numerics), `phase` (chr), `rng_state`
  (list: the state in force before this draw), `event` (int), `time` (POSIXct UTC).
- `codes`: `code` (chr), `arm` (chr), `status` (`"unused"`, `"used"`, `"voided"`),
  `id` (chr or NA), `drawn_event` (int or NA).
- `audit`: `event` (int), `time`, `action` (`"create"`, `"randomize"`, `"override"`), `id`,
  `old`, `new`, `reason`. `old` and `new` are text such as `arm=A; code=90001`.
- `event` numbers every audit row. A record or a drawn code keeps the event of the draw, so
  replay can rebuild which codes were still unused.
- On disk: `saveRDS(list(format = "grace-enc-1", salt, nonce, ciphertext))`. The key is
  `sodium::scrypt(charToRaw(passphrase), salt, size = 32)`. The ciphertext is
  `sodium::data_encrypt(serialize(trial, NULL), key, nonce)`.
- `write_trial()` writes to `<path>.tmp`, copies the current file to `<path>.bak`, then
  renames `.tmp` to `<path>`.

### RNG isolation (`with_trial_rng(rng, code)`)

Save the global `.Random.seed` (or note that it is missing). Set the generator kinds from
`rng$kind` and install `rng$state`. Evaluate `code`. Return the value and the new `rng`.
Restore the user's kinds and seed (or remove `.Random.seed` if there wasn't one), using
`withr::defer()`. `create_trial()` sets the first state with `set.seed(seed)` through
`new_trial_rng()`, which uses the same wrapper.

### Modified MSB probabilities (`mmsb_probs(state, x, design)`)

Inputs: running counts `n_a` for each arm, the next participant's values `x`, and
`i = sum(n_a) + 1`. Returns `list(probs = <named numeric adding to 1>, phase = <chr>)`.

1. **Quota.** `c` is the next checkpoint at or after `i`, `t_a = arm_targets(c, r)`, and
   `R = c - (i - 1)` slots remain. The base is `b_a = max(t_a - n_a, 0) / R`. These add up
   to 1 because the targets add up to `c`. If only one arm is short, its base is 1 and the
   assignment is forced (phase `"runin"` inside the run-in, otherwise `"quota"`).
2. **Run-in** (`i <= runin_n`): with `runin_method = "rar"` return `b` (phase
   `"runin"`). With `"tilted"`, tilt `b` toward the vote winner (step 5), unless step 1
   forced the assignment.
3. **Bound** (after the run-in): `D_a = n_a - r_a * (i - 1)`. If any arm has
   `D_a <= -size_bound`, only those arms can be chosen, in proportion to `-D_a` (phase
   `"bound"`). Otherwise arms with `D_a >= size_bound` get 0 and the rest are rescaled
   (phase `"bound"`) when that removes an arm that had positive probability. Otherwise the
   base `b` is kept. A small tolerance (1e-9) guards the comparisons.
4. **Votes.** Skip variables whose value is missing, and warn once per call with
   `cli::cli_warn()`.
   - Categorical: build the level × arm table, keeping levels with any count. With at
     least 2 levels and every arm > 0, run a Pearson chi-square test. If p < `p_star`,
     vote for the arm with the lowest proportion `O[level, a] / n_a`. A tie for lowest
     means no vote.
   - Continuous: needs at least 2 per arm. Use Welch's t-test for 2 arms and
     `oneway.test(var.equal = FALSE)` for more. If p < `p_star`: when x > the largest arm
     mean, vote for the arm with the smallest mean; when x < the smallest arm mean, vote
     for the arm with the largest mean; otherwise no vote.
   - Size vote (after the run-in only): the arm with the most negative `D_a` gets a vote
     of weight 1 when `D_a <= -1`.
   - Tally: `score_a = sum(weight of each vote for a)`, with each variable's weight and a
     weight of 1 for the size vote. The winner is the single arm with the highest score. No
     votes or a tie for highest means no winner. Because the variable weights add up to 1,
     one size vote can outweigh all balance votes (see section 0).
5. **Tilt** (`tilt_probs(b, winner, xi)`): if there is no winner, or `b[winner]` is 0 or
   1, return `b`. Otherwise
   `o = b_w / (1 - b_w) * xi / (1 - xi)`, `p_w = o / (1 + o)`, and every other arm gets
   `b_a * (1 - p_w) / (1 - b_w)`. Phase is `"msb-biased"` or `"msb-random"`.
6. **Draw:** `names(probs)[sample.int(length(probs), 1, prob = probs)]` inside
   `with_trial_rng()`. With treatment codes, the same call then draws one unused code for
   the arm with `sample.int()`, so one stored state reproduces the arm and the code.

With 2 arms, `forced_at = NULL`, and `runin_n = 0`, steps 4 and 5 must give the same
probabilities as `msb_probs()` (the prototype's `rule_msb`) at every step.

### Comparators

- `srs_probs()`: `r`.
- `block_probs()`: permuted blocks of size `2 * sum(ratio)` (whole-number ratios only).
- `minimization_probs()`: Pocock–Simon with range imbalance, weights from the design,
  continuous variables split at the terciles of 1000 draws from the generator (computed
  once per simulation from the seed), and probability 0.8 for the arm that minimizes
  imbalance (ties spread equally, and the other arms share 0.2 in proportion to `r`).
- `msb_probs()`: unmodified MSB, which is steps 4 and 5 with base `r`, no size vote, no
  quotas, and no bound.

### Live functions (exported)

```r
create_trial(path, design, seed, codes = NULL, passphrase = trial_passphrase())
randomize(path, id, values, passphrase = trial_passphrase())
trial_status(
  path,
  passphrase = trial_passphrase(),
  from = NULL,
  to = NULL,
  checkpoint = NULL,
  vars = NULL
)
override_assignment(path, id, arm, reason, passphrase = trial_passphrase())
replay_assignment(path, id, passphrase = trial_passphrase())
audit_log(path, passphrase = trial_passphrase())
read_codes(file, arms)
```

- `randomize()` returns `grace_assignment`: `id`, `arm`, `code`, `probs`, `phase`,
  `n_randomized`, and a `status` field holding a `grace_status`. Printing it shows the id,
  arm, code, phase, and the group size table. A missing balance value warns with class
  `grace_warning_missing` and the participant is still randomized.
- `grace_status`: `n_randomized`, `group_sizes` (tibble), `balance` (tibble), `smd` (tibble),
  `imbalance_plot` (ggplot), `smd_plot` (ggplot), and `filters`.
- Errors: `create_trial()` when `path` exists. `randomize()` on a duplicate `id`, unknown
  level, extra or missing variable names in `values`, enrollment full, or no unused codes
  for the drawn arm. `override_assignment()` on an unknown `id`, the same arm, or an empty
  `reason`. `trial_status()` when filters conflict (`checkpoint` with `from`/`to`) or name
  an unknown checkpoint or variable.
- Override with codes: mark the old code `"voided"` (never reused), draw a new unused code
  for the new arm from the trial's stream, and log both values in the audit row.
- `replay_assignment()` returns one row: `id`, `arm`, `arm_replayed`, `code`,
  `code_replayed`, `match`. For an overridden participant it compares with the original
  assignment, which it reads from the `old` field of the override row.
- `read_codes()`: CSV with columns `code` and `arm`. Error on a missing column, an empty
  code, duplicate codes, or an arm not in `arms`. The result adds `status` (`"unused"`),
  `id`, and `drawn_event`.
- `example_design(n_total = 200)` (exported) returns the design used by the examples and the
  example generators.

### Tables and plots

- `group_size_table()`: `arm`, `n`, `pct`, `target_next` (target at the next checkpoint),
  `target_final`.
- `balance_table()`: one row per variable × level (categorical) or per variable
  (continuous). Columns per arm hold `n (pct)` or `mean (sd)`, plus `missing` (count of
  missing values) and `smd`, the largest absolute pairwise SMD between arms.
- SMD: binary `(p1 - p2) / sqrt((p1(1 - p1) + p2(1 - p2)) / 2)`; continuous
  `(m1 - m2) / sqrt((s1^2 + s2^2) / 2)`; categorical takes the largest SMD over its
  levels. Zero denominators give 0.
- `imbalance_plot()`: x = enrollment order, y = `n_a - r_a * n`, one line per arm,
  vertical dashed lines at checkpoints.
- `smd_plot()`: one dot per variable at its absolute SMD, with a dashed line at 0.1.

### Simulation

```r
design_generator(design, probs = NULL, mean_sd = NULL, drift_to = NULL)
simulate_trials(
  design,
  methods = c("mmsb", "srs", "blocks", "minimization", "msb"),
  n_sims = 1000,
  generator = design_generator(design),
  seed,
  parallel = FALSE
)
```

- A generator is `function(n)` that returns a tibble with one column per balance
  variable. `drift_to` gives end-of-enrollment probabilities (or means), reached by
  linear interpolation.
- `run_trial()` updates state step by step (no rebuilding from history) so that N = 5,000
  stays fast.
- Each trial's seed is drawn up front from `seed`, and `withr::with_seed()` runs the trial,
  so results do not depend on the number of workers. `parallel = TRUE` uses
  `furrr::future_map(.options = furrr_options(seed = NULL))`; the user sets
  `future::plan()`.
- Every method sees the same participant streams (common random numbers).
- `grace_sim`: long tibble with `sim`, `method`, `point`, `metric`, `value`, and attributes
  `design`, `seed`, `n_sims`, and `methods`. `point` is `"run-in"`, `"n=<total>"` for each
  forced total, `"end"`, or `"all"`.
- Metrics per trial: `smd_max` and `smd_<variable>` and `size_dev_<arm>` (`|n_a - target_a|`)
  at the run-in, at each forced total, and at the end; at `"all"`: `pct_deterministic` (any
  prob of 1), `longest_forced_run`, and `correct_guess` in percent (the guesser picks the arm
  with the most negative `D_a`, splitting ties).
- `summary.grace_sim()`: per method × point × metric the mean, sd, q95, q99, and max.

## 4. Formatter, linter, and test framework

- Formatter: `styler` (`styler::style_pkg()`), tidyverse style.
- Linter: `lintr`. `.lintr` uses
  `linters_with_defaults(line_length_linter(100), object_name_linter("snake_case"))`
  and excludes `JSSarticle/`, `data-raw/`, and `renv/`.
- Tests: `testthat` 3rd edition. Every file in `R/` gets a matching
  `tests/testthat/test-<name>.R`. Plot tests use `vdiffr::expect_doppelganger()`. Use
  table-driven tests (a tibble of cases plus `purrr::pwalk()`) where one function has
  several cases.
- Coverage goal: at least 80% (`covr::package_coverage()`), checked locally.

## 5. Makefile targets

Requires `make` from Rtools 4.6 on Windows.

```make
.PHONY: format lint test check stata-pre-pr pre-pr \
	cran-local cran-win-devel cran-rhub cran-preflight

format:
	Rscript -e "styler::style_pkg()"

lint:
	Rscript -e "pkgload::load_all(quiet = TRUE); \
		l <- lintr::lint_package(); \
		print(l); \
		quit(status = length(l) > 0)"

test:
	Rscript -e "devtools::test(stop_on_failure = TRUE)"

check:
	Rscript -e "devtools::check(error_on = 'warning', args = '--no-manual')"

stata-pre-pr:
	$(MAKE) -C stata pre-pr

pre-pr: format lint test stata-pre-pr
```

The real `Makefile` starts with a block that runs only under MINGW or MSYS and sets
`LOCALAPPDATA`, `TEMP`, `TMP`, and `PROCESSOR_ARCHITECTURE` (see `docs/windows-make.md`). The
`cran-*` targets run the scripts in `dev/` for the CRAN submission. The root `pre-pr` runs
the Stata checks last and fails on a machine without Stata, because a check that silently
skipped would weaken `pre-pr`.

## 6. GitHub workflows

`.github/workflows/ci.yml` runs on `pull_request` (all branches) and `push` to
`main`. It uses `r-lib/actions/setup-r@v2` (R `release`) and
`r-lib/actions/setup-r-dependencies@v2`, which installs from `DESCRIPTION`.

| Job | Runs on | Steps |
|---|---|---|
| `lint` | ubuntu-latest | `styler::style_pkg()` then `git diff --exit-code`; then `make lint` |
| `test` | ubuntu-latest | `make test` |
| `check` | ubuntu-latest, windows-latest | `R CMD check --as-cran --no-manual`; fails on warnings |

`.github/workflows/stata.yml` runs `stata-lint` (`make -C stata lint`) and `stata-test`
(`make -C stata test`) on a self-hosted Windows runner, on every `push` to `main` and on pull
requests whose head is in this repository (never forks). `.github/workflows/rhub.yaml` is
R-hub's manual workflow, used before the CRAN submission.

After this workflow has run once on a PR, add `lint` and `test` as required status checks
in the "Protect main" ruleset.

## 7. Data access

- The package never connects to a trial database. The statistician copies the id and
  treatment code into REDCap or another system by hand.
- All trial data lives in one encrypted `.rds` file whose path the statistician chooses,
  plus `<path>.bak`.
- Passphrase: `trial_passphrase()` reads `GRACE_PASSPHRASE` from the environment. If it
  isn't set and the session is interactive, it prompts with `askpass::askpass()`.
  Otherwise it errors. The statistician may put `GRACE_PASSPHRASE` in a `.env` or
  `.Renviron` file outside the repo. Both are in `.gitignore`. The passphrase is never
  saved in the trial file, printed, or logged.
- A wrong passphrase gives a clear error ("could not decrypt; wrong passphrase or damaged
  file") and never a partial object.

## 8. Test data

All made up and small:

- `tests/testthat/helper-designs.R`: `small_design_2arm()` builds a 2-arm design with N = 20,
  `sex` (male/female), `race` (white/black/other), and `age` (continuous).
  `small_design_3arm()` is the 3-arm version with N = 24. Other `helper-*.R` files build
  trials, records, and parallel settings.
- `tests/testthat/fixtures/codes_small.csv`: 30 codes, 15 for each of arms A and B.
  Codes are 5-digit strings starting at `"90001"`.
- `inst/extdata/example_codes.csv`: 200 made-up codes for a 2-arm example, built by
  `data-raw/example_codes.R` with `set.seed(20260611)`.
- `data/example_participants.rda`: 40 made-up participants (`id` `"P001"` to `"P040"`,
  `sex`, `race`, `age`), built by `data-raw/example_participants.R`.
- Tests set `GRACE_PASSPHRASE` with `withr::local_envvar()` and write trial files under
  `withr::local_tempdir()`.

## 9. Deployment

- The package runs on the unblinded statistician's computer. There is no server.
- Install: `install.packages("graceDR")` from CRAN, or `pak::pak("BiostatDoc/graceDR")` for the
  development version.
- Releases: bump the version in `DESCRIPTION`, update `NEWS.md`, merge through a PR, then
  tag `vX.Y.Z` and create a GitHub release with `gh release create`.
- Statisticians update with `pak::pak("BiostatDoc/graceDR@vX.Y.Z")`. Pin a version for the
  life of a trial. The version is recorded in the trial file as `package_version` at
  `create_trial()`.
- CRAN: version 0.1.0 was released under the name `graceDR`. The steps are in
  `dev/RELEASE.md` and the `cran-*` Makefile targets: local check, Windows development
  check, R-hub, and a preflight script, then `devtools::submit_cran()`. The name `grace`
  was not usable because of an archived CRAN package of that name.

## 10. Build order

Each item was one Jira card and one PR. Cards depend on the cards before them unless noted.
Item *n* is card GRACE-(*n* + 6). All items are done and merged. The pull request numbers
are in `ProjectDescription.md`.

### Setup and CI (done)

1. **Package skeleton, Makefile, and CI.** Run `usethis::create_package()` in the repo,
   add `DESCRIPTION` (GPL-3, R ≥ 4.6, authors Grace Huiyi Ma and James W. Hardin as
   `cre`), `.lintr`, `Makefile`, `.Rbuildignore`, `renv`, `ci.yml`, and a placeholder
   `R/graceDR-package.R` with one test so CI has something to run. Remove `docs/` from
   `.gitignore` so this plan can be committed.
2. **Add the required status checks** `lint` and `test` to the ruleset (not a code card;
   done with `gh api` after card 1's CI has run).

### Data loading (done)

3. **Balance variables, design, and checkpoints:** `balance-vars.R`, `design.R`,
   `checkpoints.R`.
4. **RNG isolation and encryption:** `rng.R`, `crypto.R`.
5. **Trial file, audit log, and treatment codes:** `trial-file.R`, `audit.R`, `codes.R`,
   `create_trial()`, `read_codes()`, and the example code data.

### Calculations (done)

6. **Running state:** `state.R`.
7. **Votes and tilt:** `votes.R`, `tilt.R`, including the two-arm MSB reduction test.
8. **Quotas, bound, and modified MSB:** `quota.R`, `allocation-mmsb.R`.
9. **Live randomization and replay:** `randomize.R`, `replay.R`.
10. **Overrides:** `override.R`.
11. **Comparators:** `allocation-comparators.R` (can run alongside 9 and 10).

### Screens (done)

12. **Tables and SMD:** `smd.R`, `tables.R`.
13. **Plots:** `plots.R`.
14. **Status report and filters:** `filters.R`, `status.R`, `print.R`.

### Simulation (done)

15. **Generators:** `generators.R`.
16. **Simulation engine and metrics:** `simulate.R`, `sim-metrics.R`.
17. **Simulation summary and parallel runs:** `sim-summary.R`.

### Documentation and release (done)

18. **Example data, vignette, and README:** `data-raw/`, `data/`, `vignettes/graceDR.Rmd`.
19. **JSS article:** `JSSarticle/` rewritten from the new package (keep the old draft's
    motivation and literature review), with `run_simulations.R` producing every number.
20. **Project documents:** `ProjectDescription.md` and `ProjectReport.md`.
21. **CRAN readiness:** `R CMD check --as-cran` clean on Windows and Linux, then version
    0.1.0.

## 11. Key tests (acceptance criteria)

- `test-checkpoints.R`: `runin_size()` gives 10, 20, 100 for N = 60, 200, 1000 with
  `c(1, 1)` and 12 for N = 60 with `c(2, 1)`. `arm_targets()` always adds up to `n`.
- `test-allocation-mmsb.R`: over 200 simulated trials, counts at the run-in, at each
  `forced_at` value, and at N exactly equal `arm_targets()` for 2 and 3 arms. Probabilities
  always add up to 1. The two-arm reduction matches `msb_probs()` at every step.
- `test-rng.R`: the global `.Random.seed` is unchanged after `randomize()`, including when
  it didn't exist before.
- `test-replay.R`: `replay_assignment()` reproduces the arm and code of every record.
- `test-crypto.R`: encrypting then decrypting gives the same object; a wrong passphrase
  errors.
- `test-trial-file.R`: `<path>.bak` holds the previous version after each write.
- `test-codes.R`: running out of codes errors; duplicate codes error; codes are never
  reused, including voided ones.
- `test-randomize.R`: duplicate id errors; a missing value warns and still randomizes;
  an unknown level errors.
- `test-override.R`: the audit log gains one row with the reason; an empty reason errors.
- `test-status.R`: each filter returns the expected subset; conflicting filters error.
- `test-plots.R`: vdiffr snapshots for both plots.
- `test-simulate.R`: the same `seed` gives identical results with `parallel = FALSE` and
  `parallel = TRUE`; `summary()` has one row per method × point × metric.

The Stata version has no `testthat` tests. Its certification do-files in `stata/cert/` play
the same role (see the Stata design document).
