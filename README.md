# Nathan's shared skills

Skills Nathan Staab shares, for Claude Code, Codex, Cursor and the other agents the [`skills`](https://skills.sh/) CLI supports.

This repository is generated. The next publish overwrites any change made here.

## Install

```sh
npx skills add nstaab1/nathans-skills-shared
```

## Catalog

| Skill | Description | Requires |
| --- | --- | --- |
| [`safety-net`](skills/engineering/safety-net) | Audit a repo's safety net: report each layer of bands 1 to 4 (local and fast checks, the test pyramid, analysis and supply chain, CI quality gates) as present, partial, missing or not applicable, with the file that shows it, then recommend what to add for each missing or partial layer, cheapest first. Sets up one layer the user names on its own branch and pull request. Use when the user wants a repo's checks audited, asks what automated checks a repo has, asks which layers it lacks, or asks to add a layer. | nothing |

## Setup

None of these skills requires another skill.

## Licence

MIT, see [LICENSE](LICENSE). [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) lists the skills derived from other people's work.
