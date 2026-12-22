# ship

`ship` releases packages and refreshes dependencies in repositories that use
[uv](https://docs.astral.sh/uv/), [pnpm](https://pnpm.io/), or both. It is
built for a small group of related packages maintained by a few people, where
every consumer of a package is also its author.

```sh
uv add --dev habemus-papadum-ship      # in each repository
uv run ship release my-package --bump minor
uv run ship deps refresh
uv run ship deps check
```

## The model

- **One version per package.** A repository may publish several packages;
  each has its own version in its own manifest.
- **The tag is the truth.** A package's releases are its tags, named
  `<package>-v<version>` (`my-package-v0.4.0`). The next version is the last
  tag plus the bump you ask for. `ship` never trusts the manifest for this.
- **A development marker between releases.** After releasing `0.4.0`, the
  manifest says `0.4.0+dev` until the next release. The suffix is valid in both
  ecosystems (a PEP 440 local version; semver build metadata). PyPI refuses to
  accept it, and `ship` refuses to publish it anywhere, so a development build
  cannot be published by accident. npm would accept it: `pnpm pack` and
  `pnpm publish` strip `+dev` and produce a plain `0.4.0`, so the guard on
  the npm side is ship's alone.
- **Floors on our own packages.** A consumer declares one of our packages
  with a lower bound (`my-lib>=0.4`, `"@scope/lib": ">=0.4.0"`), never an
  exact version and never a cap (`~=0.4.0`, `^0.4.0`, `~0.4.0`), which
  blocks the next minor of a 0.x package for no reason the consumer knows.
  The lockfile holds the exact version; `ship deps refresh` moves it.
- **Lockfiles change only on command.** `uv run`, `uv sync` and `pnpm install`
  keep locked versions. `ship deps refresh` is the one command that upgrades.
- **An exact pin needs a reason.** A pin on one of our packages is allowed
  only with a comment on the same line (Python) or an entry in
  `[tool.ship.pins]` (either ecosystem). `ship deps check` reports the rest.

## Configuration

Every repository has a root `pyproject.toml`, even a pnpm-only one; it installs
`ship` and holds the configuration:

```toml
[tool.ship]
# Patterns for the packages that count as ours. Required.
ours = ["@scope/*", "my-org-*"]

# Paths outside a package directory whose changes count as a change to every
# package (for `ship changed`). Lockfiles are not listed: every refresh and
# every release touches them. For a package at the repository root the
# whole tree is already its directory, so this setting adds nothing there.
shared-paths = [".github/workflows/**", "pnpm-workspace.yaml"]

# Paths whose changes never count. Optional.
ignore-paths = ["docs/**"]

# Commit subjects (prefixes) that never count as a change, in addition to
# ship's own "back to development:" commits. Useful after adopting ship in a
# repository whose old pipeline left a post-release commit. Optional.
ignore-subjects = ["back to dev"]

# Release from this branch to this remote. Defaults shown.
branch = "main"
remote = "origin"

# Manage package versions and releases. False keeps dependency operations only.
# Individual packages can override this repository default. Default true.
versioning = true

# Create a GitHub release for each tag when `gh` is installed. Default true.
github-release = true

# Test commands run before publishing and after a refresh. Defaults: the
# package's `uv run --locked pytest` or `pnpm --filter <name> test`.
test = ["uv run --locked pytest", "pnpm -r test"]

# Optional maintenance-only checks; replaces the default refresh test selection,
# without changing package release tests. A non-empty command list is required.
# refresh-test = ["uv run --locked pytest tests/unit", "pnpm test:maintenance"]

# Directory of the pnpm workspace when it is not the repository root. ship
# reads its pnpm-workspace.yaml and package.json, runs pnpm there and commits
# its pnpm-lock.yaml; the reusable workflow reads the same setting. Default ".".
pnpm-root = "widgets"

# Release every package at one version instead of independently. Give the
# reason; the default is independent releases.
# coupled = "the plugins share a generated protocol file"

[tool.ship.pins]
"@scope/old-lib" = "needs the v1 schema until the importer is rewritten"

[tool.ship.packages."my-package"]
versioning = true           # inherits [tool.ship] versioning when omitted
tag = "my-package"          # tag component; default: the unscoped name
test = ["uv run --locked pytest packages/my-package"]
publish = true               # false: version and tag, never upload
# Shell commands run from the repository root before ship's own build step,
# for a distribution whose build needs generated inputs (a widget bundle).
before-build = ["pnpm -C widgets build:anywidget"]
# false: ship writes the version, tests, commits, tags and pushes, and another
# workflow builds and publishes from the tag (platform wheels the release
# runner cannot build). Implies publish = false.
build = true
```

`ship` inventories every workspace project, including private applications, for dependency checks and refresh tests. Its release inventory selects only publishable packages: the root `pyproject.toml` and every
`[tool.uv.workspace]` member that has a `[project]` table and is not
`package = false`; the `package.json` of the pnpm workspace root (the
repository root, or `pnpm-root`) and every `pnpm-workspace.yaml` member that
is not `"private": true`. Release selection additionally requires `versioning = true`. For a scoped npm package the tag component is the
unscoped name (`@scope/core` tags as `core-v1.2.0`).

## Internal projects and local dependencies

Set `[tool.ship] versioning = false` for a repository that uses Ship only to
check and refresh dependencies. Version fields stay untouched; there are no
release-marker checks, release tags or uploads. Python projects remain normally
installable (`package = true`); private npm projects stay private.
`ship packages`, `ship changed` and `ship release` select only versioned release
packages. Dependency operations still inspect every configured workspace project,
check registry publication times and run its configured tests after a refresh.
Independently locked projects outside those workspaces are not discovered.

Mixed repositories can opt individual libraries into releases:

```toml
[tool.ship]
ours = ["example-*", "@example/*"]
versioning = false

[tool.ship.packages."example-library"]
versioning = true
```

Conversely, a repository with the default `versioning = true` can turn it off
for one package. npm's `private = true` and uv's `package = false` always exclude
a project from releases, even with `versioning = true`. Existing `publish = false`
keeps its separate meaning: version, build and tag the package, but never upload
it. It does not disable versioning.

Local npm dependencies are rejected by default. An intentional vendored package
can have an exact exception in the root `pyproject.toml`:

```toml
[[tool.ship.local-dependencies]]
manifest = "sites/experiment/package.json"
dependency = "@vendor/tool"
spec = "file:../../vendor/tool"
reason = "Pinned upstream build retained for the internal experiment"
```

The exception requires all four fields and matches the repository-relative
manifest path, dependency name and full `file:` or `link:` specifier without
globs. Catalog aliases resolve before matching, so another consumer of the same
catalog entry needs its own exception. An unused local catalog entry remains an
error. This is an explicit source-policy exception, not a promise that the
referenced files exist or can be restored in CI; the repository owns that check.
Python path/editable links remain rejected.

For packages configured to publish, the packed npm artifact must not retain
`file:`, `link:`, `workspace:` or `catalog:` runtime, optional or peer dependencies.
A source-policy exception cannot bypass that artifact check. `publish = false`
packages may retain their explicitly permitted local dependencies because they
are not uploaded. Ordinary dependency refresh does not update vendored code.

## Commands

### Selecting validation work

For local feedback, choose checks that exercise what could break. A single
test, a project command or an example can be enough. Ship can also identify
consumers and reproduce CI coverage when a change affects several projects.

Run `uv run ship affected --base origin/main` to explain which projects need
checks. `uv run ship ci plan --base origin/main` prints the same decision as JSON.
`uv run ship test --affected --base origin/main` executes the selected commands
from the repository root, stopping on failure. Omit the base to compare with the
configured remote release branch. `uv run ship test --all` requests comprehensive
validation. Install locked dependencies before testing.

```toml
[tool.ship.ci]
always-test = ["uv run --locked ruff check ."]
full-test = ["uv run --locked pytest", "pnpm build", "pnpm test"]

[tool.ship.ci.paths]
"contracts/*.json" = ["demo-api", "@demo/web"]

[tool.ship.packages.demo-api]
test = ["uv run --locked pytest packages/api"]
test-dependencies = ["@demo/web"]
ci-test = ["uv run --locked pytest packages/api tests/contracts"]

[tool.ship.packages."@demo/web"]
test = ["pnpm --filter @demo/web test"]
```

- Each change selects its closest workspace member, including private and
  unversioned projects, plus any projects named by matching `ci.paths` globs.
  A modified test or README inside a project selects its owner too. Use a
  separate documentation job for incremental rendering.
- Ship follows reverse dependencies transitively. It reads Python requirements,
  extras, build requirements and groups, and npm regular, peer, optional and
  development dependencies. In the example, changes to the web project also
  test the Python API. Explicit test edges may form cycles.
- A selected project's `ci-test` overrides its release `test` commands for CI only.
  `always-test` runs first. Identical command strings run once. These settings
  leave publication and weekly dependency acceptance unchanged.
- Workspace manifests at the root, shared paths, ambiguous graph or lock
  changes, missing history and missing project tests select `full-test`.
  Unowned paths also select it by default. A full run without that setting fails before running any
  commands. A changed uv resolution selects its old and new workspace consumers.
  Ship follows old and new pnpm v9 snapshots to their workspace importers.
  Global settings, root dependency changes and ambiguous resolutions select the full suite.
- A local comparison uses the merge base, includes staged, unstaged and untracked
  files, and sees both sides of renames. To compare a commit already on the remote
  branch, supply its earlier base explicitly.
- In GitHub Actions use `ship ci plan --github` with a full-history checkout,
  `actions: read` and `GH_TOKEN` scoped to the planning step. On push it searches
  the latest 100 runs of `ci.yml` for the nearest successful push or manual run
  on the first-parent history. Pending, canceled and failed revisions do not
  become baselines. Pull requests compare the checked-out merge with its base
  parent. Manual runs, schedules and lookup failures request the full suite.

The schema-1 output records `head`, `base`, `changed` paths, `direct` and
`affected` project names, `full` and its `reasons`, `ignored` documentation,
`unowned` paths, the `skip` decision, per-project commands and
reasons under `projects`, and the final `commands`. A full plan has the
repository-wide commands in `commands`. Consumers should branch on `full`,
never infer a successful check from an empty project list. Run only trusted
checkout commands. Start by comparing the plan to full CI before changing
required checks, and retain independent full validation on a schedule.

### Choosing what requires CI

An opt-in policy for a workspace with experiments, jobs and documentation
can look like this. Merge these options into the existing CI table.

```toml
[tool.ship.ci]
unowned-paths = "report"
skip-empty = true
docs-paths = ["README.md", "docs/**.md"]
full-paths = [".github/workflows/ci.yml", "tools/check.py"]
always-test = ["uv run --locked ship deps check"]
full-test = ["uv run --locked pytest packages jobs", "pnpm test"]

[tool.ship.ci.projects.import-data]
paths = ["jobs/import-data/**"]
dependencies = ["demo-api"]
test = ["uv run --locked pytest jobs/import-data"]
```

- A CI project owns paths without needing a package manifest. Its name must
  be unique. Set `ecosystem = "npm"` for the JavaScript suite. Python is the
  default. Give it nonempty `paths` and `test` lists. Optional `dependencies`
  names workspace members or other CI projects. Here, editing the job selects
  its tests, while changing `demo-api` also selects the job as a consumer.
  CI projects can appear in `ci.paths`, `test-dependencies` and `full-projects`.
  They have no release identity. Include their tests in your full suite too.
- `full-paths` requests comprehensive CI without marking packages changed
  for release. `shared-paths` still affects both. These patterns take priority
  over project mappings. Explicit mappings (including CI project paths) take
  priority over `docs-paths`. Globs match repository-relative paths with
  Python's `fnmatchcase`, so a star can span directory boundaries.
- `unowned-paths` controls files left without a project or policy. The default
  `"full"` selects all checks. `"report"` lists the files and continues with
  known affected projects. `"error"` rejects the plan. Before turning on
  `"report"`, map important inputs outside workspace members, including any
  code in the root project. Keep periodic full runs to catch coverage gaps.
- `skip-empty = true` omits even `always-test` when the plan has no affected
  projects and no reason for full validation. The default is false. Local
  `ship test --affected` exits successfully on a skipped plan.

### GitHub Actions job selection

Use `ship ci plan --github --actions` in a read-only planning job. It writes
`suites` (a JSON array), `base`, `digest`, `skip` and `full` to GitHub outputs and a
decision summary to the job. `SHIP_CI_MODE=affected` is the default. Set it
to `shadow` to see the selection while running all checks, or `full` to use
the complete suites. Schedules, manual runs, missing history and an empty
Git comparison retain comprehensive validation. A planner error fails the job.

When using `skip-empty`, pass the planner's `skip` output through the scope
job and guard the entire matrix job. The plan and summary still run. The
`suites` output retains a valid matrix placeholder on skipped plans. Skipped
jobs produce no release evidence.

```yaml
jobs:
  scope:
    # Include the existing base, full and digest outputs here too.
    outputs:
      skip: ${{ steps.plan.outputs.skip }}
      suites: ${{ steps.plan.outputs.suites }}
    # Keep the checkout and the step with id "plan".
  check:
    needs: scope
    if: needs.scope.outputs.skip != 'true'
    strategy:
      matrix:
        suite: ${{ fromJSON(needs.scope.outputs.suites) }}
    # Keep setup and validation in this job.
```

On full runs execute the repository's normal full jobs. For an affected plan,
run each selected suite in a fresh checkout with installed dependencies.
Pass the base, digest and suite through environment variables.

```sh
uv run --locked ship ci run --suite "$SUITE" --base "$BASE" --digest "$DIGEST" --receipt "$RUNNER_TEMP/ship-ci.json"
```

Each job recomputes the plan and refuses a mismatch. The Python job owns
`always-test` on every non-skipped plan. The JavaScript job runs when
an npm project is affected. The two jobs can run in parallel. Keep a nonempty
`always-test` in a workspace using this matrix. A single comprehensive job
can use `ship ci run --all --suite all` and the same receipt option.

Set `full-projects` in `[tool.ship.ci]` for projects requiring the full suite,
including when affected transitively. `docs-paths` lists repository-relative
globs for prose checked by other means. Only .md, .mdx and .rst files are
eligible. Shared paths and explicit project mappings take precedence.
Do not include executable examples, fixture inputs or documentation tested
inside a project in this list.

### Reusing CI tests during publication

In trusted push CI, upload the successful command receipt `ship-ci.json` as
`ship-ci-${{ github.run_attempt }}-${{ matrix.suite }}` (use the suffix
`all` for a single root package running the comprehensive job). The release
action accepts `reuse_ci: true` when the locked CLI supports it. Use this
only where identical commands have the same or stronger coverage in CI.

Ship checks the successful ci.yml run, attempt, repository, branch, commit,
suite and exact command hash. After the build, it compares tracked sources
with the same commit allowing only the selected package's version and the
corresponding uv workspace lock version. Missing, expired or mismatched
evidence causes the release tests to run. The existing CI gate may accept
a version-only ancestor, but the test receipt must match the exact commit.
Coordinated, coupled, pre-build and tag-only releases always retain their
test commands. Keep artifact and installation checks separate from reusable
tests. Ship never executes a command supplied by an artifact.

### Coordinating independent Python releases

In a locked uv workspace, `ship release demo-client demo-models --bump minor --dry-run`
previews two independent versions, dependency order and the new minimum versions
between selected packages. The shared action takes `package: demo-client,demo-models`.
For publication it can run the plan and revalidate it in one job
with `plan_first: true` and `dry_run: false`. Keep the standalone dry run when
the repository requires review. See the
[coordinated release procedure](https://github.com/habemus-papadum/pdum_ship/blob/main/docs/coordinated-releases.md)
for constraints, registry verification and interruption recovery.


### `ship release <package> --bump patch|minor|major`

In order:

1. Preflight: clean working tree, on the release branch, `HEAD` equal to the
   remote branch, no development links, lockfiles current. Tags are fetched
   from the remote first (as `ship deps check` also does): a release made
   elsewhere leaves a tag that `git pull` does not bring in.
2. Read the package's last tag; require the manifest to say
   `<last>+dev`; compute the next version; ask the registry that it does not
   exist yet (`--no-registry-check` skips the question).
3. Write the version. Python goes through `uv version --package`, so
   `uv.lock` follows. npm edits `package.json` in place.
4. Build. First the package's `before-build` commands, if any. Python:
   `uv build --package`, refusing any built file that still carries a
   development version. npm: the package's `build` script and those of its
   workspace dependencies (`pnpm --filter "<name>..." run build`), then packs the selected package into `dist/<package>/`. Its packed name and
   version are checked, and publication uses that exact tarball. A package with `build = false` is
   neither built nor published here; its own workflow does both from the tag.
5. Run the test commands.
6. Publish: `uv publish` with the credentials in the environment
   (`UV_PUBLISH_TOKEN`, or `UV_PUBLISH_USERNAME`/`UV_PUBLISH_PASSWORD`), or
   `pnpm publish <prepared-tarball> --no-git-checks` with the
   token your `.npmrc` reads from the environment (the reusable workflow lets
   `actions/setup-node` write that `.npmrc` from `NODE_AUTH_TOKEN`).
7. Commit the version and lockfile, tag `<package>-v<version>`, push the
   commit and the tag atomically.
8. Create a GitHub release for the tag when `gh` is available.
9. Write `<version>+dev` back, re-lock, commit, push.
10. Print the commits since the previous tag that touched the package.

Build or test failures restore the version files. Once an upload has been
attempted, a failure preserves the release versions and artifacts: the registry
may already contain some files. The error names the phase, confirmed uploads
and uncertain package; see [Interrupted releases](#interrupted-releases). `--dry-run` plans and prints, writing nothing. `--no-publish` and
`--no-push` do everything except those steps; `--skip-tests` skips step 5.
`--version X.Y.Z` sets the exact version instead of a bump.

In a coupled repository, omit the package: every publishable package moves to
one version, computed from the newest last tag, with one tag per package.

### `ship changed`

Lists the packages with commits since their last tag. A commit counts when it
touches the package's directory (minus `ignore-paths`) or one of the
`shared-paths`. A package with no tag counts as changed. A package is not
marked changed because a workspace dependency of it changed: consumers hold
floors, so republishing a dependent that did not change adds nothing.
ship's own `back to development:` commits never count, nor do commits whose
subject starts with an entry of `ignore-subjects`.

### `ship packages`

Lists the discovered packages with their manifest versions and last tags.

### `ship deps refresh [--all] [--report-dir PATH]`

Upgrades our packages in the lockfiles to their newest releases:
`uv lock --upgrade-package <name>` for each of our packages found in
`uv.lock`, and `pnpm update -r --no-save --lockfile-only <names>` for our
packages found in the pnpm lockfile. Declared floors and catalogs stay unchanged.
Then `uv sync --locked`, `pnpm install --frozen-lockfile`, the test commands,
and a table of what moved. With `--all`, third-party packages move too, within
their declared ranges and behind the release-age gates. The lockfile is left
uncommitted. `--dry-run` prints the commands; `--no-test` skips the tests.

Without `--all`, a third-party package that is **downgraded** requires review:
Ship restores the lockfiles and reports the moves. `--allow-downgrades` explicitly
accepts such version reductions. Removing obsolete transitive packages is allowed:
an upgraded first-party package may stop depending on a library or browser toolchain.
Dependency declarations must stay unchanged, and locked installation and configured
checks must still pass. Removals remain visible in the version-change report.
Any failure — the lock command, the install, the tests —
restores the lockfiles and dependency declarations and reports the moves that
were attempted. Test selection includes private projects, and an explicit
repository `test` command runs even when nothing is publishable. A changed
lockfile always triggers installation and tests, including metadata-only changes;
the version table retains every version of a dependency and distinguishes the
two ecosystems.

`[tool.ship] refresh-test = ["command", ...]` explicitly selects maintenance
checks without changing release tests. If omitted, the existing repository and
project test selection applies. `ship deps verify` runs those same maintenance
commands against the currently installed environment, useful for establishing a
baseline before an update. Neither command decides which experiments are maintained;
the repository owns that scope.

With `--report-dir PATH`, Ship writes `refresh.json`, the exact candidate lockfiles
and `candidate.patch` before installation/tests. A failure still restores the
original locks and declarations; the report retains the candidate for reproduction.
Resolution failure has no valid candidate. The directory must be empty and should
be outside tracked source (for example a temporary directory). Reports include
source commit, phase, attempted versions and whether tests were requested; no
credentials or environment dump is included. Tests/install may not silently
change the resolved lock graph. Diagnostic write failures do not prevent rollback.

### `ship deps verify`

Run the configured maintenance checks without refreshing dependencies. Install the
committed environment with `uv sync --locked` / `pnpm install --frozen-lockfile`
first. This command does not publish, tag or commit anything.

### `ship deps check [--hook]`

Reports, and exits 1 on any of:

- a `path` or `editable` entry in `[tool.uv.sources]`, or an unapproved `link:`/`file:`
  dependency in a `package.json` (a development link);
- a stale lockfile (`uv lock --check`; `pnpm install --frozen-lockfile`);
- an exact pin on one of our packages without a reason;
- a `peerDependencies` range on one of our packages written as `^`, `~`,
  `*`, `workspace:^`, `workspace:~` or `workspace:*` (write `>=X.Y.0` or
  `workspace:>=X.Y.0`);
- a versioned release package whose manifest version is not `<last tag>+dev`;
- a missing catalog reference, or a first-party pin/cap in the default or named
  pnpm catalogs without a reason; peer ranges are checked after resolving
  `catalog:` aliases. Catalog development links are also rejected by the hook;
- a locked first-party dependency on a private registry whose metadata cannot
  be read or lacks valid publication times (Python file `upload-time`; npm
  version `time`). These network checks stay outside `--hook`.

`--hook` runs the first two plus the skill-copy check, fast enough for a
pre-commit hook. The repository already installs ship through its lockfile,
so the hook runs that copy and nothing needs bumping when ship releases:

```yaml
# .pre-commit-config.yaml
repos:
  - repo: local
    hooks:
      - id: ship-check
        name: ship deps check (development links, lockfiles, skill copies)
        entry: uv run --locked ship deps check --hook
        language: system
        pass_filenames: false
        always_run: true
```

The remote form (`repo: https://github.com/habemus-papadum/pdum_ship` with a
`rev:` of a release tag and hook id `ship-check`) also works; pre-commit then
installs ship into its own environment at that pinned release.

## Releasing from GitHub Actions

The reusable workflow `.github/workflows/release.yml` runs `ship release` as
the repository's CI identity, after the commit's CI has passed. A repository
calls it from its own `release.yml`; the one canonical caller, with every
input, is in
[`docs/conventions.md`](conventions.md#the-release-workflow-caller).
Copy it from there rather than from another repository.

Repositories with their own native authentication setup can use the composite
`.github/actions/release` action inside their job instead. Provision uv and any
Node/pnpm tools, check out full history with push credentials, run the existing
authentication action, then call ship's action. It reuses the same CI gate,
locked installation, release command and interrupted-artifact handling as the
reusable workflow. It neither provisions registry credentials nor replaces the
caller's native configuration. The caller owns job permissions and release
concurrency. See the conventions for the caller shape.

The caller must grant `contents: write`, `actions: read` and
`id-token: write`: the reusable job requests all three, and a caller that
grants less fails as `startup_failure` with no log. The workflow waits for
`ci.yml` to succeed (input `ci_workflow` renames it; `skip_ci_check` overrides
it). A green run on an ancestor also counts when every intervening commit
changes only package version metadata: a manifest's own version and local
workspace package versions in `uv.lock`. Source, dependency requirements,
external locked versions, configuration, file additions/deletions and mode
changes require fresh CI. The nearest commit with a CI run takes precedence;
a pending or failed run cannot be hidden by an older green run. Both push and
manually dispatched CI runs count.

GitHub does not trigger push CI for Ship's own `GITHUB_TOKEN` commits.
For routine releases on callers with `plan_first` enabled, use one dispatch with
`dry_run=false`. The job plans and revalidates before publication. A separate
`dry_run=true` invocation is for previews. Ship's own dispatch enables in-job
planning and test reuse by default. Reusable workflows and actions keep both
features opt-in for compatibility. Use comma-separated names only on callers
configured for coordinated Python releases.

The workflow uses Bash with `pipefail`, so a failed build, test or publish
fails the job even though its output is copied into the step summary. These
workflow fixes apply to callers using `release.yml@main` without upgrading
their locked CLI or changing their permissions.

A Python-only repository whose tests need Node/pnpm can pass `setup_pnpm: true`;
ship’s own dispatch enables this and uses pnpm 11, matching its CI. Tests run
with isolated native credential stores and no inherited publish credentials.

The workflow sets the git identity, installs the
repository with `uv sync --locked`, exports the tokens, and runs
`uv run ship release`. For a pnpm workspace it installs pnpm and Node — the
version in `.nvmrc` when the repository has one, otherwise the
`node_version` input — and lets `actions/setup-node` write the `.npmrc` that
reads `NODE_AUTH_TOKEN`; `pnpm publish` runs with `--provenance`. Publishing
authenticates with the tokens; switching a repository to trusted publishing
changes only that step.

## Weekly dependency integration

Each consumer owns a weekly/manual workflow. No central integration repository or
version catalog is required. Use the shared `.github/actions/refresh` composite
after preparing native authentication and the repository's uv/Node/pnpm versions.
The [caller example](conventions.md#weekly-dependency-workflow) shows permissions,
concurrency and triggers. Ship itself exercises it in `weekly-deps.yml`.

The action performs these steps:

1. Require a clean checkout on the configured branch at its current remote head.
   An open `ship/deps-refresh` PR or an existing candidate branch stops further
   automatic updates, preserving agent/human work for review.
2. Install committed locks, require a dispatchable CI workflow, run policy and
   `ship deps verify`. A baseline failure is reported without inventing an update PR.
3. Refresh first-party packages and retain candidate diagnostics. The action
   defers tests in this one command so it can synchronize newly upgraded Ship
   skill copies before running candidate policy and **the same maintenance checks**.
   Tests are not bypassed. Ordinary local refresh continues to run tests itself.
4. If no lockfile changed, finish without generating skills or committing.
   On a passing candidate, commit only lockfiles and known generated Ship skill
   copies. Recheck the remote head and perform a normal, non-force push. A branch
   advance fails the run instead of rebasing untested changes. The workflow then
   explicitly dispatches its configured CI workflow on the branch.
5. If a valid resolved candidate fails installation, policy or maintenance checks,
   push it to the dedicated candidate branch and open a draft PR with the base SHA,
   version changes and run URL. The job remains failed. Resolution/authentication
   failures without a valid candidate produce reports, not fabricated PRs.

The shared action requires `contents: write`, `pull-requests: write` and
`actions: write`. The repository/organization must allow Actions to create PRs.
A denied PR creation leaves the candidate branch and artifacts intact and fails
visibly. The report and job summary distinguish dependency rejection from
PR delivery: `update_status`, `rejection_phase`, `pr_status` and `candidate_pr`
show whether the update failed and whether its draft was created successfully.
Creating a draft does not turn rejected validation into a passing update. Existing candidate branches are never overwritten; new branch creation
uses an absent-ref lease. A human or agent closes/merges the PR and removes its
branch when finished. Baseline/report failures likewise remain failed.

GitHub token pushes do not trigger ordinary push workflows, so the configured
`ci_workflow` (default `ci.yml`) must support `workflow_dispatch`. Only that CI is
dispatched: package releases, documentation publishing and deployments are not
triggered by this action. The caller must use its normal checkout GitHub token
for pushes, not a broadly privileged personal token that would trigger extra
push workflows. The caller also shares the release concurrency group to avoid
racing version commits.

The action writes diagnostics to `.ship-refresh` by default (`report_dir` input).
Only a validated repository-relative report directory is uploaded, including on
failure. Existing paths, checkout roots and symlink escapes are refused. Ignore
that directory for local inspection, or use fresh checkouts. Artifacts are retained
for fourteen days; run logs remain the authoritative native command output.

To reproduce locally, use a clean checkout, native registry login and the same
toolchain/locks, then `ship deps check`, `ship deps verify`, and
`ship deps refresh --report-dir /tmp/unique-refresh-report`. Apply a retained
candidate patch to its recorded source commit for an exact failing graph, install
locked dependencies, sync Ship skills and rerun policy/maintenance verification.
A failed refresh changes neither minimum requirements nor the committed baseline.
Third-party updates remain an explicit `--all` operation, not this weekly action.

## Private registries

Registry selection and credentials follow the native package managers. A release
checks the same registry it will publish to. An authentication failure or unreadable
response is an unknown result, never proof that a version is absent.

Python defaults to public PyPI. To publish privately, reference a uv index:

```toml
[tool.ship]
ours = ["example-*", "@example/*"]
python-index = "internal"

[[tool.uv.index]]
name = "internal"
url = "https://packages.example/simple/"
publish-url = "https://packages.example/legacy/"
```

An existing `[tool.uv] publish-url` also works when it identifies exactly one
index by its `publish-url` or origin. `uv.toml` takes precedence over `[tool.uv]`.
`UV_PUBLISH_INDEX` and `UV_PUBLISH_URL` supply native environment overrides.
`[tool.ship] index-url` is an alternative when the read endpoint cannot be
inferred; the upload endpoint must still be configured. Ambiguous private
configuration fails rather than checking or uploading to public PyPI.

Metadata reads use the JSON Simple API. Credentials come from
`UV_INDEX_<NAME>_USERNAME` / `UV_INDEX_<NAME>_PASSWORD`, the matching publication
environment, `.netrc`, or uv's saved credentials. A username supplied through the
named-index environment also supports uv's native keyring lookup. Credentials
stay in memory or native stores, are never added to registry URLs or printed,
and are not forwarded through redirects. No login or token refresh is performed.

npm uses the package's `publishConfig.registry`, then the scope/default registry
from pnpm's native configuration. Metadata queries use `pnpm view`; publication
uses `pnpm publish` on the checked tarball with the same explicit registry.
Basic and Bearer credentials use the native user `.npmrc`, including environment
substitution through `NPM_CONFIG_USERCONFIG`. pnpm 11 intentionally refuses
secret environment expansion in a project `.npmrc`; keep only registry mappings
there. Provenance and public access are requested for the public npm registry;
private registries receive neither a forced access setting nor an unsupported
provenance request.

The reusable workflow accepts `npm_registry` for setup-node's credential target,
`NPM_TOKEN` or `NPM_BASIC_AUTH` (base64 `username:password`, mutually exclusive),
and `python_registry` with `PYTHON_USERNAME` / `PYTHON_PASSWORD`. The latter
installs native uv credentials before the repository is synced. Native project
configuration still selects upload destinations; these inputs prepare credentials.
A custom workflow can instead use its existing native credential setup and call
the same CLI. No organization-specific login code belongs in ship.

## Interrupted releases

An upload can succeed remotely before its command reports a failure. Ship keeps
prepared artifacts and records the source commit, phase, completed uploads and
uncertain package in `dist/ship-recovery/release.json`, with the manifest/lockfile
diff in `release.patch`. GitHub retains `dist/` as `interrupted-release` for seven
days on a failed job. A first-upload failure is also treated as uncertain.

For an interrupted CI release, download that artifact before the retention ends:
`gh run download RUN_ID -n interrupted-release -D dist`. Inspect the recorded
phase and the remote tags before taking another action:

| Failed phase | Finish |
| --- | --- |
| Publication | Check the configured registry for each prepared version/file. Use the original built artifacts to upload only missing files. If none reached the registry, restoring the source version files is safe. Otherwise retain the release versions. |
| Release commit/tags or push | Finish the version commit and any missing `<package>-v<version>` tags. Push the commit and tags atomically with `git push --atomic origin HEAD:refs/heads/main refs/tags/TAG...`, using the configured branch/remote. A moved remote branch needs an operator decision; do not force-push. |
| Development restore/push | The release tags are already pushed. Restore each manifest to its recorded version plus `+dev`, update the Python lock with `uv version --package NAME VERSION+dev`, and commit/push that restore. For npm use `npm --prefix PACKAGE_DIR pkg set version=VERSION+dev`; its version marker does not change the pnpm lock. |

A clean checkout at `source_commit` plus `git apply dist/ship-recovery/release.patch`
reconstructs the preserved version files. Completed phases need no repeat.
These are operator recovery steps; an agent still performs uploads through an
authorized GitHub runner. A normal release is not a resume command, and a new
version does not repair a missing tag for an already published version.

## Why peer dependencies matter for npm libraries

In `node_modules`, two versions of a package are two separate modules. Two
copies of a reactive runtime are two runtimes; two copies of a class are two
classes that fail `instanceof` against each other. A library declares a
dependency as a `peerDependency` when objects of that dependency's types cross
the library's public API or the dependency holds process-wide state; the
application then provides the single copy. A peer range that excludes the
application's copy makes pnpm install a second one, which is why `ship deps
check` rejects `^0.x` and `workspace:^` on our 0.x packages. `workspace:>=0.4.0`
resolves to the sibling source during development and is published as
`>=0.4.0`.

## Version marker in code

Do not mirror the version into a Python module by hand. Read it from the
installed metadata:

```python
from importlib.metadata import version

__version__ = version("my-package")
```

## Skills for agents

This repository is also a plugin for Claude Code and Codex: the manifest is
`.claude-plugin/plugin.json`, the skills are under `skills/`.

- `ship-release` — releasing, refreshing, checking; what an agent does and
  does not do in a repository that uses ship. Fronts this README.
- `ship-adopt` — bringing a repository or a new package into the model.
  Fronts [`docs/conventions.md`](conventions.md).

The same skills and documents travel inside the wheel. In any repository
that installs ship:

```sh
uv run ship skills sync    # writes .agents/skills/ship-*; .claude/skills -> ../.agents/skills
uv run ship skills check   # reports copies missing or stale for the installed ship
```

`ship deps check` includes that check, so a repository's copies move with
its pinned ship version. The copies are generated; edit the source here.

## Status

0.x. The interface may change between releases.
