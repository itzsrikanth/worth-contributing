---
name: worth-contributing
description: Evaluate whether an open-source repository is worth contributing to before investing time. Measures contribution surface, community health, field heat, and capture risk. Use when choosing a repo or project to contribute to, evaluating whether a "hot" repo is actually open, comparing candidate projects, or deciding where to build public credibility.
---

# Worth Contributing

Decide whether a repo will reward your time **before** you spend a weekend on it.

**Core principle: popularity is not permission.** Stars measure attention. They say nothing about whether you can get in.

---

## Run this first (5 minutes)

```bash
R=owner/repo
SINCE=$(date -u -v-30d +%Y-%m-%d 2>/dev/null || date -u -d '30 days ago' +%Y-%m-%d)

# 1. Is contribution even enabled?
gh api repos/$R --jq '{stars:.stargazers_count, forks:.forks_count, issues_on:.has_issues,
  archived:.archived, open_issues:.open_issues_count, pushed:.pushed_at, license:.license.spdx_id}'

# 2. Merge throughput + WHO is merging (the decisive check)
gh api "search/issues?q=repo:$R+is:pr+is:merged+merged:>=$SINCE&per_page=100" \
  --jq '{merged_30d:.total_count, distinct_authors:([.items[].user.login]|unique|length)}'

# 3. Maintainer concentration
gh api "repos/$R/contributors?per_page=10" --jq '.[] | "\(.contributions)\t\(.login)"'

# 4. Are good-first-issues real or decorative?
gh api "search/issues?q=repo:$R+is:open+is:issue+label:%22good+first+issue%22&sort=created&order=desc&per_page=10" \
  --jq '.items[] | "\(.created_at[0:10])  assignee=\(.assignee.login // "NONE")  \(.title[0:60])"'
```

---

## The four gates

Fail any gate → walk away. Don't rationalize.

### Gate 1 — Is the door open at all?

| Signal | Reject if |
|---|---|
| `has_issues` | `false` — it's a code drop, not a project |
| `archived` | `true` |
| Merged PRs / 30d | `0` |
| Last push | > 90 days ago |

### Gate 2 — Author diversity ⚠️ THE GATE PEOPLE SKIP

**Never use merge count alone.** A repo can merge 700 PRs a month and be closed to you if all 700 came from 14 employees. Diversity has four independent dimensions — check all four, they disagree often.

```bash
# 2a+2b+2d in one call
gh api "search/issues?q=repo:$R+is:pr+is:merged+merged:>=$SINCE&sort=updated&order=desc&per_page=100" \
  --jq '([.items[].user.login]|unique|length) as $d | "distinct=\($d) of \(.items|length)",
        ([.items[].user.login]|group_by(.)|map({u:.[0],n:length})|sort_by(-.n)|.[0:8]|.[]|"  \(.n)\t\(.u)"),
        "--- outsider mix ---",
        ([.items[].author_association]|group_by(.)|map("\(.[0])=\(length)")|join("  "))'
```

**2a · Distinct authors**

| Count | Read |
|---|---|
| < 10 | Company/solo project. You are unpaid labour. **Reject.** |
| 10–20 | Staff-dominated. Learn here, don't bet a career here. |
| 20–40 | Healthy. |
| > 40 | Genuinely open community. **Target this.** |

**2b · Concentration — top author's share of recent merges**

| Share | Read |
|---|---|
| > 50% | One person's project. You'll be a guest. |
| 25–50% | Lead-driven but real. Workable. |
| < 20% | Flat, distributed. Best. |

Author *count* and *concentration* can disagree. Check both: 18 authors where one holds 57% is a very different repo from 18 authors evenly spread.

**2c · Employer spread** — `gh api users/<login> --jq '{company,location}'` on the top 8.

| Distinct employers | Read |
|---|---|
| 1 | Not a community — a payroll with a public URL. |
| 2–3 | One vendor plus friends. |
| 4+ | Real cross-industry project. Best hiring network. |

**2d · Outsider merge rate — the most direct signal available** ⭐

