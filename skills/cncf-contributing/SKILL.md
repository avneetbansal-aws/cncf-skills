---
name: cncf-contributing
description: Ground rules for starting to contribute to any CNCF project, covering where to find the project's own rules, AI and coding-agent policy, DCO or CLA sign-off, fork and branch setup, finding and claiming an issue, and when a change needs a proposal. Use before starting work in a CNCF project repo, when setting up a fork, or when unsure what the project allows an AI agent to do.
license: Apache-2.0
---
# Contributing to CNCF projects

Every project is slightly different
([FAQ](https://contribute.cncf.io/contributors/faq/)). Read the target
repository's rules first. They win over this skill. Related skills:
`cncf-pull-request` (commits and PR text) and `cncf-review-loop` (review and
merge).

## 1. Find the rules

Read these on the default branch, not a PR branch or fork:

1. `AGENTS.md`, `CLAUDE.md`, `.github/copilot-instructions.md` or an AI policy
   file: rules for coding agents.
2. `CONTRIBUTING.md` and the project website's contributor pages. A short
   file often only points to `docs/`. Follow the pointer.
3. `.github/pull_request_template.md`, `GOVERNANCE.md`, `OWNERS`,
   `CODEOWNERS`.
4. The Code of Conduct. Most projects use the
   [CNCF Code of Conduct](https://github.com/cncf/foundation/blob/main/code-of-conduct.md).

Rules belong to a repository, not an organization. Find the default branch
instead of assuming `main`:
`gh repo view <org>/<repo> --json defaultBranchRef --jq .defaultBranchRef.name`.

If the project documents little, infer its norms from recent merged PRs and tell
the author which points are inferred.

## 2. AI use

The most specific policy wins: the project's, then the Linux Foundation's.

- The [Linux Foundation Generative AI Policy](https://www.linuxfoundation.org/legal/generative-ai)
  allows AI-generated content. The contributor checks that the tool's terms do
  not conflict with the project's license, and that any third-party material
  has permission and attribution. An employer may have stricter rules.
- Read the project's own policy before writing a commit message or PR
  description. Projects differ on disclosure, trailers and who writes replies.
- If the project says nothing: the human author reads the full diff, runs the
  checks and can explain every change. Disclose AI use in one plain sentence in
  the PR description. Do not name an AI tool as author, co-author or signer.
  Show the author any comment before it is posted.

## 3. Sign-off

Check the guide for which one applies.

- **DCO:** a `Signed-off-by:` line on every commit (`git commit -s`), with
  name and email matching the commit author
  ([DCO](https://developercertificate.org/)).
- **CLA:** a bot comments on the first PR with a signing link. For Kubernetes
  conventions see the [CLA guide](https://github.com/kubernetes/community/blob/main/CLA.md).

Signing is the author's own act. Do not sign for them. Tell them what is
missing and where to do it.

## 4. Fork and branch

1. Fork the repository and clone the fork.
2. Add the original repository as the `upstream` remote.
3. Branch from the project's default branch.
4. Push the branch to the fork and open the PR from there
   ([GitHub docs](https://docs.github.com/en/get-started/exploring-projects-on-github/contributing-to-a-project)).

Enable 2FA on the GitHub account
([FAQ](https://contribute.cncf.io/contributors/faq/)).

## 5. Find and claim an issue

1. Look for `good first issue` and `help wanted` labels, or use
   [CLOTributor](https://clotributor.dev/).
2. Check for an assignee, recent comments and an open PR on the issue:
   `gh pr list --state all --search "<issue number>"`.
3. Comment that you would like to work on it and wait for a maintainer.
4. Do not open a PR without commenting first, and do not hold several issues at
   once ([FAQ](https://contribute.cncf.io/contributors/faq/)).

Some projects require an approved, assigned issue before any PR. If the guide
says the author must request assignment, tell the author. Do not post the
request.

## 6. Proposals and scope

Look for `designs/`, `proposals/`, `rfcs/` or a section in `CONTRIBUTING.md`.
If the project has none and the change is large, ask in the issue first. Keep
the change inside the issue. Start small, with one PR at a time.

## 7. Where to ask

Use the channels the guide or README lists: Slack, a mailing list or community
meetings. If none are listed, ask in the issue.

## 8. Tell the author

Say which rules you found and where, which you inferred, and what the author
must do personally: sign the CLA, request assignment, claim the issue, write
replies to maintainers. If a rule is not documented, say so.
