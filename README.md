# worth-contributing

An Agent Skill that evaluates whether an open-source repository is actually worth contributing to **before** you invest a weekend on it.

**Core principle: popularity is not permission.** Stars measure attention — they say nothing about whether outsiders can land PRs.

## What it checks

Using read-only `gh` CLI queries, the skill runs a structured 4-gate check and 50-point scorecard:

1. **Gate 1 — Is the door open?** Issues enabled, archive status, recent push activity, and 30-day merge throughput.
2. **Gate 2 — Author diversity:** Distinct authors, top-author concentration, employer spread, contributor curve shape, and **outsider merge rate** (`author_association: CONTRIBUTOR` / `FIRST_TIME_CONTRIBUTOR`).
3. **Gate 3 — Heat normalized by size:** Merges per 1,000 stars and current vs. lifetime star velocity.
4. **Gate 4 — Field heat & capture risk:** Peer comparison, vendor capture, gated migrations, and common OSS traps (*abandoned enthusiasm*, *decorative labels*, *payroll velocity*, *benchmark theatre*).
5. **Friendliness & DX:** Overall and outsider rejection rates, PR competition per issue (duplicate PR density), external `feat:` vs `fix:` mix, PR backlog ratio, time to first human review, review tone, CI coverage, CLA requirements, and local buildability.
6. **Persona presets ([`references/personas.md`](references/personas.md)):** Tailors weighting and deal-breakers for *Career / Frontier-Lab Builders*, *First-Time OSS Contributors*, *Work-Aligned Contributors*, and *Dependency Evaluators*.

## Prerequisites

- [GitHub CLI (`gh`)](https://cli.github.com/) installed and authenticated (`gh auth status`).

## Installation

### Via `skills` CLI

```bash
npx skills add itzsrikanth/worth-contributing
```

### Manual installation

Clone or copy `SKILL.md` into your agent's skills directory:

| Tool | Project Path | Global Path |
|---|---|---|
| Claude Code | `.claude/skills/worth-contributing/` | `~/.claude/skills/worth-contributing/` |
| Codex / Antigravity | `.agents/skills/worth-contributing/` | `~/.agents/skills/worth-contributing/` |
| Cursor | `.cursor/skills/worth-contributing/` | `~/.cursor/skills/worth-contributing/` |
| Gemini CLI | `.gemini/skills/worth-contributing/` | `~/.gemini/skills/worth-contributing/` |

## Usage

Ask your coding agent:

- *"Is `owner/repo` worth contributing to?"*
- *"Compare `org/repo-a` and `org/repo-b` for my next OSS contribution."*
- *"Evaluate whether this trending repo actually merges outside PRs."*

## License

MIT — see [LICENSE](LICENSE).
