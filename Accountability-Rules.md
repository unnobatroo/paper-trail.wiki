This page explains the rules that keep Paper Trail honest: the hard guarantees about human review, and the audit rules that catch the ways real public spending fools a naive "promise ↔ press release" matcher. It's for reviewers who want to know what a warning means, for journalists judging what the output can support, and for developers changing the rules.

**What you'll learn:** the four guarantees the system never breaks, and six audit rules: what risk each one closes, how it works, and what it can't do.

## The guarantees

These hold for every row, always. A change that weakens one won't be merged ([[Contributing]]).

1. **Nothing enters the public record without a human click.** The pipeline only *suggests*: candidates, links, relationships, owners. A commitment exists only because a person confirmed a candidate; evidence counts only because a person accepted a link. In code, only the review service writes decisions. In the database, the worker's login has no permission to accept a candidate, accept a link or create a commitment. The worker even checks this at startup and refuses to run with a more powerful login ([[Database]]).
2. **Receipts or nothing.** Every candidate carries a page and a verbatim quote that Paper Trail found on that page itself. A candidate without a verified receipt can't be confirmed. Every piece of evidence carries a URL and the exact passage.
3. **Reviewed rows are final.** Re-running a search never rewrites evidence or links a person has already decided on. The evidence search skips sources already decided for that commitment, and database triggers reject any worker update to a reviewed link or its evidence. `maintenance reset` deletes only machine output.
4. **Status comes from the text.** "Completed" means an accepted source says so. Paper Trail never infers progress from a deadline passing, and the trail only takes status from evidence a person accepted as direct implementation.

```mermaid
flowchart LR
    W["Worker<br/>machine output"] -->|"may insert"| S["candidates, evidence,<br/>links (unreviewed), money"]
    S --> H{"Person with<br/>the review key"}
    H -->|"only path"| R["commitments,<br/>accepted links"]
    W -.->|"database refuses"| R
```

## How the audit rules work

All six rules share three properties:

- **Deterministic.** Word lists and regular expressions, no model. A wrong rule is visible and fixable.
- **Passage only.** They read the matched passage, never the whole document. A 100-page annual report contains every cue word somewhere.
- **Hints, never decisions.** They add warnings, lower the machine's suggested relationship, or add findings to the trail. None of them can accept or reject anything. A reviewer can still accept a flagged passage.

The cue words live in the **language profile** in the database, not in the code (`ml/lang.py` defines the shape, `maintenance profile import` loads one). The examples below are from the Hungarian profile. The code is in `ml/accountability.py` (`PassageAuditor`, `FinancialAuditor`) and `services/gazetteer.py` (`PlaceResolver`).

## 1. Umbrella contracts and split tenders

**Risk.** One framework contract covers 45 streets, or a project is split into small contracts to stay below procurement thresholds. A one-promise-to-one-document matcher misses both.

**Rule.** Every passage is scanned for official ids using the profile's pattern: Hungarian public procurement numbers (`EKR` plus 9 to 12 digits) and EU programme codes (`VEKOP-…`, `KEHOP-…`, `TOP-…`, `GINOP-…` and others). Each id becomes one **implementation artifact**, and every passage naming it is attached to it (the `artifact_evidence` table). So one contract connects to many commitments, and one commitment to many contracts. Because search works on passages, a street name inside a 200-page framework annex can still be found.

**In the UI:** grey chips on a match card show the ids a passage names.

## 2. Zombie tenders

**Risk.** A project is budgeted and tendered, then the contract is cancelled or substantially changed months later. The old evidence keeps saying "under way".

**Rule.** Every passage gets a **polarity**:

| Polarity | Hungarian cues (examples) | Meaning |
|---|---|---|
| affirmative | (none of the below) | the passage describes the work |
| amendment | *szerződésmódosítás* (contract amendment), *határidő-módosítás* (deadline change) | the work was changed |
| termination | *meghiúsult* (fell through), *eredménytelen* (unsuccessful tender), *felmondta* (terminated) | the work was cancelled |

Termination beats amendment: amended-then-cancelled is cancelled. An amendment or termination **escalates** the status of every artifact the passage names: active → amended → terminated, never back.

Then:

- every *other* passage naming that artifact gets a **"Later amended or cancelled"** warning. It's computed when the evidence is read, so it also reaches evidence a reviewer accepted before the cancellation was found;
- flagged passages never get a machine suggestion above "related, but indirect";
- accepted direct-implementation evidence with that warning no longer moves the commitment's status, and the trail lists an audit finding naming it;
- a termination passage is never read as progress (its status hint is "unclear").

## 3. Budget shell games

