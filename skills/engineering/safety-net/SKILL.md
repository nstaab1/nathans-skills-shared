---
name: safety-net
description: "Audit a repo's safety net: report each layer of bands 1 to 4 (local and fast checks, the test pyramid, analysis and supply chain, CI quality gates) as present, partial, missing or not applicable, with the file that shows it, then recommend what to add for each missing or partial layer, cheapest first. Sets up one layer the user names on its own branch and pull request. Use when the user wants a repo's checks audited, asks what automated checks a repo has, asks which layers it lacks, or asks to add a layer."
---

A **safety net** is the stacked layers of automated verification that judge a change before it merges, considered as one system. A **band** groups layers by where and when they run, and a **layer** is one check inside a band. This audit reads a repo and reports each layer of four bands:

- **Band 1, local and fast checks**: the formatter, the linter, the type checker and the pre-commit hook.
- **Band 2, the test pyramid**: unit, integration, contract and end-to-end tests.
- **Band 3, analysis and supply chain**: static analysis and dependency scanning.
- **Band 4, CI quality gates**: whether CI runs on every pull request, and whether the merge waits for it.

The audit is read-only. It writes no files, makes no commits and changes no settings. Its only output is the report and the recommendations after it, printed in the conversation. To keep it that way, read files and list directories, and leave the repo's own tools unrun, since a linter or type checker can write a cache. Band 4 reaches outside the repo to read the host's merge settings, and never to write them.

When the user names a layer to set up, follow [`SETUP.md`](SETUP.md).

## 1. Fix the repo and its stack

Take the repo root from `git rev-parse --show-toplevel`, or the working directory when that fails. Work out the language from the repo's own files, not from a fixed list. Read the manifests and top-level config for the language, the package manager and the scripts, such as `package.json`, `pyproject.toml`, `Cargo.toml`, `go.mod`, a `Makefile` or `justfile`. Then read the source files' file extensions and shebang lines, which name the language of a repo with no manifest, such as one of shell scripts. Then find the CI system by its config, such as `.github/workflows/`, `.gitlab-ci.yml`, `.circleci/config.yml`, `azure-pipelines.yml`, `Jenkinsfile` or `bitbucket-pipelines.yml`, and take the CI system from the config you find.

Done when you can name the language, the script runner or say it has none, and the CI system, or say the repo has no CI.

## 2. Find each layer's tool

Look for a tool by its config file, its dependency and its script, since any one can be the only trace. A tool is **configured** when its config file, dependency or script exists.

| Layer | Looks like |
| --- | --- |
| Formatter | Prettier, Biome, dprint, `gofmt`, `rustfmt`, Black, Ruff format, `shfmt` |
| Linter | ESLint, Biome, Ruff, `golangci-lint`, Clippy, RuboCop, ShellCheck |
| Type checker | `tsc`, mypy, Pyright, `go vet`, `cargo check` |
| Pre-commit hook | Husky's `.husky/`, `.pre-commit-config.yaml`, `lefthook.yml`, `simple-git-hooks`, a `core.hooksPath` directory |

A tool that does two jobs, such as Biome, is both layers, and each layer gets its own row.

A test layer is configured when tests of that kind exist and a runner is set up to run them. Sort tests by what they exercise, using the folder, file suffix, runner config or script name as the first clue, such as `tests/integration/`, `*.e2e.ts` or `test:integration`:

| Layer | Tests that |
| --- | --- |
| Unit tests | exercise code in memory, with the runner the stack uses: Vitest, Jest, pytest, `go test`, `cargo test`, Bats |
| Integration tests | exercise code against a real database, file system, queue or service |
| Contract tests | hold a consumer and a provider to an agreed API, such as Pact or a schema check against a published spec |
| End-to-end tests | drive the built app the way its user does: a browser through Playwright or Cypress, a server over HTTP, a CLI run as a process |

Sort unit and integration tests by the boundary a test crosses. A test that stays in memory is a unit test, however many modules it calls. An in-memory fake or a `:memory:` SQLite database stays in memory. The runners in the unit row only say which runner the stack uses. Each test's boundary decides its layer, whatever runner runs it.

Band 3's layers are found by their tools, like band 1's:

| Layer | Looks like |
| --- | --- |
| Static analysis | CodeQL, Semgrep, SonarQube, Bandit, gosec, `staticcheck` |
| Dependency scanning | `npm audit`, OSV-Scanner, `pip-audit`, `cargo audit`, `govulncheck`, Snyk, GitHub's dependency review action |

