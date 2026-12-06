# RateNest — independent review of current tools against the gap register
**Reviewer:** Claude · **Date:** 2026-12-06 · **Scope:** the four existing calculators (`calculator.mjs`, `project-pricing-calculator.mjs`, `retainer-pricing-calculator.mjs`, `per-word-rate-calculator.mjs`) and their page copy, checked against `docs/COMPETITIVE-GAP-AND-DISTRIBUTION-REGISTER-2026-12-06.md`.
**Method:** read the pure-logic modules and the page copy on `main`-based branch `research/distribution-and-competitive-gap-20261206`; ran `node --test` (100/100) and `node scripts/check-site.mjs` (all passed); ran the same job through each calculator with a script. The live site was **not** reachable from this session, so nothing below is a live-site observation. No competitor was re-researched. **No site code was changed by this review.**

## 1. What is consistent (verified by running the code)
| Check | Result |
|---|---|
| Fee model on client price (hourly, project, per-word) | All three gross up by 1 ÷ (1 − fee). Same job, 20 h × $60, 10% fee: hourly adjusted rate $66.6667/hr (×20 = $1,333.33); project quote $1,333.34 (rounded up to a whole cent, retained $1,200.01). The one-cent gap is the project tool's deliberate minor-unit rounding, not a formula conflict. |
| Platform fee never hard-coded | True in all three; the percentage is user-entered, default 0 (guarded by `check-site.mjs`). |
| Fee caps | 50% in all three tools; buffer cap 100% in hourly and project. |
| Per-word fee direction | Net = gross × (1 − fee); the required-rate target uses the same gross-up (`goal × hours ÷ (words × keep)`). Example: 1,500 words × $0.20, 6 h, 10% fee ⇒ $300 gross, $270 net, $45.00/hr. |
| Realised-rate scenario | Already present: project has "actual hours" (PR #65), retainer has "expected hours". The register's P1 "scope-overrun / actual-hours" item is therefore **not a gap**; only the hourly page lacks it and it does not apply there. |
| Fixed payout fee | Already present in the project tool (percentage on the client-paid quote + one fixed fee, integer minor units). The register's FreelancerPilot row lists fee-aware quoting as a gap to assess; for the **forward** quote it is already built. |

## 2. Real inconsistencies found
**A. "Effective hourly rate" is not defined on one basis across tools** (register P1, confirmed).
- *Project:* retained quote ÷ hours, **including direct expenses**. 20 h × $60, 0% buffer, $150 expenses ⇒ **$67.50/hr, higher than the $60 the user entered.** The page discloses this ("includes direct expenses, so it is not the same as your labour rate or profit") but the headline number still reads as earnings.
- *Retainer:* retainer ÷ reserved hours, **before fees**. The tool has no fee field and the FAQ says no fee is applied. Example: a $1,200 retainer (20 h × $60) shows $60.00/hr; if it were paid through a platform keeping 10%, the freelancer would receive $1,080, i.e. $54.00/hr (1,200 × 0.9 ÷ 20), and the tool cannot show that.
- *Per-word:* net-of-fee fee ÷ total hours; no expense concept.
- Consequence: a freelancer who moves a job between tools gets three different "effective rates" for the same economics. This undercuts the positioning the register proposes ("test whether the work actually paid what you expected").

**B. "Buffer" means two different things.** Hourly: a profit/safety margin on the whole rate (`rate × (1 + b)`). Project: an uncertainty allowance on **labour only**, not on expenses (the page says "labour-only"). Same word family, different base and intent.

**C. Retainer cannot express platform or payment fees**, while hourly, project and per-word can. A retainer paid through a platform shows a rate the user will not receive.

**D. Small and acceptable:** percentage-fee decimals are limited to 3 places in the project tool but unrestricted in hourly and per-word; day/week equivalents on the hourly page always assume 8 h/day and 40 h/week (documented in code, worth one visible sentence).

## 3. Recommendations (assessment only — none is authorised by this document)
Each needs the value gate in `docs/VALUE-BEFORE-PUBLISHING.md` before work starts. None is a new page, so the 2026-12-24 "no new similar pages" gate does not apply, but the same small-tested-PR rule does.

| Priority | Change | Why / evidence | Risk |
|---|---|---|---|
| P1 | State, in one sentence under each effective-rate figure, what it includes ("after your entered fees, includes expenses" / "before fees"). Copy only. | Finding A; removes the misleading read without touching any number. | Static default numbers and `check-site.mjs` text checks must be updated together. |
| P1 | Project tool: add a second line "Effective rate on labour only = (quote − expenses) ÷ hours" ($60.00 in the default case). | Finding A; this is the figure that answers "did it pay what I expected". Keep the existing $67.50 line. | Changes a verified ground-truth output; needs a new static check and owner-visible change note. |
| P2 | Retainer: optional fee % (blank/0 by default), same gross-up as hourly, effective rate shown after fees. | Finding C; reuse `applyAdjustments`-style logic, no new fee constants. | Scope creep if demand is unproven; assess search intent first. |
| P2 | Rename or caption the two buffers ("profit buffer on the rate" vs "uncertainty allowance on labour"). | Finding B. | Copy only. |
| P3 | Project reverse mode "client budget → effective rate / hours available". | The genuine remaining part of the FreelancerPilot gap; per-word already has `hoursAvailable`. | New input surface; do only if P1 items land and show value. |

## 4. Corrections to the PR #131 record
- The register's research-limitation sentence said 16 direct + four others; the table has 21 rows (15 "Direct page reviewed", 6 others). Corrected in this branch.
- The hand-off said "CI: no checks appeared". Both "Unit tests and site checks" and "Cloudflare Pages" had completed successfully on the branch head.
- The 2026-12-06 open-request row had been inserted above the table header and rendered as stray text; and a blank line already broke the table after the 2026-11-07 row, detaching seven older rows. Both fixed; the completed request was removed from the table.

## 5. Not verified
Live rendering of any page, screen-reader behaviour, Safari/Firefox, and every competitor claim in the register (taken as the partner's desk research; not re-opened here).