GitHub stamps every PR with `author_association`. `CONTRIBUTOR` / `FIRST_TIME_CONTRIBUTOR` means someone with no write access — *someone like you*.

| CONTRIBUTOR share of recent merges | Read |
|---|---|
| 0% | Outsiders do not land here. **Auto-reject.** |
| 1–15% | Possible but hard. |
| > 20% | Outsiders routinely land. **Strong buy.** |

This single number cuts through stars, funding, and vibes. Run it before anything else if you're short on time.

### Gate 2.5 — Contributor curve shape

- **Flat** (`911, 840, 611, 566, 480…`) → distributed community ✅
- **Cliff** (`3914, 1423, 1092`, then employees) → one company's product ❌
- **Single spike** (`959`, then `16, 15`) → one person's work ❌

### Gate 3 — Normalise heat by size

**Merges per 1,000 stars** = `merged_30d ÷ (stars ÷ 1000)`

| Value | Read |
|---|---|
| < 1 | Famous and closed. The classic trap. |
| 1–5 | Mature/cooling, or heavily gatekept. |
| 5–20 | Workable. |
| > 20 | Actively absorbing outside work. |

Also compare **current stars/day** against **lifetime stars/day** (`stars ÷ days_since_created`). Current far below lifetime = decaying, you're arriving late.

### Gate 4 — Is the field hot *now*?

Heat is a property of the field, not the repo. Check 3–5 peers in the same category:
- Peers all cooling → the category is over regardless of this repo.
- One repo hot, peers dead → possible capture in progress; check who shipped recently.
- **7+ well-funded competitors** → crowded, company-dominated. Expect to be out-resourced.

---

## Traps with names

**Abandoned enthusiasm.** Forks ≥ stars *plus* zero recent merges. Lots of people started; nobody finished; nobody is merging. Looks like a builder community, is a graveyard. *Always pair the forks signal with merge velocity.*

**The decorative label.** `good first issue` is marketing, not commitment. Verify: are they recent, unassigned, and does the repo actually merge? 17 labelled issues + 1 merge/month = a trap.

**The code drop.** Huge stars, issues disabled, zero merges. Read it to learn; you will never build a credential there. Knowledge converts to capital **only if you publish** your analysis.

**Payroll velocity.** High merges, low distinct authors. Covered in Gate 2 — the single most common misread.

**The gated migration.** Public repo goes quiet while work moves to `*-team`, `*-internal`, or `residency-*` repos. The field didn't die; the *open* part did. Check the parent org's repos sorted by `pushed`.

**Vendor capture.** A problem goes viral, and within 3–6 months a major vendor ships the canonical tool. Check whether NVIDIA/Google/Microsoft/Snyk/Cisco already shipped in this space.

**Benchmark theatre.** Stars driven by a launch post, not usage. Check whether anything *depends* on it.

**PR swarm (issue race).** Simple open bug issues attract 2–5 competing PRs within hours (often from automated agents), and good PRs get closed as `superseded`. Sample 3–5 recent bug issues with `gh pr list --repo $R --state open --search "<issue#>"`. If multiple PRs race each issue, stop picking from public issues — use the tool, find your own bug, and open the PR directly.

---

## Then check friendliness (do this before writing code)

