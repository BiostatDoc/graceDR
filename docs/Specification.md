# graceDR: specification

This is the living specification of graceDR. It says what the product does and why, never how
the code is organized (`docs/ImplementationPlan.md` and the source in `R/` and `stata/` cover
that). It was rebuilt on 2026-12-11 from the earliest specification (`old-grace/Specification.md`
and `old-grace/StataAddition.md`), the implementation plan, the Stata design document
(`docs/superpowers/specs/2026-11-13-stata-addition-design.md`), and the code as released in
graceDR 0.1.0. Where the code and an older document disagree, the code wins and the difference
is recorded in section 17.

## 0. How to keep this document current

- Every pull request that changes what the product does updates this file in the same pull
  request. A change to a default, a formula, an error message, a file format, or a command
  option is a change to the specification.
- Decisions go in the decision log (section 17) with a date and who made them. Judgment calls
  by the assistant are marked **(my call)** until James Hardin confirms them.
- Anything that is true of the code but was never decided on purpose goes in section 18
  (known limitations), so it is reviewed and not forgotten.
- Worked examples in sections 7 to 12 are test cases. If an example here changes, the test
  that checks it changes too.

## 1. Intent

graceDR randomizes clinical trial participants one at a time into two or more treatment arms.
It keeps the arms the right size and balanced on the participants' characteristics. The method
is a modification of minimal sufficient balance (MSB; Zhao, Hill, and Palesch 2015) with
weighted balance variables, an exact-allocation run-in, and forced allocation at chosen
enrollment totals. The trial lives in an encrypted file with an append-only audit log, every
past assignment can be replayed, and the package simulates operating characteristics against
four comparison methods.

One unblinded statistician runs the software from one computer. The statistician copies each
participant id and treatment code into the trial database (likely REDCap) by hand.

The product exists in two forms that follow the same method and workflow:

- **graceDR for R** (CRAN, version 0.1.0): the reference implementation.
- **gracedr for Stata 19**: the same workflow in a Stata idiom, in the `stata/` folder.

Success means:

- A statistician can define a design, randomize participants one at a time, view balance,
  override an assignment with a recorded reason, audit and replay any past draw, and simulate
  the design, all without touching the saved trial by hand.
- Group sizes are exactly on target at the run-in, at every forced total, and at the final
  total, in every trial.
- Anyone can rebuild the package, its tests, and both manuscripts from this repository.

## 2. Goals, non-goals, and anti-goals

### Goals

- Support any number of arms `k >= 2`, with unequal allocation ratios.
- Reduce to the original two-arm MSB when the modifications are switched off.
- Make every assignment reproducible from the stored seed and random-number state.
- Keep the saved trial encrypted and never write the passphrase anywhere.
- Make it easy to rerun the comparison of the modified method against the other methods,
  because whether the modifications improve performance was an open research question.
- Ship a Journal of Statistical Software (JSS) article and a Stata Journal article, each with
  a replication package, written by Grace Huiyi Ma (first author) and James W. Hardin
  (corresponding author).

### Non-goals

- No connection to the trial database.
- No simultaneous users and no file locking.
- No blinded exports or reports.
- No graphical user interface.
- No matching of results between R and Stata. They use different random number generators.
  Each language only has to reproduce its own results on other machines.
- No Stata before version 19, and no Mac or Linux testing of the Stata code.

### Anti-goals (failure even if the code runs)

- A plain-text copy of the trial, or of a dataset the user asked to encrypt, left on disk.
- The passphrase in a file, a log, a command line, or the repository.
- The user's own random-number stream changed by a randomization, a replay, or a simulation.
- A treatment code given to two participants, or reused after an override.
- A change to the trial that is not in the audit log.
- Real patient, financial, or company data anywhere in the public repository.
- The Stata command doing something different from the R function that the user did not ask
  for (for example a different rule for forcing assignments).

## 3. Constraints

- Everything is built and run on James Hardin's Windows machine. His home directory is
  `C:\Users\James`, written `~` below. Paths in documents use `/`.
- The product is in `~/code/grace`. The repository is `BiostatDoc/graceDR` on GitHub, public.
  The R package name is `graceDR`. The earliest drafts and the proof of concept are in
  `~/code/old-grace` and are never copied into the repository.
- R 4.6 or higher. Stata 19 (StataMP at `C:\Program Files\StataNow19`) for the Stata part.
- License: GPL-3, declared as `GPL (>= 3)` in `DESCRIPTION`, with `LICENSE.md`.
- Development rules (from `~/.claude/CLAUDE.md`): no commits to `main`; each change in a git
  worktree under `.claude/worktrees/` on its own branch; every change through a pull request
  titled `[ABC-123] Card Title`; merge the latest `main` before pushing; `make pre-pr` passes
  before every push; no code comments unless asked; lines under 100 characters; one subject
  per file; no hardcoded secrets; only small made-up data.
- Tools: `renv` for the R environment, `pak` for installing packages, `styler` and `lintr`,
  `testthat` (3rd edition) with `vdiffr` for plot snapshots, `stata_linter` and certification
  do-files for Stata.
- `Makefile` targets: `format`, `lint`, `test`, `check`, and `pre-pr` (format, lint, test,
  then the Stata checks). The Stata checks need a licensed Stata, so the root `pre-pr` fails
  on a machine without Stata on purpose (a skipped check would weaken it).
