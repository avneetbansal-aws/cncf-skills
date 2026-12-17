# Common blocking states

Names and commands differ by project. Confirm against the target repository
before acting. Each row cites a project that documents the rule.

| Symptom | Likely cause | Fix | Source |
|---|---|---|---|
| DCO check fails | A commit has no `Signed-off-by` line | Replay the commits with `git commit -s` and force push, as the project describes | [KEDA CONTRIBUTING](https://github.com/kedacore/keda/blob/main/CONTRIBUTING.md), "Every commit needs to be signed" |
| CLA check fails | CLA not signed | Sign the CLA the project links | [Karpenter CONTRIBUTING](https://github.com/kubernetes-sigs/karpenter/blob/main/CONTRIBUTING.md) |
| Title check fails | PR title does not follow the project format | Edit the PR title in the Conventional Commits style, for example `fix:` or `docs:` | [ExternalDNS CONTRIBUTING](https://github.com/kubernetes-sigs/external-dns/blob/master/CONTRIBUTING.md), [Karpenter CONTRIBUTING](https://github.com/kubernetes-sigs/karpenter/blob/main/CONTRIBUTING.md) |
| Changelog item unchecked | No changelog file | Run `make new-changelog`, or comment `/kind changelog-not-required` | [Velero PR template](https://github.com/velero-io/velero/blob/main/.github/pull_request_template.md) |
| PR is not accepted | No approved, assigned issue | Ask a maintainer for assignment yourself; agents must not ask | [KEDA CONTRIBUTING](https://github.com/kedacore/keda/blob/main/CONTRIBUTING.md), Zero-spam policy |
| Docs requested | Behavior change without docs | Open the docs change in the place the project names | [KEDA CONTRIBUTING](https://github.com/kedacore/keda/blob/main/CONTRIBUTING.md); [Velero PR template](https://github.com/velero-io/velero/blob/main/.github/pull_request_template.md) |
| Local checks expected | Project requires them before the PR | Run the commands in the project's `AGENTS.md`, and do not skip them | [KEDA AGENTS.md](https://github.com/kedacore/keda/blob/main/AGENTS.md), [Karpenter AGENTS.md](https://github.com/kubernetes-sigs/karpenter/blob/main/AGENTS.md) |
| PR closed with no review | PR is not linked to a triaged issue | Open or find the issue, wait for a maintainer to triage it, then link it | [external-secrets process](https://github.com/external-secrets/external-secrets/blob/main/docs/contributing/process.md) |
| PR closed after opening | PR body dropped a heading from the PR template | Reopen with the full template filled in | [external-secrets workflow](https://github.com/external-secrets/external-secrets/blob/main/.github/workflows/pr-template-conformance.yml) |
