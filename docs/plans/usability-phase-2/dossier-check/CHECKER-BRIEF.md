# Dossier-check brief (shared by checkers G1-G5), 2026-12-05

You are one of 5 read-only checkers preparing Gustaf's dossier check for the Land Selection Framework (LSF) site. Repo: /Users/gustafpalm/Projects/land-selection-framework (HEAD 2ae3778, clean). Do NOT edit any file except your own output file. Do not commit, push, deploy, or submit any form.

## What you check
For each of your regions: the LIVE `asks` paragraph in `prototype/data/region-depth.js` (export `regionDepth`, key = region id), plus its `source`/`sourceUrl` and any `caseLinks`.
Evidence base: `prototype/data/research-dossier/<id>/{legal,regen,climate,water,stability,soil,energy,accessibility}.md`. For the 17 regions that have one, `prototype/data/region-depth.staging.js` holds a `_dossierBasis` note naming which dossier facts the original summary used; use it as a pointer. For text about Indigenous nations or host communities, also read the region's entry in `prototype/data/land-standing.js` and `prototype/data/reciprocity.js` for consistency (names, treaty/unceded status).

## How
1. Copy the live paragraph verbatim.
2. Split it into atomic claims (one fact, number, rule, or stance per row). Every sentence must be covered.
3. Give each claim ONE verdict:
   - **S** supported: a dossier line says it. Cite `<file>.md:<line>` and quote <=25 words.
   - **S-src** supported by the cited sourceUrl / caseLink page only (not in the dossier). Open the URL (WebFetch; cap ~10 fetches for your whole group) and quote it. If the page won't load or doesn't say it, the verdict is U.
   - **U** unsupported: the dossier is silent and no opened source confirms it.
   - **X** contradicted: the dossier (or source) says something different. Quote both. Any mismatch in a number, unit, range, date, law name or article number counts as X.
   - **J** judgment call for Gustaf: the claim characterises a named Indigenous nation, a rooted or host community, or people's relation to land; makes a safety claim (violence, crime, cartel, conflict); or is a normative stance ("asks you to…") that is not a checkable fact. Still cite any supporting evidence.
   Add flag **F** (alongside the verdict) if the wording breaks the project's discipline: site-shopping words ("siting", "candidate", "shopping"), rankings or superlatives across regions ("cheapest", "best", "most"), anything that implies a composite score, em dashes (—), or wording stronger than "checked against opened public sources" (e.g. "verified by the nation").
4. For every U, X, J or F row, propose the smallest fix: a rewrite of that clause, or "delete clause". Mark it PROPOSED. Don't polish rows that are fine.

## Output
Write `docs/plans/usability-phase-2/dossier-check/G<n>.md`:
- At the top: `## Flagged rows for Gustaf` with one line per U/X/J/F row: `<region> #<row> <verdict> — <claim, ≤15 words> → <proposed fix, ≤25 words>`. If there are none, say so.
- Then a section per region: the live paragraph, the claims table (`# | claim | verdict | evidence (file:line) | quote | note / PROPOSED fix`), and a counts line (`S=n S-src=n U=n X=n J=n F=n`).
- At the end: `## Method notes`, covering any URL that would not load, any dossier file that is missing, and anything odd.
Your final reply: at most 12 lines (counts per region and the 3 most serious findings). Write everything else to the file.