- Repository settings: squash merging only, automatic deletion of merged branches, all
  GitHub Actions allowed, and a "Protect main" ruleset (active, default branch, no deletion,
  no force pushes, pull request required with 0 approvals, status checks required).
- Continuous integration on every pull request and every change to `main`: `lint`, `test`,
  and `check` (Ubuntu and Windows) on hosted runners; `stata-lint` and `stata-test` on a
  self-hosted Windows runner, only for pull requests from this repository (never forks).
- Work is organized in Jira (space `GRACE`) as epics and cards, each written so Sonnet or
  Haiku can implement it alone. Opus is used for specification, planning, and card writing.

## 4. Users

| Person | What they do | What they see |
|---|---|---|
| Unblinded statistician | Defines the design, randomizes each participant, overrides, audits, replays, simulates | Everything |
| Blinded staff | Nothing in this software | Nothing from it |

The statistician supplies each participant id (any non-empty string, unique) and the balance
variable values. The statistician decides when to override an assignment and must give a
reason. Users never edit the saved trial by hand.

Access control is the passphrase of the encrypted trial file and nothing else.

## 5. Notation

- `k`: number of arms. `a`: an arm. `N`: planned total enrollment (`n_total`).
- `ratio`: positive allocation ratio, one value per arm. `r_a = ratio_a / sum(ratio)`.
- `i`: the position of the participant about to be randomized (`i = n + 1`, where `n` is the
  number already randomized).
- `n_a`: count already in arm `a`. `D_a = n_a - r_a * n`: the arm's deviation from its
  target share (positive means ahead of target).
- A **checkpoint** is an enrollment total at which the arms must hold exact target counts.
  Types are `run-in`, `forced`, and `final`.
- A **balance variable** is a categorical or continuous participant characteristic over which
  balance is wanted.
- A **vote** is a balance variable's recommendation of one arm for the next participant.
- `p*` (`p_star`): significance threshold for a variable to vote. `xi`: the biased-coin
  probability.

## 6. The design

`grace_design()` defines a trial. Every argument has a validation rule, and a violation stops
with an error of class `grace_error_design`.

| Argument | Meaning | Default | Rule |
|---|---|---|---|
| `n_total` | Planned total enrollment | none | Whole number, at least 2 |
| `balance_vars` | Named list of `categorical_var(levels)` or `continuous_var()` | none | Non-empty, unique non-empty names |
| `arms` | Arm labels | `c("A", "B")` | At least 2, unique |
| `ratio` | Allocation ratio, one per arm | `c(1, 1)` | Positive, one per arm |
| `weights` | Importance of each variable, named like `balance_vars` | equal | Positive; rescaled to sum to 1 |
| `p_star` | Vote threshold | 0.30 | In (0, 1) |
| `xi` | Biased coin probability | 0.65 | In (0.5, 1) |
| `runin_n` | Run-in size | `runin_size()` | Whole number, 0 to `n_total`; 0 turns the run-in off |
| `forced_at` | Totals at which proportions are forced | none | Whole numbers in 1 to `n_total` |
| `size_bound` | Size bound after the run-in | 3 | Whole number, at least 1 |
| `runin_method` | `"tilted"` or `"rar"` | `"tilted"` | One of the two |

Details:

- A categorical variable needs at least two distinct levels. Levels are trimmed and
  lower-cased, and participant values are cleaned the same way before they are matched.
- Weights may be supplied as percentages or as any positive numbers. They are always rescaled
  to sum to 1.
- Defaults `p_star = 0.30` and `xi = 0.65` follow the original MSB algorithm. The user can
  change `xi` ("the value of the biased coin can be set through an option").
- Three constants are fixed and not arguments, and the article explains them: the size vote
  has limit 1 and weight 1, and the base probability comes from the next checkpoint
  (`phase2_base = "remaining"`).
- `example_design(n_total = 200)` returns a design with `sex` (male, female), `race` (white,
  black, other), and `age` (continuous), two arms, ratio 1:1, for examples and tests.

### Run-in size

`runin_size(n_total, ratio)` is `max(10, ceiling(0.10 * n_total))`. When every ratio value is
a whole number, it is rounded up to the next multiple of `sum(ratio)`. The result never
exceeds `n_total`.

Worked examples (tests in `test-checkpoints.R`):

| `n_total` | `ratio` | Run-in |
|---|---|---|
| 60 | 1, 1 | 10 |
| 200 | 1, 1 | 20 |
| 1000 | 1, 1 | 100 |
| 60 | 2, 1 | 12 (10 rounded up to a multiple of 3) |

### Arm targets and checkpoints

`arm_targets(n, r)` splits `n` into whole numbers that sum to `n` by largest-remainder
rounding of `n * r`. A tie goes to the earlier arm.

- `arm_targets(7, c(A = 0.5, B = 0.5))` is A = 4, B = 3.
- `arm_targets(10, c(A = 0.5, B = 0.25, C = 0.25))` is A = 5, B = 3, C = 2.

The design stores a checkpoint table with columns `n`, `type`, and `target`. It holds the
run-in total (when above 0), every forced total, and always `n_total` as `final`. If two
checkpoints share a total, `final` wins over `run-in`, which wins over `forced`.

For `n_total = 100`, run-in 10, and no forced totals the table is: 10 (run-in), 100 (final).

## 7. The allocation algorithm (modified MSB)

Inputs: counts and running sums for the participants already randomized, the next
participant's values `x`, and the design. Output: a probability for each arm and a phase
label. The arm is then drawn with those probabilities (section 9).

