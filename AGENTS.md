# Working on cncf-skills

This repo holds [Agent Skills](https://agentskills.io/specification) for
contributing to CNCF projects. Each skill is `skills/<name>/SKILL.md`, with
long reference material in `skills/<name>/references/`.

## Scope: CNCF-wide only

These skills are the common base. Individual projects build on them with their
own skills, such as
[kubernetes-skills](https://github.com/stmcginnis/kubernetes-skills), which
extend, narrow, or override what is here.

- Only add rules that hold for every CNCF project. A rule that comes from one
  project's guide belongs in that project's skills.
- Where projects differ (CLA or DCO, default branch, review bots, labels, AI-use
  policy), don't pick one. Tell the agent to check the target repo's
  `AGENTS.md`, `CONTRIBUTING.md`, and PR template, and to follow the project
  when it disagrees with these skills.
- Write each skill so a project skill can replace or add to a section without
  contradicting the rest: one topic per section, with headings a project skill
  can refer to.
- Nothing specific to one company or employer.

## Rules for skills

- Frontmatter uses only fields from the Agent Skills spec: `name`,
  `description`, `license`, `compatibility`, `metadata`. Tool-specific fields
  such as `allowed-tools` or `when_to_use` are ignored by other tools and
  rejected by claude.ai uploads.
- `name` is lowercase letters, digits, and single hyphens, at most 64
  characters, and matches the directory name. Names start with `cncf-`.
- `description` is at most 1024 characters and says what the skill covers and
  when to use it. Agents choose skills from this text alone.
- Keep `SKILL.md` under 500 lines. Move tables and long lists to
  `references/` and link them with a relative path.
- Each skill must make sense when installed alone. Refer to other skills by
  name, not by path.
- Every rule comes from an upstream source: the
  [CNCF contributor docs](https://contribute.cncf.io/contributors/) or a
  linked CNCF repo such as [cncf/mentoring](https://github.com/cncf/mentoring).
  Link the source. Don't add rules from memory or general practice.

Prose is plain, imperative, and specific.

## Checks

```sh
for d in skills/*/; do uvx --from skills-ref agentskills validate "$d"; done   # spec validation
claude plugin validate .                                                   # Claude plugin manifests
```

CI runs both on every pull request.

## Adding a skill

1. Create `skills/cncf-<topic>/SKILL.md`.
2. Add a row to the skill table in `README.md`.
3. Run the checks.

The plugin manifests in `.claude-plugin/` pick up every directory under
`skills/` automatically.
