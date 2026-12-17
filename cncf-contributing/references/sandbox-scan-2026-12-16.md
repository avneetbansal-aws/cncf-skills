# What CNCF project repositories document (scan of 2026-12-16)

A read-only scan of the 240 project repositories on the
[CNCF landscape](https://github.com/cncf/landscape/blob/master/landscape.yml)
that have a GitHub repository: 161 sandbox, 38 incubating and 41 graduated. One
listed project has no GitHub repository. The scan lists files in the repository
root, `.github/`, `docs/` and `.github/workflows/`, and reads `CONTRIBUTING`. It
checks the presence of a file, not its quality, and it does not see rules kept
in Slack, on a website or in another repository.

| Check | Sandbox | Incubating | Graduated |
|---|---|---|---|
| Contributing guide (CONTRIBUTING file, or a docs or root development page) | 141/161 (88%) | 33/38 (87%) | 40/41 (98%) |
| Pull request template | 113/161 (70%) | 26/38 (68%) | 33/41 (80%) |
| Proposal or design folder | 53/161 (33%) | 11/38 (29%) | 13/41 (32%) |
| DCO signal (workflow, `dco.yml`, `DCO` file or text in CONTRIBUTING) | 90/161 (56%) | 18/38 (47%) | 24/41 (59%) |
| CLA signal | 13/161 (8%) | 1/38 (3%) | 1/41 (2%) |
| Agent file (`AGENTS.md`, `CLAUDE.md` or `copilot-instructions.md`) | 75/161 (47%) | 21/38 (55%) | 23/41 (56%) |
| AI policy file | 5/161 (3%) | 4/38 (11%) | 2/41 (5%) |
| Any AI or agent guidance (agent file, AI policy file or AI text in CONTRIBUTING) | 82/161 (51%) | 23/38 (61%) | 27/41 (66%) |

## What the scan shows

- Almost every repository has some contributor guide (91% of sandbox repositories
  once an organization-level `CONTRIBUTING` is counted). Only 5 of 240 have no
  guide, no agent file and no PR template.
- The gap is AI and agent guidance. Half of the sandbox repositories (79 of 161)
  say nothing about coding agents, and only 5 have an AI policy file. This is the
  case the "When the project says nothing" defaults in `SKILL.md` cover.
- Two thirds of sandbox repositories have no proposal folder, so
  "check whether the change needs a proposal" usually ends in "ask in the issue".
- Many guides are short pointers: 24 of 161 sandbox `CONTRIBUTING` files are 30
  lines or fewer, and some only link to `docs/`. Follow the link.

The script (`scan.py`) and the per-repository results (`scan.jsonl`) are not part
of this skill. The author can add them to the repository on request. The scan
needs only `gh` and a copy of `landscape.yml`.