**Risk.** A planned appropriation is reported as money spent, while mid-year amendments quietly removed it. Or a figure from a press release stands in for audited accounts.

**Rule.** Each money figure in a passage is parsed exactly (regular expressions, not a model: "2,5 millió Ft" is 2,500,000 HUF) and classified into one **budget state** by the cue words in its sentence:

| State | In the UI | Typical source |
|---|---|---|
| `estimated_cost` | estimated cost | the strategy itself |
| `initial_appropriation` | budget appropriation | the budget decree (*költségvetési rendelet*), grant awards |
| `amended_appropriation` | amended appropriation | mid-year budget amendments (*módosított előirányzat*) |
| `contracted_price` | contracted price | the signed contract |
| `actual_expenditure` | spent (final accounts) | the final accounts decree (*zárszámadás*) |
| `reported_expenditure` | reported spending, unverified | a report says it was paid, not audited |

States are **never summed or merged**, and currencies stay separate (EUR is never converted into HUF). Small local amounts under the profile's floor (10,000 HUF for Hungarian) are ignored as noise.

A commitment counts as **financially executed** only with an accepted `actual_expenditure` figure or a signed technical handover record (*műszaki átadás-átvételi jegyzőkönyv*). The trail lists findings such as:

- "Spending is only reported, not confirmed by the final accounts."
- "Money was appropriated but no final accounts figure or completion certificate confirms it was spent."
- "2023: 12 000 000 HUF of the appropriation was not spent (38 000 000 of 50 000 000)." (latest appropriation vs final accounts, same year and currency only)

## 4. Jurisdiction: who owns the asset

**Risk.** A district doesn't own the water mains, the district heating network or the main roads. Searching only the district's websites produces false gaps: "the district never did it", when the utility did.

**Rule.** Each commitment has an **asset owner**: `district_municipality`, `metropolitan_municipality`, `public_utility_water`, `public_utility_heating` or `national_government`. It's suggested from the wording when the commitment is confirmed (cues such as *vízmű* (waterworks), *távhő* (district heating), *fővárosi* (of the capital), *minisztérium* (ministry); otherwise the district), and the reviewer can change it with the *Asset owner* picker.

The evidence search then covers the registry sources with no owner (the municipality's own, searched for everything) plus the sources registered for that owner, and adds the owner's name to the queries on the owner's sites. Which domains belong to which owner is **data in the `official_sources` table**, not code:

```sh
python -m paper_trail.maintenance source add https://www.vizmuvek.hu/hu/beruhazasok \
  --publisher "Fővárosi Vízművek" --jurisdiction public_utility_water
python -m paper_trail.maintenance source list
```

## 5. Parcel numbers versus street names

**Risk.** The strategy says "Kálvária tér"; contracts and land records say "36542/1 hrsz." (a land-registry parcel number). Semantic search doesn't connect the two.

**Rule.** A local **gazetteer** (the `places` table) holds the district's streets, squares and parks from OpenStreetMap (ODbL), seeded once with `scripts/ops/seed_gazetteer.py`. When a passage contains a parcel number:

- a known parcel resolves to its street;
- an unknown parcel is recorded **unconfirmed**, together with the first street named in the same passage, for a person to check later.

Resolved street names are added to the passage's places, which the matcher compares with the commitment's. Hungarian parcel registers aren't open data, so the parcel side grows from the documents the pipeline reads. The worker can only add unconfirmed places, never confirm one.

## 6. Maintenance posing as climate action

**Risk.** Pothole repairs or burst-pipe fixes counted as climate adaptation.

**Rule.** Maintenance wording (*hibaelhárítás* (fault repair), *csőtörés* (burst pipe), *kátyúzás* (pothole filling), *javítás* (repair)) **without** any upgrade wording (*rekonstrukció*, *korszerűsítés* (modernisation), *felújítás* (renovation), *hőszigetelés* (insulation)) flags the passage **"Maybe routine maintenance"** and caps the machine's suggestion at "related, but indirect".

## One more: evidence older than the strategy

A source published before the strategy's baseline year (`BASELINE_YEAR`, otherwise guessed from the earliest `/YYYY/MM/` in a document URL) can only be **background**: its "done" talk describes work from before the promise. The link's reasons say so ("published 2019 — predates the strategy, so it can only be context").

## What these rules can't do

- They can't read meaning. A cancellation phrased in words not on the list goes unflagged; that's why a person reviews every link.
- They can't see documents the search didn't find. A gap means "no accepted evidence on the searched official sources", not "proven not done".
- They're only as good as the language profile. A new country needs its own cue lists and id patterns.

## Next

- What the reviewer sees for each warning: [[Reviewing]].
- Where these rows live and who may write them: [[Database]].
