# Set up one layer

Setup changes the repo, so it starts only when the user names the layer to add, such as `set up static analysis`. A recommendation is not approval. One layer gets one branch and one pull request. When the user names several, set up the first, then ask before the next.

Each step reads the audit's verdicts, so run the audit first when this conversation has none.

The merge block is a host setting, not a file, so steps 1 to 5 skip it. Follow [The merge block](#the-merge-block) instead.

## 1. Check the start

Take the named layer's verdict and recommendation from the audit. A present or not-applicable layer has nothing to set up, so say so and stop.

Each layer besides CI on pull requests runs in the workflow that runs on every pull request. When CI on pull requests is not present and the user named another layer, stop and offer to set up CI on pull requests first, since the named layer has no workflow to join.

Run `git status --porcelain`. When it prints anything, stop and name the files it lists, and say setup needs a clean worktree. Change nothing.

Read the repo's `AGENTS.md` and `CLAUDE.md`, and the docs they point to, for its conventions for branch names, commit messages, pull request bodies and the issue tracker. Follow them through every step below. Where the repo has none, use a `<type>/<slug>` branch such as `feat/static-analysis` and a plain commit message that names the layer.

Done when the layer is missing or partial, CI on pull requests is present or is the named layer, the worktree is clean, and you hold the repo's conventions or know it has none.

## 2. Cut the branch

The branch is cut from the default branch from step 4 of the audit. When the default branch tracks a remote branch, run `git fetch` for it and cut from the remote branch, so the setup starts from the latest commit. Otherwise cut from the local default branch.

Done when the new branch is checked out and holds no commit beyond the default branch.

## 3. Add the layer

Add the smallest change that makes the layer run: the tool from the recommendation's example unless the user named another, its config file only when the tool needs one, and the package script or dependency the repo's stack uses to run it. For a partial layer, the tool is configured already, so add only the wiring.

Wire the layer into the workflow that runs on every pull request, as a step in its gated job or a new job beside it, so the audit can read it as present. Add a new workflow only for the CI on pull requests layer itself. A band 1 layer also goes in the pre-commit hook when the repo has one.

The check lands at full strength: the tool's own defaults or its recommended rule set, every finding failing the run. Add the tool's settings as they come, and leave its rules, severities, thresholds and exit code as the tool sets them. A setup that needs `continue-on-error`, `allow_failure: true`, a `when: manual` job whose effective `allow_failure` is true, `|| true`, an `eslint-disable`, `nosemgrep` or `shellcheck disable` comment, a rule set to `off`, a lowered threshold such as `--audit-level`, or an excluded path that holds code is not a setup of this layer.

Done when the change runs the layer, is wired into CI, and loosens nothing.

## 4. Run it locally

Run the command the CI step runs, from the repo root. Green means it exits 0. Red means it reports findings and exits non-zero.

When the layer is red on the existing code, stop before you commit and show the findings: the count and each finding with its file, or the first twenty and the total when there are more. Then offer the three choices and wait for the user's choice:

1. Fix them in this pull request, when they are few and small.
2. File them as tickets in the repo's issue tracker.
3. Land with the tool's own baseline mechanism, which records today's findings so only new ones fail. Name it, such as ESLint's `--suppress-all` or Semgrep's `--baseline-commit`, or say the tool has none.

Once the user picks, do that choice's work on the branch: fix the findings, file the tickets or write the baseline. A baseline is the tool's own file or flag, and the pull request lists what it holds. Then run the command again. When it still reports a finding that is not filed as a ticket, the ones the choice was meant to clear included, show those findings and offer the three choices again.

When the tool cannot run locally, such as CodeQL, say why, and the pull request states that its first CI run is the result.

Done when the last run is green, or red only on findings filed as tickets, or the tool cannot run locally and the pull request will say its first CI run is the result.

## 5. Commit and open the pull request

Commit through the repo's own hooks, with the message its conventions give. Leave out `--no-verify`. When a hook fails, its failure is a finding: fix it or show it to the user, the same as a red run.

Push the branch and open the pull request against the default branch with the command for the host of the `origin` remote: `gh pr create --base <default branch> --title <title> --body-file <file>` on GitHub, or `glab mr create --target-branch <default branch> --title <title> --description "$(cat <file>)" --yes` on GitLab. Write the body to the repo's conventions, and give it:

- the layer, its band and the tool, and what runs it: the workflow job, and the hook when step 3 added one.
- a line that states the local run, `Local run: green` or `Local run: red`, followed by the command and its result in a few words, such as `Local run: green, semgrep scan --config p/typescript --error found 0 findings`. A red run names the choice the user picked and links the tickets or the baseline file. A tool that cannot run locally gets `Local run: not run, <reason>; its first CI run is the result`.

Done when one pull request is open for the layer, and you print its URL and the local run line. Running the audit again on the branch reports the layer present.

## The merge block

The merge block is a setting on the host. Changing it is outward-facing, since every pull request after it waits on the change. So it takes no branch, no commit and no pull request, and you make it only once the user approves the exact change. Naming the layer starts this section and is not approval, and approving a layer's pull request is not approval either.

1. **Check that it can be set.** Take the audit's band 4 rows. When step 4 of the audit found the plan limit on GitHub, stop and give the reason: the repo's plan or visibility cannot block a merge, and the protection read answered 403 with GitHub's message. The fix is a plan that supports it, such as GitHub Pro or Team for a private repo. Offer only that fix, though GitHub's message also offers making the repo public, which would expose its code. Make no write and show no change. When CI on pull requests is not present, there is no gated job for the merge to wait for, so stop and offer to set up CI on pull requests first. When the setting is unread, stop and name the read that failed. When a gated job's workflow state was unread or its workflow was missing from the host's workflow list, or the app that posts a gated job's check was unread, stop and name that read too, since a check the host never posts would block every merge once required.
2. **Show the exact change.** On GitHub it is a new ruleset on the default branch that requires each gated job the merge does not wait for yet. A ruleset adds to any branch protection already there and changes none of it. Write its body to a file outside the repo, so the worktree stays as it was:

   ```json
   {
     "name": "safety-net: required checks",
     "target": "branch",
     "enforcement": "active",
     "conditions": { "ref_name": { "include": ["~DEFAULT_BRANCH"], "exclude": [] } },
     "bypass_actors": [],
     "rules": [
       {
         "type": "required_status_checks",
         "parameters": {
           "strict_required_status_checks_policy": false,
           "required_status_checks": [{ "context": "<gated job's check name>", "integration_id": 15368 }]
         }
       }
     ]
   }
   ```

   Give each gated job one entry, with `context` set to the check name that step 4 of the audit matches it by, and `integration_id` set to the app that posts that check: 15368 for a GitHub Actions job, or the app id step 4 of the audit read for another CI system. The pin means no other app can pass the check. A check the CI posts as a commit status names no app, so its entry leaves `integration_id` out. Leave `bypass_actors` empty, since a bypass lets someone merge past the block. Print the command, `gh api --method POST repos/{owner}/{repo}/rulesets --input <file>`, and the file's whole content, and say in one sentence what changes, such as `the merge into main will wait for job test to pass`.

   On GitLab the change is the project's "Pipelines must succeed" setting, with "Skipped pipelines are considered successful" off. Print the command, `glab api --method PUT projects/<url-encoded path> -f only_allow_merge_if_pipeline_succeeds=true -f allow_merge_on_skipped_pipeline=false`, and say in one sentence what changes, such as `the merge into main will wait for the merge request pipeline to pass`.

   Then ask for approval of that change, and wait.
3. **Make the change.** When the user approves it, run the command shown once, with the same file on GitHub. When they ask for a different change, show the new one and wait again. When the write fails, show its error and stop, and never retry it with another change or a looser one.
4. **Confirm it.** On GitHub, read `rules/branches/<default branch>` back with `gh api --paginate`, and confirm each gated job is now among its required checks. On GitLab, read `glab api projects/<url-encoded path>` back and confirm `only_allow_merge_if_pipeline_succeeds` is `true` and `allow_merge_on_skipped_pipeline` is `false`. Then run the audit again, which reports the merge block present.

Done when the change was made after its own approval and the audit again reports the merge block present, or setup stopped with its reason and changed nothing.
