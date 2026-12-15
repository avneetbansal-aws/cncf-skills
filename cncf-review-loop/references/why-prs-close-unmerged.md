# Why PRs close without merging: a count from four CNCF projects

This file backs three rules in the skill with counts from public data. It is a
small descriptive count, not a benchmark. The script and raw data are in the
`study/` folder of the working copy and can be rerun with `gh`.

## Method

- Scope: the most recent closed PRs that were not merged, taken from
  `kedacore/keda`, `kubernetes-sigs/karpenter`, `kubernetes-sigs/external-dns`
  and `velero-io/velero`. Up to 400 closed PRs per repository were scanned and up
  to 100 unmerged ones kept. Closing dates run from 2026-05-27 to 2026-12-14.
- Totals: 359 unmerged PRs, of which 83 were opened by bots (excluded) and 276 by
  people (keda 58, karpenter 85, external-dns 75, velero 58). The Velero window
  holds only 69 unmerged PRs in the 400 scanned.
- Labels come from simple rules on PR fields and comment text, so they are
  approximate. One PR can carry several labels. "CI failing at close" means a
  check was failing when the PR closed, not that the failure caused the closure.
- The PR author is not classified as human or agent. The studies cited below
  cover agent PRs, and this count covers all PRs.
- The duplicate rule was checked by hand on 24 PRs. About 18 were true
  duplicates or superseded PRs, so treat the duplicate count as a lower bound
  with roughly 70% precision.

## Counts (276 PRs opened by people)

| Label | Count | Share |
|---|---|---|
| A check was failing at close | 79 | 29% |
| No issue linked or referenced | 91 | 33% |
| No response from any person other than the author | 70 | 25% |
| Duplicate of, or superseded by, another PR | 24 | 9% |
| Closed through the stale lifecycle | 23 | 8% |
| Draft at close | 47 | 17% |
| CLA missing | 13 | 5% |
| DCO failing | 1 | under 1% |
| No label from these rules | 63 | 23% |

Per repository, the share with no response from a person other than the author
was: keda 8 of 58, karpenter 46 of 85, external-dns 6 of 75, velero 10 of 58.

## What the skill takes from it

- Failing checks at close and duplicates appear in the same studies of agent
  PRs, where failing tests and an earlier PR for the same issue are named as the
  most common causes of non-integration
  ([arXiv 2602.00164](https://arxiv.org/html/2602.00164v1)). The skill therefore
  adds a search for existing PRs before starting, and runs the project's local
  checks before pushing.
- A third of the PRs referenced no issue, and KEDA rejects PRs without an
  approved, assigned issue. The skill checks the claiming rule before any code.
- In Karpenter, 46 of 85 closed PRs never received a response from a person
  other than the author. The skill tells the author to use the project's listed
  working group or Slack channel instead of waiting.
- DCO failures were rare at close (1), so the skill keeps DCO as a quick fix and
  not as a main risk.

## Related studies

- Reviewer engagement correlates most strongly with integration, and force
  pushes and large changes correlate with lower merge odds
  ([arXiv 2602.19441](https://arxiv.org/html/2602.19441)). These are
  correlations, so the skill does not forbid force pushes.
- PRs reviewed only by code review bots merged less often than PRs with human
  reviewers (45.20% against 68.37%)
  ([arXiv 2604.03196](https://arxiv.org/html/2604.03196v1)). The skill says to
  treat a bot review as a check, not as the reviewer.
