# Contributor Personas

Use these profiles to adjust which signals matter most after running the 4 gates in `SKILL.md`. Pick the persona that matches the user's goal (or ask if unclear).

---

## 1. Career / Frontier-Lab Builder
**Goal:** Build public credibility, get noticed by top labs/companies, and maximize resume/O-1 signal.

- **Weight highest:** Employer spread (`2c`), outsider merge rate (`2d`), infra/runtime depth (closer to serving/runtimes/evals than thin wrappers), and low PR swarm.
- **Extra check:** Inspect top 10 contributors' employers (`gh api users/<login> --jq '{company}'`). Look for engineers at target labs or companies.
- **Auto-reject if:** Outsider merge rate is 0%, or recent bugs routinely draw 2+ competing PRs within hours without a clear niche to own.

---

## 2. First-Time OSS Contributor
**Goal:** Land a clean first few PRs, learn real-world codebases, and build confidence.

- **Weight highest:** Local buildability (< 1 hr on your hardware), low outsider rejection rate (< 15%), friendly review tone, clear `CONTRIBUTING.md`/templates, and fresh unassigned `good first issue` items.
- **Extra check:** Read 5 recent closed-unmerged external PRs to verify maintainers give constructive feedback rather than silent closes.
- **Auto-reject if:** Requires specialized hardware (e.g. multi-GPU CUDA) you don't have, or stale bot closes PRs in <= 14 days.

---

## 3. Work-Aligned Contributor
**Goal:** Compound effort by contributing to an OSS stack already used at your day job.

- **Weight highest:** Stack overlap with work, external `feat:` vs `fix:` acceptance, CLA/license compatibility with employer OSS policy, and active maintenance.
- **Extra check:** Verify whether a CLA is required and whether maintainers accept bug fixes discovered from production usage.
- **Auto-reject if:** Archived, gated migration to internal repos, or CLA/license conflicts with employer policy.

---

## 4. Dependency Evaluator (Adopting at Work)
**Goal:** Decide whether a repo is safe to depend on in production (not necessarily to contribute code).

- **Weight highest:** Bus factor (top-author share < 50%, multiple active maintainers), backlog ratio (< 1.5), CI/release health, and low vendor-capture risk.
- **Extra check:** Check release cadence and whether critical bugs sit unaddressed across multiple releases.
- **Auto-reject if:** Single-maintainer spike with no recent releases, or issues disabled.
