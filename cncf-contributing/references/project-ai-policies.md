# AI and agent rules in CNCF projects

These rows come from the policies themselves, read on 2026-12-16. Links to
policies pin a commit where the CNCF TAG Developer Experience
[whitepaper](https://github.com/cncf/toc/blob/main/tags/tag-developer-experience/initiatives/state-of-ai-assisted-development/WHITEPAPER.md)
pinned one. Policies change, so read the current file in the target
repository before relying on a row.

| Project | Disclosure | Commit trailers and authorship | Who writes comments and PR text | Source |
|---|---|---|---|---|
| Linux Foundation baseline | Not required | Not addressed | Not addressed | [Generative AI Policy](https://www.linuxfoundation.org/legal/generative-ai) |
| Kubernetes | Required in the PR or issue description, for example "This PR was written in part with the assistance of generative AI" | Listing an AI tool as co-author, co-signing, or using `assisted-by` or `co-developed` trailers is not allowed | Large AI-generated PRs and AI-generated commit messages are not allowed. Replies to reviewers must not rely solely on AI tools | [Contributing to Kubernetes, AI Guidance](https://www.kubernetes.dev/docs/guide/contributing/) |
| OpenTelemetry | Asked when a significant part of a commit comes from a tool unchanged | `Assisted-by:` trailer with the model name is recommended | Discussion on issues and PRs is for humans. The Collector `AGENTS.md` tells agents not to write the PR description, to ask the user for each template section and use the answers verbatim, and not to tick the human-wrote checkbox | [GenAI policy](https://github.com/open-telemetry/community/blob/fb57b3c9f16bff2bde9174030b2fe2a607c2768c/policies/genai.md), [Collector AGENTS.md](https://github.com/open-telemetry/opentelemetry-collector/blob/78b98e74fdfd6cf55ee7ce7e1ebd842e8389bb51/AGENTS.md) |
| kcp | The human author is responsible for everything submitted | Contributions that attribute authorship or sign-off to an AI tool are not accepted. "There is no need to attribute your commit messages using `Assisted-by` markers" | Not addressed beyond author responsibility | [kcp contributing guide](https://github.com/kcp-dev/kcp/blob/ec4b44cf31a1c4bcb6d8a50726f798f0f4956214/docs/content/contributing/index.md) |
| Cilium | Expected for non-trivial submissions, with a description of the human review. Not needed for spell check or simple autocomplete | Not addressed | Substantially AI-written text on Slack or GitHub is not acceptable | [Cilium AI policy](https://github.com/cilium/community/blob/a09d07d88d6a4521d52ba21179a072b167a6b3a3/AI-POLICY.md) |
| Crossplane | No disclosure required | Agent attribution such as `Co-authored-by` is discouraged because it pollutes contributor statistics | Own PR and issue descriptions and replies, and own reviews. Blindly pasted generated text is unwelcome. Policy covers the `crossplane` and `crossplane-contrib` organizations | [AI_POLICY.md](https://github.com/crossplane/crossplane/blob/main/AI_POLICY.md) |
| OPA | Follow the Linux Foundation guidance | Not addressed | LLM output must not be used to answer maintainer comments or to generate PR and issue descriptions | [OPA contributing guide, AI Guidelines](https://github.com/open-policy-agent/opa/blob/a31eb820e4500721c68a730e1feb1f76faefcf07/docs/docs/contrib-code.md) |
| external-secrets | Not addressed | Not addressed | `AGENTS.md` says do not work on an issue that has the `triage/pending-triage` label, and ask the human to create the issue first | [AGENTS.md](https://github.com/external-secrets/external-secrets/blob/main/AGENTS.md) |
| KEDA (`kedacore/keda`) | Not addressed | Commits need a DCO `Signed-off-by` that matches the author | Agents must stop and tell the author to request assignment, and must not post comments asking to work on an issue or to be assigned | [CONTRIBUTING.md](https://github.com/kedacore/keda/blob/main/CONTRIBUTING.md), [AGENTS.md](https://github.com/kedacore/keda/blob/main/AGENTS.md) |

## What the rows show

- No two policies ask for the same disclosure. Kubernetes bans `assisted-by`
  trailers, OpenTelemetry recommends them, and kcp says they are not needed.
  Never copy a trailer from one project into another.
- The common rule is that a human is responsible for the change, has read all
  of it and can explain it. Kubernetes, kcp, Cilium, OPA and OpenTelemetry all
  say this in their own words.
- The rules on who writes comments are the ones agents most often break.
  Check them before drafting any reply.

## Projects with no AI section

KEDA's `CONTRIBUTING.md` sets agent rules without an AI policy section.
Karpenter, ExternalDNS and external-secrets have an `AGENTS.md` with build and
architecture guidance (external-secrets adds the triage rule above). In the whitepaper's maintainer survey, 57% of 185 respondents
(106) were not aware of an AI policy that applies to their project, so many
repositories will give no rule at all. Use the defaults in the "When the
project says nothing" section of `SKILL.md`.