### Step 1: quota (the base probabilities)

Let `c` be the first checkpoint total at or after `i`, `t_a` the target counts at `c`, and
`R = c - (i - 1)` the number of places left before `c`. The base probability is

`b_a = max(t_a - n_a, 0) / R`.

These sum to 1 because the targets sum to `c`. If one arm has `b_a = 1`, the assignment is
forced and the phase is `runin` (when `i` is within the run-in) or `quota`. Nothing else is
computed.

Example: `N = 20`, two arms 1:1, run-in 10. After 3 participants with `n = (A 2, B 1)`, the
next is `i = 4`, `c = 10`, `t = (5, 5)`, `R = 10 - 3 = 7`, so `b = (3/7, 4/7)`.

Example (forced): `N = 20`, `n = (A 5, B 3)`, `i = 9`, `R = 2`. Then `b = (0, 1)`, so B is
certain.

### Step 2: run-in

While `i <= runin_n`:

- `runin_method = "rar"` returns `b` with phase `runin`.
- `runin_method = "tilted"` takes the balance votes (step 4, balance variables only, no size
  vote), tilts `b` toward the winner (step 5), and returns phase `runin`.

The run-in therefore always lands on the exact target counts at `runin_n`, whichever method
is used.

### Step 3: size bound (after the run-in)

`D_a = n_a - r_a * n`. Let `s` be `size_bound`.

- If any arm has `D_a <= -s`, only those arms can be chosen, with probability proportional to
  `-D_a`. Phase `bound`.
- Otherwise, arms with `D_a >= s` get probability 0 and the rest are rescaled (phase
  `bound`), when this removes at least one arm that had positive probability.
- Otherwise `b` is kept.

Example: `N = 100`, two arms 1:1, after 10 participants `n = (A 8, B 2)`, so `D = (3, -3)`.
With `s = 3`, B has `D <= -3`, so B is chosen with probability 1.

### Step 4: votes

Each balance variable votes for at most one arm. A variable with a missing value for this
participant does not vote, and a warning is raised once per call.

**Categorical.** Build the level-by-arm table of counts and drop levels with no
participants. A vote needs at least 2 remaining levels, a non-zero count in every arm, and the
participant's level present in the table. Run Pearson's chi-square test of independence on
the table. If the p-value is below `p_star`, the variable votes for the arm with the lowest
share `count[level, arm] / count[arm]` at the participant's level. A tie for lowest means no
vote.

**Continuous.** A vote needs at least 2 participants with a value in every arm and a positive
sample variance in every arm. Test the arm means with Welch's t-test for two arms
(Welch 1947) or Welch's heteroscedastic one-way ANOVA for more than two arms (Welch 1951). If
the p-value is below `p_star`: when `x` is above the largest arm mean, vote for the arm with
the smallest mean; when `x` is below the smallest arm mean, vote for the arm with the largest
mean; otherwise no vote. A tie for the extreme mean means no vote.

**Size vote** (after the run-in only). If some arm has `D_a <= -1`, the arm with the most
negative `D_a` gets a vote of weight 1. A tie for most negative means no vote.

**Tally.** Each vote carries its variable's weight (the size vote carries 1). `score_a` is the
sum of the weights of the votes for arm `a`. The winner is the single arm with the highest
score. No votes, or a tie for highest, means no winner.

### Step 5: the biased coin (tilt)

If there is no winner, or the winner's base probability is 0 or 1, the probabilities stay
`b`. Otherwise, with winner `w`:

`odds = b_w / (1 - b_w) * xi / (1 - xi)`, `p_w = odds / (1 + odds)`,
and every other arm gets `b_a * (1 - p_w) / (1 - b_w)`.

The phase is `msb-biased` with a winner and `msb-random` without one.

Examples with `xi = 0.65`:

- `b = (A 0.5, B 0.5)`, winner A: `odds = 1 * 0.65/0.35 = 1.857`, `p_A = 0.65`, `p_B = 0.35`.
- `b = (A 0.5, B 0.25, C 0.25)`, winner A: `p_A = 0.65`, B and C each
  `0.25 * 0.35 / 0.5 = 0.175`.

### Reduction to the original MSB

With two arms, `forced_at` empty, and `runin_n = 0`, steps 4 and 5 give the probabilities of
the unmodified algorithm (`msb_probs()`) at every step. This is a required test
(`test-allocation-mmsb.R`).

### Phase labels

`runin`, `quota`, `bound`, `msb-biased`, `msb-random` for the modified method. The comparators
use `srs`, `blocks`, `minimization`, and `msb`.

### Deterministic assignments

Probabilities of exactly 0 or 1 near checkpoints and at the size bound are expected: they are
what keeps the prescribed proportions. They are counted as "deterministic" in the simulation
metrics (section 12).

## 8. The live functions (R)

All take the trial file `path` and `passphrase = trial_passphrase()`. All errors have a
class that starts with `grace_error_`.

