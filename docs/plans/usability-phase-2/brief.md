# Project Brief: LSF usability Phase 2 (evidence audit, then a first-visit usability pass)

**Date:** 2026-12-05
**Author:** Gustaf (via /intake, chain front door)
**Status:** Draft, intake in progress (the dossier check is being prepared at intake)
**Map:** `~/Projects/collab-audit/2026-11-26-cycle-case-study/runs/land-selection/MAP-2026-12-05.md` (read its CORRECTION section)

---

## 1. Project Goal

Make every claim in the 30 live "what living here asks of you" paragraphs traceable to a dossier line or an opened source, or fix it. Then make the site easy for a forming community on its first visit to go from landing to a region worth reading. All of it lands on a branch, ready for Gustaf's look, the working group and a deploy.

---

## 2. Stakeholders

**Who benefits:** forming communities seeking to belong to a place and help it flourish over 50–100 years. On a first visit they are not GIS-literate and arrive from a share link or press. Secondarily: the working group, whose public artifact gets more trustworthy.

**Who decides:** Gustaf (practitioner seat; the look gate is his alone). The Collective owns the site: working-group sign-off is a HUMAN GATE before any deploy, and Gustaf decides when it is satisfied.

**Who implements:** headless chain sessions (Opus), after an intake where Gustaf rules on the flagged dossier-check rows himself.

---

## 3. Constraints

**Time:** none defined. The run is queued behind 2 live chains (cap 2, Gustaf's call).

**Budget:** none defined. Opus only.

**Technical:**
- Canonical copy: `~/Projects/land-selection-framework` (public GitHub remote `gpalmgg/land-selection-framework`). `~/Projects/regen-community/land-selection-framework` is a FROZEN copy from 2026-05-27: never touch it.
- Vanilla JS static site plus 2 Vercel edge functions (`api/og.js`, `api/share.js`, which must stay on the edge runtime). The modular `src/` has CSS bundled by `scripts/bundle_css.mjs`. Builds are stamped with `node scripts/stamp_build.mjs --bump --write`. Region pages are regenerated with `node scripts/gen_region_pages.mjs`.
- Deploys are manual (`vercel deploy --prod` from `prototype/`). Vercel has no git link, so a push does not deploy. The chain works on a local branch, never pushes and never deploys.
- Tests: `node tests/run.mjs --strict`, `node --test tests/core`, `/usr/bin/python3 tests/e2e/run_all.py --port N --site DIR --suite ...`. The full gate is `bash upgrade-2026-10/verify/run_all_gates.sh --final`. `upgrade-2026-10/` is git-excluded, so it is missing from a worktree.
- Framework discipline (binding): no composite scoring, no rankings, native units, source + vintage + licence on every value, state + trajectory per criterion, and threshold sliders that filter and never weight.

**Dependencies:** Gustaf's verdicts on the flagged dossier-check rows (taken at intake, before launch). Working-group sign-off and deploy come after the run.

---

## 4. Success Criteria

- [ ] Each of the 30 regions has a claim table: every sentence of its live `asks` is split into claims, and each claim is S (dossier line), S-src (opened source) or fixed. No U, X or F row is left unresolved; J rows carry Gustaf's verdict.
- [ ] Gustaf's intake verdicts are applied to `prototype/data/region-depth.js` exactly as he gave them. A diff against live (`2ae3778`) shows only those changes plus re-verified fixes.
- [ ] Region pages, sitemap, llms.txt and the stamp are regenerated. `tests/run.mjs --strict` and `tests/core` pass, and the e2e suites that cover the drawer and region pages pass.
- [ ] A first-visit walk (desktop and 390px) gets from landing to a region's "asks" text in a few clicks. Every non-visual friction found is fixed (copy, flow order, accessibility, keyboard and focus, mobile hit areas, performance) with before/after evidence.
- [ ] Every visual change is staged behind the look gate: shown, not counted as done until Gustaf types "look ok".
- [ ] REVIEW.md shows both halves (trustworthy and findable) with evidence and ends at the gates: Gustaf's look, then the working group, then deploy.

---

## 5. Scope Boundaries

**In scope, must include:**
- An evidence audit of the `asks` paragraphs for all 30 regions in `prototype/data/region-depth.js` (including the 3 case-study regions and the 10 added in 2026-10), applying Gustaf's intake verdicts.
- Fixing flagged wording, with a re-check of every changed sentence against its dossier or source.
- A non-visual usability pass for a forming community on its first visit, on desktop and at 390px.
- Regenerating the derived files (region pages, sitemap, llms.txt, stamp) and running the test gates.

**Out of scope, explicitly excluded:**
- Any deploy, push or form submission. Contacting anyone (working group, nations, Andrew Alan).
- Visual or design changes counted as done without Gustaf's "look ok". No Catchment styling (river art, Fraunces, dark mode).
- Text in `land-standing.js`, `reciprocity.js`, `legal-pathway.js` and `bioregions.js` (read-only consistency reference only).
- `source-docs/` (immutable), credits and authorship lines, the r5 handoff draft.
- The Andrew Alan inbox (hazard layer, personal-draws lens, matchmaking): a separate session.
- The paused North America plan (RESUME.md), the LSF Region Report and Commons Ledger chains in regen-community.
- Adding regions, criteria or map layers.

---

## 6. Triage Recommendation

**Tier:** STANDARD

| Factor | Score | Notes |
|--------|-------|-------|
| Timing | normal | no deadline |
| Code State | brownfield | live site, modular src, test gates in place |
| Task Count | 4-20 | audit apply plus regen (2–3), usability fixes (4–8), review |
| Independence | sequential | audit first, then usability on the corrected text |
| Fidelity | critical | public site, real named communities, framework discipline |
| Cost | balanced | Opus only, prove every build |
| Deliverable Type | mixed | data/text plus code fixes |

**Recommended pipeline:** chain front door: plan mode → /ultimate-plan → /stress-test (plus /heartwood --malicious on the prompts) → approval → queued chain launch.

**Pre-work:** the dossier check at intake (5 checkers, then Gustaf's verdicts).

**Override:** None

---

## Taste anchors
- The ORIGINAL pre-upgrade look (paper palette, Spectral + Inter), restored 2026-10-08 after he rejected Catchment ("old look, keep new content"). Usability fixes work inside it.

## Facts only Gustaf knows
- Verdicts on the J rows (named nations, host communities, safety claims, normative stances) and on any X/U row whose fix changes meaning: taken at intake, recorded in `dossier-check/VERDICTS.md`.
- When working-group sign-off counts as given (after the run).

## Never
- Deploy, push, submit a signup form, or contact anyone.
- Count a visual change as done without his "look ok". Reintroduce Catchment styling.
- Scores, rankings or superlatives across regions; site-shopping words ("siting", "candidate", "shopping"); wording stronger than "checked against opened public sources".
- Change "unceded" wording (his option c), credits or authorship, `source-docs/` committed decisions, or anything in `~/Projects/regen-community/`.
- Put an unreproduced number on the page (gaps show as "not yet verified").

## The big jump
Trustworthy and findable: every claim in the 30 "asks" paragraphs traces to a dossier line or a source, or has been fixed, and a first-time visitor gets from landing to a region they care about in a few clicks on desktop and at 390px. Both are shown with evidence and wait for his look and his deploy.

---

_Brief generated by /intake. Next: plan mode → /ultimate-plan @docs/plans/usability-phase-2/brief.md_