Band 1's linter is not static analysis, even when its rules catch bugs. A bot that opens version-bump PRs, such as Renovate or Dependabot version updates, is not a scan. `npm install` and `npm ci` print an audit summary but never fail on it, so they are not a scan either.

Done when every layer has the tools configured for it, or a record of where you looked and found none.

## 3. Trace what runs each tool

For each configured tool, find who runs it automatically:

- **The hook**: read each hook file and follow what it calls, through a package script, a `Makefile` target or a `lint-staged` config, down to the tool.
- **CI**: read each workflow or CI config and follow each job's steps the same way. A step that calls a script counts when the script runs that layer's job.

A step runs a layer only when it runs that layer's job, which the subcommand, flag or enabled config shows. `biome lint` runs the linter and `biome format` runs the formatter. `ruff check` runs the linter and `ruff format` runs the formatter. A combined command such as `biome check` runs both unless the config disables one. A step that runs one job says nothing about the tool's other layer.

For a test layer, follow the command to the runner's config and see which files it selects. A runner limited to the unit tests' folder runs none of the integration tests beside them, while a runner with no such limit runs every test file it finds.

The hook is installed automatically when a step that runs by itself in each clone runs the installer: a `prepare` or `postinstall` script that runs Husky or `pre-commit install`, or a script that sets `core.hooksPath` and runs from `prepare`, `postinstall` or a similar install step. A `prepare` script must run the installer, so `"prepare": "npm run build"` installs nothing. A command each developer must type, such as `pre-commit install` in a README, is manual. A hook file with no automatic install stays on one machine.

Done when each layer's configured tool has the hook step, the CI step or both that run that layer's job, or the finding that neither does.

## 4. Read the CI gates

Band 4 has two layers, **CI on pull requests** and **Merge block**.

A job runs on every pull request when its workflow triggers on `pull_request` with no `paths`, `paths-ignore` or `branches-ignore` filter, no `branches` filter that leaves out the default branch, no `types` list that leaves out `opened`, `synchronize` or `reopened`, no `if:` on the job or on the check's step that skips pull requests, and no job in its `needs` chain that is skipped on pull requests, since GitHub counts a skipped job as passed and skips every job that needs it, unless that job's own `if:` runs it when a needed job is skipped, such as `always()`. A **gated job** is a job that runs on every pull request and runs a check of a layer from bands 1 to 3, as step 3 traced it, with no `continue-on-error` that is true for the check, on the job or on the check's step, since that lets the run pass when the check fails.

The merge block is a setting on the host, so read it there. On GitHub, take the owner and repo from the `origin` remote and read with `gh api`, using GET only:

- `repos/{owner}/{repo}` for `default_branch` and `visibility`.
- `repos/{owner}/{repo}/branches/<default branch>/protection` for classic branch protection. Its `required_status_checks` lists the required checks, and it has none when the protection requires only reviews. A 404 means the branch has no classic protection, which is a finding and not a failed read.
- `repos/{owner}/{repo}/rules/branches/<default branch>` for the rulesets that apply. It returns 30 rules a page, so read it with `gh api --paginate` and combine the returned arrays before deciding. A `required_status_checks` rule lists its checks under `parameters`.
- `repos/{owner}/{repo}/actions/workflows` for each workflow's `state`. It returns 30 workflows a page, as an object with a `workflows` array, so read it with `gh api --paginate --jq '.workflows[]'` and combine every page's workflows before a workflow counts as absent; `gh api --paginate` alone prints one JSON object per page. A workflow whose state is not `active` has no gated jobs. When the read fails, count the workflow's jobs from its file and say in the evidence that its state was unread. A workflow absent from the list is counted the same way.
- `repos/{owner}/{repo}/commits/<default branch>/check-runs`, only when the CI is not GitHub Actions, for the app that posts each check. Read it with `gh api --paginate --jq '.check_runs[] | {name, app: .app.id}'`. Each check run's `app.id` names its app. A check the CI posts as a commit status, under `commits/<default branch>/status`, names no app.

A required check matches a gated job when it equals the job's `name`, or the job's id when the job sets no `name`, or `<caller job> / <called job>` for a job in a reusable workflow, such as `test / unit`. On another CI system, the check name is the one that system posts, such as `ci/circleci: test`. A required check counts only when it names no app or names the app that posts the job's check, which is GitHub Actions (app id 15368) for a workflow job, or the app the check-runs read names for another CI system. So a requirement pinned to another app, by `integration_id` in a ruleset or `app_id` in classic protection, leaves the gated job not required.