- **Rejection rate (all PRs vs. outsiders).** `is:pr is:unmerged is:closed` vs `is:merged` over 90 days. Check both overall and specifically for `CONTRIBUTOR` / `FIRST_TIME_CONTRIBUTOR` PRs so internal staff/bot merges don't mask a high outsider rejection rate. Under 10% = welcoming. Over 40% = they engage then discard; expensive.
- **PR competition per issue (duplicate PR density).** Sample 3–5 recent open bug issues for competing PRs (`gh pr list --repo $R --state open --search "<issue#>"`) and check how often closed-unmerged PRs are marked superseded/duplicate. 0–1 PR per issue = fair odds. 2+ competing PRs per issue = crowded; bring your own bug + PR directly instead of picking public issues.
- **External `feat:` vs `fix:` mix.** Inspect titles of recent merged outsider PRs. If outsiders only land small `fix:` / `docs:` PRs and zero `feat:` PRs, get maintainer buy-in on an issue before building a feature. Pair this with overall `feat:` vs `fix:` pace to tell maintenance-mode repos (low `feat:`, steady `fix:`) apart from high-churn repos (high `feat:` + high `fix:`).
- **Backlog ratio.** Open PRs ÷ merges-per-90d. Under 1.0 = keeping up. Over 3.0 = your PR will sit.
- **Time to first human maintainer review.** Distinguish automated bot reviews from an actual maintainer response (and check whether first-time fork CI sits waiting for manual approval). Open a trivial doc PR and measure. > 2 weeks = deprioritised.
- **Rejection tone.** Read 5 closed-unmerged PRs. Explained, or silently closed?
- **`CONTRIBUTING.md`, PR/issue templates, `Makefile`, pre-commit.** Their presence predicts whether your PR gets merged or bikeshedded. Check `.github/` as a directory — per-file 404s are unreliable.
- **CI on your target hardware.** `gh api repos/$R/actions/runs`. If CI only covers NVIDIA and you have AMD, you cannot validate your own work.
- **CLA required?** Adds friction and may conflict with your employer.
- **Stale bot aggression.** Auto-closing after 14 days means slow contributors never land.
- **Can you build and test locally in under an hour?** If not, throughput stays near zero.

---

## Scorecard

| Factor | Weight | 0 | 1 | 2 |
|---|---|---|---|---|
| Issues enabled + active | ×3 | no | stale | yes |
| **2a** Distinct authors | ×3 | <10 | 10–20 | >20 |
| **2b** Top-author share | ×3 | >50% | 25–50% | <25% |
| **2c** Employer spread | ×2 | 1 | 2–3 | 4+ |
| **2d** Outsider merge rate | ×4 | 0% | 1–15% | >20% |
| Merges per 1k★ | ×3 | <1 | 1–5 | >5 |
| Field heat (peers) | ×2 | cooling | mixed | hot |
| Rejection rate + backlog | ×2 | >40% / >3.0 | mid | <10% / <1.0 |
| Local build + docs/templates | ×2 | none | painful | yes |
| Real good-first-issues | ×1 | none | stale | fresh |

Max 50. **≥ 35 commit · 22–34 trial one PR · < 22 walk away.**

**Auto-reject** if *Outsider merge rate* = 0% or *Distinct authors* = 0, regardless of total.

---

## Personas

Different contributors optimize for different outcomes. After running the 4 gates, apply the matching profile from [`references/personas.md`](references/personas.md):

- **Career / Frontier-Lab Builder** — prioritizes employer spread, outsider merge rate, infra depth, and low PR swarm.
- **First-Time OSS Contributor** — prioritizes local buildability, low rejection rate, friendly review tone, and fresh good-first-issues.
- **Work-Aligned Contributor** — prioritizes stack overlap, CLA/license compatibility, and external `feat:`/`fix:` acceptance.
- **Dependency Evaluator** — prioritizes bus factor, backlog ratio, and release/CI health.

---

## Rules of thumb

1. Popularity is not permission.
2. Check who merges, never how many merges.
3. `author_association: CONTRIBUTOR` is the cheapest truth in the whole check. Run it first.
4. Author count and concentration disagree often — 18 authors where one holds 57% is not 18 authors.
5. Forks without merges = abandoned enthusiasm.
6. A label is a claim; a merge is evidence.
7. If the top contributors share one employer, you are not joining a community.
8. A low rejection rate beats a high merge rate. It means they finish what they start with you.
9. Read the code drop, publish the analysis — that's how reading becomes credential.
10. Heat decays in months. Re-run this check before every new commitment.
11. Prefer the #2 project in a hot category over the #1 — same field heat, far better odds of mattering.
12. Where contributors *went* is a better career signal than where the repo ranks. Check their current employers.
13. Check PR competition per issue. If recent bugs attract 2+ competing PRs within hours, stop hunting public issues — use the tool, find your own bug, and open the PR directly.
