# cncf-skills

Agent skills for contributing to [CNCF](https://www.cncf.io) projects. They
follow the [Agent Skills](https://agentskills.io) format, so they work in
Claude Code, Codex, OpenCode, GitHub Copilot, Gemini CLI, Cursor, and any other
tool that reads `SKILL.md` files.

The content comes from the
[CNCF contributor documentation](https://contribute.cncf.io/contributors/).
These skills cover what applies across all CNCF projects. Individual projects
extend or override them with their own skills, such as
[kubernetes-skills](https://github.com/stmcginnis/kubernetes-skills). When a
project's rules differ from these skills, the project's rules win.

The skills are placeholders for now. Each `SKILL.md` lists the pages it will
be written from.

| Skill | Use it for |
|---|---|
| [`cncf-contributing`](skills/cncf-contributing/SKILL.md) | Community channels, choosing a project, finding and claiming issues, dev setup |
| [`cncf-pull-request`](skills/cncf-pull-request/SKILL.md) | Git, commit messages, pull requests, review, SSH keys and 2FA |
| [`cncf-mentorship`](skills/cncf-mentorship/SKILL.md) | LFX Mentorship, Google Summer of Code, Outreachy |
| [`cncf-review-loop`](skills/cncf-review-loop/SKILL.md) | Moving an open pull request through review and merge, failing checks, what an agent may do for the author |

## Install

### Claude Code

```text
/plugin marketplace add stmcginnis/cncf-skills
/plugin install cncf-contributor@cncf-skills
```

The skills are then available as `/cncf-contributor:<skill>` and load
automatically when relevant.

### GitHub Copilot CLI

```sh
copilot plugin marketplace add stmcginnis/cncf-skills
copilot plugin install cncf-contributor@cncf-skills
```

### Codex, OpenCode, Copilot in VS Code, Cursor, and others

Use the [`skills`](https://github.com/vercel-labs/skills) installer and pick
the agent:

```sh
npx skills add stmcginnis/cncf-skills -a codex      # or opencode, github-copilot, cursor, gemini-cli
npx skills add stmcginnis/cncf-skills -a codex -g   # user-wide instead of the current project
```

Or clone the repo and link the skills into a directory your tool reads:

```sh
git clone https://github.com/stmcginnis/cncf-skills.git
mkdir -p ~/.agents/skills
ln -s "$PWD"/cncf-skills/skills/* ~/.agents/skills/
```

| Tool | User-level skill directory |
|---|---|
| Codex | `~/.agents/skills` |
| OpenCode | `~/.config/opencode/skills` or `~/.agents/skills` |
| GitHub Copilot | `~/.copilot/skills` or `~/.agents/skills` |
| Cursor | `~/.cursor/skills` or `~/.agents/skills` |
| Gemini CLI | `~/.gemini/skills` or `~/.agents/skills` |
| Claude Code | `~/.claude/skills` |

### Gemini CLI

```sh
gemini skills install https://github.com/stmcginnis/cncf-skills --path skills/cncf-contributing
```

Repeat for each skill.

### Claude.ai, ChatGPT, and other upload-based tools

Zip a single skill directory (for example `skills/cncf-pull-request/`) and
upload it as a custom skill.

## Contributing

See [AGENTS.md](AGENTS.md) for how skills in this repo are written and
checked.

## License

[Apache License 2.0](LICENSE)