When the plan or visibility cannot block a merge, the protection and rules reads answer 403 with `Upgrade to GitHub Pro or make this repository public to enable this feature.` Open the report with one line saying so and giving the reason, such as a private repo on a free plan, so no one reaches that limit during setup. Mark Merge block partial with that reason.

On another CI system or host, apply the same tests in its own terms. On GitLab CI a pull request is a merge request, and a job runs on every one when its pipeline runs for `merge_request_event`, through `workflow: rules` or the job's own `rules`, no `rules`, `only`, `except` or `changes` leaves a merge request out, and the job starts by itself or holds the pipeline until someone runs it. A job allowed to fail cannot hold up a merge, so a job is gated only when its effective `allow_failure` is false. That value is true for `allow_failure: true`, and for a `when: manual` on the job outside `rules` unless the job writes `allow_failure: false`, so that manual job neither starts by itself nor holds the pipeline. A job with `allow_failure:exit_codes` is gated only when none of the check's non-zero exit codes is in that list. GitLab's merge block is two project settings, `only_allow_merge_if_pipeline_succeeds` and `allow_merge_on_skipped_pipeline`, read by GET with `glab api projects/<url-encoded path>`. The merge waits for every gated job in the pipeline only when `only_allow_merge_if_pipeline_succeeds` is true and `allow_merge_on_skipped_pipeline` is false, since a skipped pipeline otherwise lets the merge through. Any other pair leaves every gated job not required.

Any failed read of the repo, protection or rules, other than that 404, such as no `gh`, no `origin` remote, no sign-in or a host you have no tool to read, leaves the setting unread. Mark Merge block partial, and name the command that failed and its error.

Done when you hold the jobs that run on every pull request, the gated jobs among them, the setting you read or the reason you could not, and the required checks it lists.

## 5. Give each layer a verdict

In bands 1 to 3, every layer except the pre-commit hook takes the same rules:

| Verdict | The layer |
| --- | --- |
| Present | its tool is configured and CI runs its job automatically |
| Partial | the tool is configured but nothing runs its job, or only the hook runs its job and CI does not |
| Missing | no tool is configured |
| Not applicable | the repo's language has no such tool or no such need |

The pre-commit hook layer is present when a hook file exists, the hook is installed automatically and it runs the check of at least one other layer. It is partial when the hook exists and is not installed automatically, such as one installed only by a documented `pre-commit install`, or when it runs no other layer's check. It is missing when the repo has no hook file.

A layer is not applicable only with a reason that names the repo's language or shape, such as a type checker in a repo of shell scripts, contract tests in a repo with one component that neither serves nor calls an API, end-to-end tests in a library with no app, server or CLI, or dependency scanning in a repo with no third-party dependencies. Doubt keeps a layer in the verdicts above.

Every verdict carries its **evidence**, the thing that shows it: a config file, a package script, a hook file or a workflow job. A missing layer's evidence is where you looked, such as `package.json` with no formatter dependency or script. A verdict without evidence is not allowed.

Name both halves of a verdict. The first is what shows the tool is configured: its config file, or the manifest that lists its dependency or script. The second is the hook or job that runs it. A partial or missing layer names every hook file and every workflow file you read, by path, each silent one included, such as a `lefthook.yml` that runs only the formatter beside a `.github/workflows/test.yml` that runs only the unit tests. A not-applicable layer names the manifest or file that shows the language or shape behind its reason, such as the `package.json` of a repo's only package.

Band 4 takes its own rules, and each layer is present, partial or missing:

| Layer | Present | Partial | Missing |
| --- | --- | --- | --- |
| CI on pull requests | a gated job exists | a CI config exists and no job runs on every pull request, no job that does runs a layer's check, or none of the jobs that run on every pull request and run a layer's check is gated | no CI config |

The Merge block takes the first of these that fits:

1. Partial: the plan cannot block a merge, or the setting is unread.
2. Partial: a gated job is not required, which includes protection that requires only reviews, a 404 on protection and an empty rules list.
3. Present: CI on pull requests is present and every gated job is among the required checks.
4. Partial: no gated job exists, and a protection or a ruleset applies to the default branch.
5. Missing: no gated job exists, and the default branch has neither protection nor a ruleset.