| Function | What it does |
|---|---|
| `create_trial(path, design, seed, codes = NULL, passphrase)` | Creates the encrypted trial file. Stops if `path` exists, if `seed` is not a single whole number, or if `design` is not a design. `codes` is a path to a codes file or a tibble from `read_codes()`. Returns `path` invisibly. |
| `randomize(path, id, values, passphrase)` | Assigns the next participant, saves it, and returns a `grace_assignment` |
| `trial_status(path, passphrase, from, to, checkpoint, vars)` | Builds the status report (section 10) |
| `override_assignment(path, id, arm, reason, passphrase)` | Changes one assignment |
| `replay_assignment(path, id, passphrase)` | Redoes one past draw and compares it |
| `audit_log(path, passphrase)` | Returns the audit log |
| `read_codes(file, arms)` | Reads and checks a treatment codes file |
| `trial_passphrase()` | Finds the passphrase (section 9) |
| `grace_design()`, `categorical_var()`, `continuous_var()`, `runin_size()`, `arm_targets()`, `example_design()` | Design helpers (section 6) |
| `group_size_table()`, `balance_table()`, `smd_by_var()`, `imbalance_plot()`, `smd_plot()` | Table and plot builders (sections 10, 11) |
| `design_generator()`, `example_generator_iid()`, `example_generator_drift()`, `simulate_trials()` | Simulation (section 12) |

### `randomize()`

- `values` is a named list or a one-row data frame with exactly one entry per balance
  variable. A missing value (`NA`) is allowed, triggers a warning of class
  `grace_warning_missing`, and the participant is still randomized.
- Steps: read and decrypt the file; check the id; clean the values; compute the probabilities
  (section 7); draw the arm, then the treatment code; update the records, codes, and audit
  log; write the file; return the assignment. Nothing is saved if any step fails.
- Errors: id not a single non-empty string, id already used, enrollment full, missing,
  extra, or repeated value names, an unknown level, a non-finite continuous value, and no
  unused treatment code left for the drawn arm.
- Returns a `grace_assignment` with `id`, `arm`, `code`, `probs`, `phase`, `n_randomized`,
  and `status` (the status report including this participant). Printing shows the id, arm,
  code (if any), phase, and the group size table. The console shows only this short summary.

### `override_assignment()`

- Errors: unknown id, arm not in the design, the participant is already in that arm, or a
  blank `reason`.
- The record's arm and code change. The audit log gains one `override` row whose `old` and
  `new` hold `arm=<arm>; code=<code>` and whose `reason` holds the reason.
- With treatment codes: the old code is marked `voided` (never reused) and a new unused code
  is drawn for the new arm from the trial's random stream.

### `replay_assignment()`