Band 4's evidence names the workflow job, and for the merge block also the setting you read, by its path after the repo in backticks, such as `branches/main/protection` or `rules/branches/main`. A merge block that is partial because a gated job is not required names that job and the setting you read, even when it answered 404 or `[]`. One that is partial for the plan names the path that answered 403, with the reason in words.

Done when every layer has one verdict and evidence that names a file, script, hook, job or host setting.

## 6. Report

Print one table per band, headed `Band 1: local and fast checks`, `Band 2: the test pyramid`, `Band 3: analysis and supply chain` and `Band 4: CI quality gates`. Give each layer a row, named and ordered like this: Formatter, Linter, Type checker, Pre-commit hook; Unit tests, Integration tests, Contract tests, End-to-end tests; Static analysis, Dependency scanning; CI on pull requests, Merge block.

```
Band 1: local and fast checks

| Layer | Verdict | Evidence |
| --- | --- | --- |
| Formatter | present | `.prettierrc`, script `format:check`, job `lint` in `.github/workflows/ci.yml` |
| Linter | partial | `eslint.config.js` configures ESLint, and no script, hook or workflow runs it |

Band 2: the test pyramid

| Layer | Verdict | Evidence |
| --- | --- | --- |
| End-to-end tests | not applicable | a library: `package.json` names no `bin`, server or UI for a test to drive |

Band 4: CI quality gates

| Layer | Verdict | Evidence |
| --- | --- | --- |
| Merge block | partial | `branches/main/protection` requires no status check, so the merge does not wait for job `lint` in `.github/workflows/ci.yml` |
```

Name each file, script, hook or job in backticks, and say in a few words what it shows. A not-applicable row gives its reason in the evidence cell. When step 4 found a plan limit, print its line above the first table.

Done when the report holds the plan line when step 4 found a limit, then four tables and twelve rows, each with a verdict and its evidence, and the repo is as it was when the audit began.

## 7. Recommend

After the tables, print a `Recommendations` heading and one entry for each layer whose verdict is missing or partial, and none for a present or not-applicable layer. When no layer is missing or partial, print `Recommendations: none` instead.

Each entry is a number and the layer's name, over four labelled lines:

```
Recommendations

1. Contract tests
   - Add: a consumer test that holds the client to the provider's published schema
   - Example: Pact
   - Catches: a change to a response field that breaks a caller
   - Cost: more than an hour
```

- **Add** says what to add. For a partial layer it is the wiring: the script, hook step, CI step or host setting that makes the configured tool run. For a missing layer it is the check itself.
- **Example** is one tool that fits the stack from step 1. Recommend a layer, not a product: name a tool only as an example, and for a partial layer name the tool already configured.
- **Catches** is the kind of mistake the layer catches, in a few words.
- **Cost** is the rough effort for this repo, one of `minutes`, `an hour` or `more than an hour`:
  - `minutes`: the layer is partial, so its tool is configured and needs only wiring, or the layer is Dependency scanning or a Merge block that needs one step or setting. A Merge block that a plan limit stops is the exception, below.
  - `an hour`: a missing layer whose tool must be chosen and configured, and whose first run needs findings fixed or triaged: Formatter, Linter, Type checker, Static analysis, Pre-commit hook, CI on pull requests.
  - `more than an hour`: a missing test layer, since tests must be written: Unit tests, Integration tests, Contract tests, End-to-end tests. A Merge block that a plan limit stops is also here, since it needs a plan change.

Each example fits the language and CI system from step 1. The reference tools for a TypeScript repo on GitHub are Prettier, ESLint, `tsc`, Husky, Vitest, Pact, Playwright, Semgrep, OSV-Scanner and GitHub Actions, examples for that stack only. A shell repo gets `shfmt`, ShellCheck and Bats instead, never a tool that works only in another language. A CI step goes in the repo's own CI config, so a recommendation never names a CI system the repo does not use. A repo with no CI gets its host's own, such as GitHub Actions on GitHub or GitLab CI on GitLab.

Order the entries by cost, cheapest first. Within one cost, use this order of value, highest first: CI on pull requests, Dependency scanning, Merge block, Static analysis, Type checker, Linter, Unit tests, Integration tests, End-to-end tests, Contract tests, Pre-commit hook, Formatter.

Use band, layer and safety net as the opening paragraph defines them. Each entry is advice for the user to act on, and the audit changes nothing.

Done when each missing or partial layer has one entry with all four lines, no present or not-applicable layer has one, the entries run from the cheapest cost to the dearest, and the repo is as it was when the audit began.