Restores the random-number state stored before that participant's draw, redoes the draw from
the stored probabilities, and returns one row: `id`, `arm`, `arm_replayed`, `code`,
`code_replayed`, `match`. For an overridden participant it compares against the original
assignment (taken from the first override row's `old` field), not the override. `match` is
`TRUE` when both the arm and the code agree.

### `read_codes()`

The file is a CSV with columns `code` and `arm`. Errors: a missing column, an empty code, a
duplicate code, or an arm not in `arms`. The result has `code`, `arm`, `status` (`unused`),
`id`, and `drawn_event`.

## 9. Data, storage, and security

### The trial file

One `.rds` file chosen by the statistician. Decrypted, it is an object of class `grace_trial`:

| Field | Content |
|---|---|
| `format_version` | 1 |
| `package_version` | Version of graceDR that created the trial |
| `design` | The `grace_design` |
| `seed` | The integer seed given at creation |
| `rng` | `kind` (Mersenne-Twister, Inversion, Rejection) and `state` (the `.Random.seed` vector) |
| `records` | One row per participant (below) |
| `codes` | Treatment codes, or `NULL` |
| `audit` | The audit log |

`records` columns: `seq`, `id`, one column per balance variable, `arm`, `code` (`NA` without
codes), `probs` (the named probabilities used), `phase`, `rng_state` (the state in force
before this participant's draw), `event`, and `time` (UTC).

`codes` columns: `code`, `arm`, `status` (`unused`, `used`, `voided`), `id`, `drawn_event`.

`audit` columns: `event`, `time` (UTC), `action` (`create`, `randomize`, `override`), `id`,
`old`, `new`, `reason`. It is append-only: rows are only added.

### Treatment codes

A manufacturer can supply a list of codes, each tied to an arm, that a blinded delivery
device is pre-programmed with. Each randomization draws one random unused code for the
assigned arm and marks it used. The statistician gives the participant id and code to the
delivery staff and the database. A package example (`inst/extdata/example_codes.csv`) holds
200 made-up codes for arms A and B. Codes are never reused, including voided ones. If an arm
has no unused code left, the randomization stops with an error and nothing is saved.

### Encryption

- On disk the file is `saveRDS()` of a list with `format = "grace-enc-1"`, a random 32-byte
  `salt`, a random 24-byte `nonce`, and the `ciphertext`.
- The key is `sodium::scrypt()` of the UTF-8 passphrase and the salt, 32 bytes. The
  ciphertext is `sodium::data_encrypt()` of the serialized trial.
- A wrong passphrase or damaged file gives one clear error ("Could not decrypt the trial
  file. The passphrase is wrong or the file is damaged.") and never a partial object.

### The passphrase

`trial_passphrase()` reads the environment variable `GRACE_PASSPHRASE`. If it is not set and
the session is interactive, it prompts with `askpass`. Otherwise it stops with an error. It
may be kept in `.Renviron` or `.env` files outside the repository (both are in `.gitignore`).
It is never saved in the trial file, printed, or logged.

### Writes and backups

`write_trial()` writes the new file to `<path>.tmp`, copies the current file to
`<path>.bak`, then renames the temporary file into place. If the rename fails, the error says
where the new data is. The backup therefore always holds the version before the last write.

### Random numbers

- `create_trial()` sets the first state with `set.seed(seed)` under the trial's generator
  kinds, so the trial has its own stream.
- Every draw installs the trial's state, draws, stores the new state, and then restores the
  user's generator kinds and `.Random.seed` (or removes `.Random.seed` if there was none).
  The user's own random stream is never disturbed.
- One participant's draw takes one uniform number for the arm (`sample.int` with the
  probabilities) and, when there are codes, one for the code. One stored state therefore
  reproduces both.

### Size and speed

Trials up to `N = 5,000` and simulations up to 10,000 trials. Simulation updates running
counts and sums one participant at a time instead of rebuilding from history, and can run in
parallel with `furrr`.

## 10. Outputs: tables, plots, and the status report

After each randomization, and from `trial_status()`, the program produces a `grace_status`
with these parts. Functions return data frames and ggplot objects, and the console shows only
a short summary.

**Group size table** (`group_size_table()`): one row per arm with `arm`, `n`, `pct` (one
decimal), `target_next` (target count at the next checkpoint not yet reached), and
`target_final`.

**Covariate balance table** (`balance_table()`): one row per level of each categorical
variable and one row per continuous variable. For each arm the cell is `n (pct%)` for a
level or `mean (sd)` for a continuous variable, then `missing` (the number of missing values
in the variable) and `smd` (section 11). A continuous cell with no values shows `-`, and the
standard deviation shows `-` with a single value.

**Cumulative imbalance plot** (`imbalance_plot()`): for each arm a step line of
`count - r_a * n` against enrollment order, a solid line at 0, and a dashed vertical line at
every checkpoint already reached.

**SMD (Love) plot** (`smd_plot()`): one dot per balance variable at its absolute SMD, with a
dashed reference line at 0.1 (Austin 2009). Variables with no SMD are left out.

### Filters

By default the report covers every participant and every balance variable.

| Argument | Meaning |
|---|---|
| `from`, `to` | Enrollment range, for example participants 41 to 80 (whole numbers, `from <= to`) |
| `checkpoint` | State as of a checkpoint: `"run-in"`, `"final"`, or a checkpoint total. Keeps participants up to that total |
| `vars` | A subset of the balance variables |

Errors: `checkpoint` together with `from` or `to`, `from` greater than `to`, an unknown
checkpoint or variable, or a checkpoint that has not been reached yet.

## 11. Metric definitions

### Standardized mean difference (SMD)

- Binary proportion (one level of a categorical variable):
  `(p1 - p2) / sqrt((p1 (1 - p1) + p2 (1 - p2)) / 2)`.
- Continuous: `(m1 - m2) / sqrt((s1^2 + s2^2) / 2)`.
- Categorical variable: the largest absolute level SMD. More than two arms: the largest
  absolute pairwise SMD. A zero or undefined denominator gives 0. Missing values are
  dropped first. If any arm has no non-missing value, the SMD is missing.

Worked examples (tests in `test-smd.R`):

- 60% of arm 1 and 40% of arm 2 are male: `0.2 / sqrt((0.24 + 0.24)/2) = 0.408`.
- Means 60 and 55 with both standard deviations 10: `5 / 10 = 0.5`.

### Run-in, group-size deviation, and balance at a point

For a trial the metrics are taken at these points: the run-in total (when above 0), each
forced total (`n=<total>`), and the end (`end`). At each point, using the first `k`
participants:

- `smd_max`: the largest absolute SMD over variables, and `smd_<variable>` for each variable.
- `size_dev_<arm>`: `|count - target|` for each arm, with the target from `arm_targets(k, r)`.

### Predictability

- `pct_deterministic`: the percent of assignments that had some arm probability of 1.
- `longest_forced_run`: the longest run of consecutive forced assignments to the same arm.
- `correct_guess`: the Blackwell–Hodges (1957) convergence-strategy guess, in percent. Before
  each assignment the guesser picks the arm furthest behind its target (the most negative
  `count - r_a * n`) and splits ties equally. The probability of a correct guess at that step
  is the sum of the true probabilities of the guessed arms divided by the number of guessed
  arms. The metric is the mean over steps.

Worked example (checked by running `correct_guess()`; `test-sim-metrics.R` has other
hand calculations): two arms 1:1, three participants assigned A,
A, B with probabilities (0.5, 0.5), (0.5, 0.5), and (A 1, B 0). Step 1: both arms are tied,
guess probability 0.5. Step 2: B is furthest behind, true probability of B is 0.5. Step 3: B is
furthest behind, true probability of B is 0. The mean is `(0.5 + 0.5 + 0) / 3 = 0.333`, so the
metric is 33.3%.

### Worst case

Summaries over simulated trials report the mean, standard deviation, 95th and 99th
percentiles, and maximum of each metric, so the worst cases are visible.

## 12. Simulation

`simulate_trials(design, methods, n_sims, generator, seed, parallel)` plays complete trials
and reports the metrics in section 11 for each method.

- `methods` is any set of: `mmsb` (the modified method), `srs` (simple random allocation),
  `blocks` (permuted blocks), `minimization` (Pocock–Simon), `msb` (unmodified MSB). The
  default is all five. `n_sims` defaults to 1000. `seed` is required.
- Every method sees the same participant stream in each simulated trial (common random
  numbers), so differences between methods come from the methods.
- Each trial's seed is drawn from `seed`, so results are reproducible and identical with
  `parallel = FALSE` and `parallel = TRUE` (which needs `furrr` and `future`; the user sets
  `future::plan()`).
- The global random stream is restored afterwards.
- The result is a `grace_sim` tibble with `sim`, `method`, `point`, `metric`, `value`, and
  attributes for the design, seed, number of simulations, and methods.
  `summary()` returns one row per method, point, and metric with `mean`, `sd`, `q95`, `q99`,
  and `max`. Printing shows the mean largest SMD at the end and the mean correct-guess
  percentage for each method.

### Synthetic participants

`design_generator(design, probs, mean_sd, drift_to)` returns a function `generator(n)` that
gives `n` participants as a tibble with one column per balance variable.

- Categorical: level probabilities (named by level, summing to 1). Equal probabilities by
  default.
- Continuous: a mean and standard deviation (`c(mean = , sd = )`), normal draws. Default is
  mean 0 and sd 1.
- Drift: `drift_to` gives end-of-enrollment probabilities or mean and sd. Values move linearly
  from the start values at the first participant to the end values at the last.
- Alternative: any user function that takes `n` and returns a data frame of participants.
- `example_generator_iid()` and `example_generator_drift()` ship with the package, for
  `example_design()`. The IID generator uses sex 48/52, race 62/23/15, age 60 (sd 10). The drift
  generator moves sex from 20/80 to 80/20, race from 77/8/15 to 37/48/15, and age from mean
  48 to 72 (sd 8). Ages are rounded to one decimal.

Drift was added to stress-test the algorithm with the samples that matter most: populations
that change as enrollment proceeds.

## 13. The comparison methods

- **Simple random allocation** (`srs`): probability `r_a` every time.
- **Permuted blocks** (`blocks`): blocks of size `2 * sum(ratio)`; each block holds `2 *
  ratio_a` of arm `a` in random order. Needs whole-number ratios.
- **Pocock–Simon minimization** (`minimization`; Pocock and Simon 1975): the arm that minimizes
  the weighted sum of range imbalances gets probability 0.8, other arms share 0.2 in
  proportion to `r`. Ties spread over `r`. A continuous variable is cut into three groups at
  its terciles, estimated from 1000 draws of the generator.
- **Unmodified MSB** (`msb`): steps 4 and 5 of section 7 with base probabilities `r`, without
  the size vote, quotas, run-in, or bound.

## 14. Documentation and deliverables

- Help files for every exported function (roxygen2, `man/` never edited by hand), a vignette
  (`vignettes/graceDR.Rmd`), `README.md`, and `NEWS.md`.
- Example data: 40 made-up participants (`data/example_participants.rda`, built by
  `data-raw/example_participants.R`) and 200 made-up codes.
- **JSS article** (`JSSarticle/`): Quarto, `jss` format. Grace Huiyi Ma is first author and
  James W. Hardin is corresponding author. Every code chunk calls the package and every
  number comes from rerun simulations (`run_simulations.R`, results in `results/`). It keeps
  the earlier draft's motivation and literature review. Replication package in
  `JSSarticle/replication`.
- **Stata Journal article** (`SJarticle/`): LaTeX, same authors, includes the development of
  saving and using encrypted Stata datasets. Replication package in `SJarticle/replication`
  with a stored log for readers without a Stata license.
- `ProjectDescription.md`: this specification summarized, how tasks were broken into Jira
  cards, and how versions were managed on GitHub.
- `ProjectReport.md`: like the description, plus the steps Grace took, listed in section 15.
- Both project documents are updated to cover the Stata work.

## 15. Project history that the report must include

Grace Huiyi Ma is a junior in the Dutch Fork High School STEM Magnet Program, Irmo, South
Carolina. The steps were:

1. Contacting Dr. Hardin on June 11, 2026 to ask about research opportunities.
2. Weekly 30-minute discussions on the role of a statistician in formal clinical trials, which
   continued once the research focus was set.
3. Discussing randomization schemes and why dynamic randomization (as each participant is
   enrolled) is hard.
4. Discussing simulation as a way to summarize the properties of a randomization algorithm.
5. Learning R, RStudio, markdown, and Quarto, and installing them.
6. Learning to use Claude and ChatGPT, and which models suit planning (Opus: specification,
   plan, cards) and implementing (Sonnet, and Haiku for small cards).
7. Building the algorithm with enhancements, with `renv`, `styler`, `lintr`, and `testthat`.
8. Software certification by simulation, including worst cases.
9. Moving the work into the Claude, GitHub, and Jira workflow with skills for each.
10. Going from specification to implementation plan.
11. Packaging the software and submitting a manuscript to JSS.
12. Translating the package and manuscript to Stata and the Stata Journal.

## 16. The Stata version

`gracedr` is a Stata 19 command in `stata/`, installed with `net install` from the repository
(`gracedr.pkg`, `stata.toc`). It follows the R method and workflow. It runs on Windows only.

### Study folder

Every subcommand takes `study(folder)`, the one folder that holds the study. It holds
`design.dta` (settings, one row per setting, plus the ordered balance variables),
`participants.dta` (one row per participant in enrollment order, with the same fields as the R
records), `codes.dta`, `audit.dta`, and `state.dta` (one row with the current random-number
state, seed, generator name, and format version). Writes go to `<name>.tmp`, the current file is
kept as `<name>.bak`, then the new file replaces it. A study can be stopped and resumed by
pointing the commands at its folder. `gracedr setup` refuses to run if the folder already holds
a study.

### Subcommands

| Subcommand | R counterpart |
|---|---|
| `gracedr setup` | `grace_design`, `create_trial` |
| `gracedr codes` | `read_codes` |
| `gracedr randomize` | `randomize` |
| `gracedr status` | `trial_status` |
| `gracedr override` | `override_assignment` |
| `gracedr audit` | `audit_log` |
| `gracedr replay` | `replay_assignment` |
| `gracedr simulate` | `simulate_trials` |

- `gracedr randomize, study(folder) id(P041) sex(male) age(45)`: one option per balance
  variable, named after the variable, so option order does not matter. It stops with a clear
  message on a missing, repeated, or unknown variable, an unknown level, a non-numeric
  continuous value, a duplicate id, full enrollment, or no unused code for the drawn arm.
  Graphs are drawn only with the `graphs` option.
- Defaults, validation, run-in size rule, votes, tilt, and constants follow R. The R source is
  the specification for ties, missing values, and zero denominators. Welch's one-way test is
  coded by hand where Stata has no direct command.
- `gracedr status` takes the R filters (`from`, `to`, `checkpoint`, `vars`), `graphs`, and
  `saving(filename)`.
- `gracedr simulate` takes `study(folder)` (reads only `design.dta`, writes nothing to the
  folder) or the setup design options, five methods, `nsims`, `seed`, `iid` or `drift`
  generators defined by per-variable options, and `saving(filename)`. It runs trials one at a
  time (no parallel option). User-written generators are not in the first release.

### Random numbers

Like R, each trial has its own stream. A command saves the user's `c(rngstate)`, installs the
trial's state, draws, stores the new state, and restores the user's state. A draw takes one
uniform number for the arm and, with codes, a second from the same state for the code.
The new state is committed last, after the participant, code, and audit files are written. If an
earlier write fails the state is unchanged and the draw can be repeated with the same result.
The draw has a `nostore` option and a separate commit step checks that the stored state is still
the one the draw started from.

### Encryption utility

Stata has no encrypted files. `encsave` and `encuse` save and load a dataset as an AES-256 zip
through Python's `pyzipper` (Stata's Python integration, so the password stays in memory). They
know nothing about GRACE. A study may be chosen as encrypted at setup, in which case every
dataset in its folder is an encrypted zip. The password comes from `GRACEDR_PASSPHRASE` or a
masked pop-up, never from an option, so it cannot reach the log. Plain temporary files are
erased on every exit path. A missing `pyzipper` gives a message on how to install it and which
Python Stata uses (`set python_exec`).

### Certification

There is no test framework. The do-files in `stata/cert` run in batch mode under `make test`
and check: a fixed seed gives identical results on repeated runs and other machines; exact
group sizes at forced totals; probabilities within bounds; overrides logged and codes voided;
replay of every logged assignment matches; every error case stops with its intended message;
the encryption utility (round trip, wrong password fails, no plain file remains, missing
`pyzipper` message); and every help-file example runs. Reference results come from the Stata
implementation itself and never from R. `stata_linter` checks every ado-file and do-file
(lines up to 99 characters).

## 17. Decision log

"Original" means the first specification (`old-grace/Specification.md`, written in 2026 before
the first card). Other dates are when the decision was recorded. "JH" is James Hardin.

| Date | Decision | By |
|---|---|---|
| Original | R package with `renv`, `styler`, `lintr`, `testthat`; GPL-3; R 4.6 or higher | JH |
| Original | Modified MSB with weights, run-in of `max(10, ceiling(0.10 N))` rounded up to a multiple of the ratio sum, optional forced totals | JH |
| Original | Any number of arms with unequal ratios; two arms must reduce to original MSB | JH |
| Original | Tuning: expose only `size_bound` and `runin_method`; fix the size vote and `phase2_base = "remaining"` | JH |
| Original | Comparison methods: simple random, permuted blocks, Pocock–Simon, unmodified MSB | JH |
| Original | Metrics: SMD, size deviation, deterministic percent, longest forced run, Blackwell–Hodges correct guess, with worst-case percentiles | JH |
| Original | State in one passphrase-encrypted `.rds`; seed and state stored per record; backup before every write; append-only audit log | JH |
| Original | One unblinded statistician, no locking, no database connection, no blinded outputs | JH |
| Original | Missing balance values are allowed: no vote and a warning | JH |
| Original | Added IID and drift generators, and the correct-guess metric, after the first simulations | JH |
| 2026-11-13 | Stata 19 version with the same method; no R-to-Stata comparison; certification instead of a test framework | JH |
| 2026-11-13 | Stata: option per balance variable; graphs only on request; Python-based encryption utility; passphrase from environment or masked prompt | JH |
| 2026-11-14 | Stata draw and commit: one stored state reproduces both arm and code; state committed last | JH |
| 2026-12 | CRAN release as `graceDR` 0.1.0 (the repository is `BiostatDoc/graceDR`) | JH |
| 2026-12-11 | This specification is a living document kept in `docs/Specification.md` | JH |

### Where the product differs from the earliest documents

These were found when this specification was rebuilt. They are not errors; the code is the
reference.

- The package is named `graceDR`, not `grace`. The environment variable is still
  `GRACE_PASSPHRASE`, and classes and error classes still start with `grace_`.
- The implementation plan stores the generator as `rng_kind` and `rng_state`. The code stores
  one `rng` list (`kind` and `state`).
- Records, codes, and the audit log have an `event` number (and codes have `drawn_event`).
  Replay uses it to know which codes were unused at the time of a draw. The plan did not list
  these.
- The trial file records `package_version`.
- The audit `old` and `new` fields are text, `arm=<arm>; code=<code>`, and a `randomize` row
  has no `old`.
- Simulation results have a `point` column (`run-in`, `n=<total>`, `end`, `all`).
- The plan says minimization cuts continuous variables at the terciles of the first 10% of
  participants. The code uses terciles of 1000 draws from the generator.
- The plan says parallel simulation uses `furrr_options(seed = TRUE)`. The code passes
  `seed = NULL` and draws every trial's seed up front, which gives identical results with and
  without parallel workers.

## 18. Known limitations and open questions

- **Does the modification improve performance?** Answered in part by the JSS article
  (1,000 trials in each of four settings: 200 or 500 participants, with and without drift). The
  modified method met the run-in and final sizes in every trial, while unmodified MSB missed
  the final size by a mean of 5.7 to 10.7 participants. Its balance beat simple random and
  permuted blocks and was slightly worse than unmodified MSB. Minimization balanced best in
  every setting but gave exact final sizes in fewer than half of the trials. The modified
  method's correct-guess probability was 58.5% to 59.4%, against 70.8% for permuted blocks
  and 61.6% to 62.2% for minimization. It does not beat minimization on balance.
- **Weight of the size vote.** Variable weights sum to 1 but the size vote has weight 1, so one
  size vote can outweigh all balance votes combined. It is fixed on purpose, but the choice has
  not been tested against alternatives. **(my call)** to leave it until a reviewer asks.
- **Hand-coded continuous test.** The Welch tests use summary counts, sums, and sums of
  squares for speed. A variable with zero variance in an arm does not vote.
- **Single-writer assumption.** Two sessions writing the same trial can lose an update. The
  design excludes this by scope.
- **Windows only for Stata**, and Stata checks need a licensed machine, so contributors
  without Stata cannot run the root `make pre-pr`.
- **Hard to reverse.** After a trial starts, the design cannot change. A new design needs a
  new trial file.
- Reviewer notes left open on merged pull requests belong in `docs/ImplementationPlan.md`
  under "Open questions", which this document does not duplicate.

## 19. Out of scope

- Connecting to the trial database.
- Several people randomizing at once, and file locking.
- Blinded exports and blinded reports.
- A graphical interface and Stata dialog files.
- Stata before 19, and Stata on Mac or Linux.

## 20. Acceptance criteria

The behavior in this document is checked by these tests (R files in `tests/testthat/`,
Stata files in `stata/cert/`).

| Behavior | R test file | Stata certification (closest file) |
|---|---|---|
| Run-in sizes and arm targets (section 6) | `test-checkpoints.R` | `certify_design.do` |
| Counts exactly on target at run-in, forced totals, and the end, for 2 and 3 arms, over 200 trials | `test-allocation-mmsb.R` | `certify_mmsb.do`, `certify_rules.do` |
| Two-arm reduction to original MSB | `test-allocation-mmsb.R`, `test-allocation-comparators.R` | `certify_mmsb.do` |
| Votes, tilt, quota, bound | `test-votes.R`, `test-tilt.R`, `test-quota.R` | `certify_votes.do` |
| User's random stream unchanged | `test-rng.R` | `certify_rng.do` |
| Replay reproduces every arm and code | `test-replay.R` | `certify_ops.do`, `certify_randomize.do` |
| Encryption round trip and wrong passphrase | `test-crypto.R` | `certify_encrypted.do` |
| Backup after each write | `test-trial-file.R` | `certify_study.do` |
| Codes: exhaustion, duplicates, no reuse | `test-codes.R` | `certify_codes.do` |
| Randomize errors and missing-value warning | `test-randomize.R`, `test-values.R` | `certify_randomize.do` |
| Override logged with reason | `test-override.R` | `certify_ops.do` |
| Status filters and conflicts | `test-status.R`, `test-filters.R` | `certify_tables.do` |
| SMD, tables, plots | `test-smd.R`, `test-tables.R`, `test-plots.R` | `certify_tables.do`, `certify_graphs.do` |
| Generators and drift | `test-generators.R` | `certify_generate.do` |
| Simulation metrics and summaries; identical results with and without parallel | `test-sim-metrics.R`, `test-sim-summary.R`, `test-simulate.R` | `certify_metrics.do`, `certify_simulate.do` |

## References

Austin PC. Balance diagnostics for comparing the distribution of baseline covariates between
treatment groups in propensity-score matched samples. Statistics in Medicine.
2009;28(25):3083-3107. doi:10.1002/sim.3697.

Blackwell D, Hodges JL. Design for the control of selection bias. Annals of Mathematical
Statistics. 1957;28(2):449-460. doi:10.1214/aoms/1177706973.

Pocock SJ, Simon R. Sequential treatment assignment with balancing for prognostic factors in
the controlled clinical trial. Biometrics. 1975;31(1):103-115. doi:10.2307/2529712.

Welch BL. The generalization of "Student's" problem when several different population
variances are involved. Biometrika. 1947;34(1-2):28-35. doi:10.1093/biomet/34.1-2.28.

Welch BL. On the comparison of several mean values: an alternative approach. Biometrika.
1951;38(3-4):330-336. doi:10.1093/biomet/38.3-4.330.

Zhao W, Hill MD, Palesch Y. Minimal sufficient balance: A new strategy to balance baseline
covariates and preserve randomness of treatment allocation. Statistical Methods in Medical
Research. 2015;24(6):989-1002. doi:10.1177/0962280212436447.
