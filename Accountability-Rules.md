This page describes the rules that keep Paper Trail's record honest: four
guarantees the system never breaks, and six audit rules that catch common ways
public spending misleads. Reviewers can use it to understand a warning;
journalists, to see what the output supports; contributors, as the
specification.

Matching a promise to a press release looks easy until real public spending
gets involved. Contracts are cancelled after the good news is published,
budgets are amended mid-year, the work belongs to a different public body, or
a pothole repair is counted as climate adaptation.

## The four guarantees

These guarantees hold for every row at all times. A change that weakens any of
them isn't merged; see [[Contributing]].

1. Nothing enters the record without a person's decision. The pipeline only
   suggests: candidates, links, relationships, and asset owners. A commitment
   exists only because a person confirmed a candidate, and evidence counts only
   because a person accepted a link. In the code, only the review service writes
   decisions. In the database, the worker's login can't accept a candidate,
   accept a link, or create a commitment, and the worker refuses to start with
   a stronger login; see [[Database]].
2. Every claim has a receipt. Every candidate carries a page and a verbatim
   quote that Paper Trail found on that page; a candidate without a verified
   receipt can't be confirmed. Every piece of evidence carries its URL and the
   exact passage.
3. Reviewed rows are final. A rerun never rewrites evidence or links a person
   decided. The search skips decided sources, database triggers reject worker
   updates to reviewed rows, and `maintenance reset` deletes only machine
   output.
4. Status comes from the text. "Completed" on a trail means an accepted source
   says so. Paper Trail never infers anything from a passed deadline, and takes
   status only from evidence a person accepted as "direct evidence."
5. Done is a person's decision. A source that says "completed" can speak of one
   street out of ten, so no word in a text makes a promise done. A reviewer
   marks the whole promise; see [[How-It-Works]].

```mermaid
flowchart LR
    W["Worker<br/>machine output"] -->|"may insert"| S["candidates, evidence,<br/>links (unreviewed), money"]
    S --> H{"Person with<br/>the review key"}
    H -->|"only path"| R["commitments,<br/>accepted links"]
    W -.->|"database refuses"| R
```

## How the audit rules work

The six audit rules share three properties:

- They're deterministic: word lists and regular expressions, not a model. When
  a rule is wrong, you can see why and fix it.
- They read only the matched passage, never the whole document. A 100-page
  annual report contains every cue word somewhere.
- They only hint. A rule can add a warning, lower the suggested relationship,
  or add a finding to the trail, but it can't accept or reject anything.

The cue words live in the language profile in the database, not in the code.
`ml/lang.py` defines the profile's shape, and `maintenance profile import`
loads one. The examples on this page come from the Hungarian profile. The rules
are in `ml/accountability.py` (`PassageAuditor`, `FinancialAuditor`) and
`services/gazetteer.py` (`PlaceResolver`).

## 1. Umbrella contracts and split tenders

One framework contract can cover 45 streets, and one project can be split into
small contracts to stay under procurement thresholds. A matcher that pairs one
promise with one document misses both.

Paper Trail scans every passage for official IDs: Hungarian public procurement
numbers (`EKR` followed by 9 to 12 digits) and EU program codes (`VEKOP-…`,
`KEHOP-…`, `TOP-…`, `GINOP-…`, and others). Each ID becomes an implementation
artifact, and every passage that names it is attached to it in the
`artifact_evidence` table. One contract can then connect to many commitments,
and one commitment to many contracts. In the app, these IDs appear as gray
chips on a match.

## 2. Cancelled and amended contracts

A project can be budgeted and tendered, then cancelled or substantially
changed months later, while older evidence still says "under way."

Every passage gets a polarity:

| Polarity | Hungarian cues (examples) | Meaning |
|---|---|---|
| Affirmative | None of the below | The passage describes the work. |
| Amendment | *szerződésmódosítás* (contract amendment), *határidő-módosítás* (deadline change) | The work was changed. |
| Termination | *meghiúsult* (fell through), *eredménytelen* (unsuccessful tender), *felmondta* (terminated) | The work was cancelled. |

Termination outranks amendment. An amendment or termination also moves every
artifact the passage names from active to amended to terminated, and never
back.

The change then reaches every other passage that names the same artifact:

- Each gets a "Later amended or cancelled" warning, even evidence a reviewer
  accepted before the cancellation appeared.
- A flagged passage is never suggested above "related, but indirect."
- Accepted "direct evidence" that carries the warning stops counting
  toward the commitment's status, and the trail lists a finding that names it.
- A promise that a person marked as done stays marked, but its row and its
  "marked done" entry in the history carry `contract_changed`. The feed says it
  in words, and the picture for a shared link shows no result.
- A termination passage is never read as progress; its status is "unclear."

## 3. Budget states

A planned appropriation can be reported as money spent after mid-year
amendments removed it, or a press-release figure can stand in for audited
accounts.

Paper Trail parses each money figure with regular expressions, so "2,5 millió
Ft" becomes exactly 2,500,000 HUF. Cue words in the sentence give it one budget
state:

| State | Shown as | Typical source |
|---|---|---|
| `estimated_cost` | estimated cost | The strategy itself |
| `initial_appropriation` | budget appropriation | The budget decree (*költségvetési rendelet*), grant awards |
| `amended_appropriation` | amended appropriation | Mid-year amendments (*módosított előirányzat*) |
| `contracted_price` | contracted price | The signed contract |
| `actual_expenditure` | spent (final accounts) | The final accounts decree (*zárszámadás*) |
| `reported_expenditure` | reported spending, unverified | A report says it was paid, without an audit |

Paper Trail never adds or merges states, and never converts currencies. Amounts
below the profile's floor (10,000 HUF for Hungarian) are ignored as noise.

A commitment counts as financially executed only with an accepted
`actual_expenditure` figure or a signed technical handover record (*műszaki
átadás-átvételi jegyzőkönyv*). Anything less produces a finding, such as:

- "Spending is only reported, not confirmed by the final accounts."
- "Money was appropriated but no final accounts figure or completion
  certificate confirms it was spent."
- "2023: 12 000 000 HUF of the appropriation was not spent (38 000 000 of
  50 000 000)." This compares the latest appropriation with the final accounts,
  within the same year and currency.

## 4. Who owns the asset

A district doesn't own the water mains, the district heating network, or the
main roads. Searching only the district's sites would conclude "the district
never did it" when a utility did.

Each commitment has an asset owner. The possible owners are part of the
language profile: the Hungarian one names the district, the city government,
the water and heating utilities, and the national government. Paper Trail
suggests one from the wording when the commitment is confirmed, using cues such
as *vízmű* (waterworks), *távhő* (district heating), *fővárosi* (of the
capital), or *minisztérium* (ministry), with the profile's first owner as the
default. A cue counts only at the start of a word, so *önkormányzat*
(municipality) isn't read as *kormány* (government). A reviewer can change it
with **Asset owner**.

The search covers the registry's sources with no owner (the municipality's own
sites) plus the owner's sources, and adds the owner's name to queries on the
owner's sites. Ownership is data in the `official_sources` table. To add a
utility, run:

```sh
python -m paper_trail.maintenance source add https://www.vizmuvek.hu/hu/beruhazasok \
  --publisher "Fővárosi Vízművek" --jurisdiction public_utility_water
python -m paper_trail.maintenance source list
```

## 5. Parcel numbers and street names

The strategy says "Kálvária tér," while contracts and land records say
"36542/1 hrsz.," a land-registry parcel number. A semantic search can't tell
they're the same place.

A local gazetteer, the `places` table, holds the district's streets, squares,
and parks from OpenStreetMap (ODbL). Seed it once with
`scripts/ops/seed_gazetteer.py`. A known parcel number resolves to its street.
An unknown one is recorded as unconfirmed, with the first street the passage
names, for a person to check. Resolved street names join the passage's places,
which the matcher compares with the commitment's.

Hungarian parcel registers aren't open data, so the gazetteer's parcels grow
from the documents the pipeline reads. The worker can add unconfirmed places
but never confirm one.

## 6. Maintenance counted as climate action

Pothole repairs and burst-pipe fixes are sometimes counted as climate
adaptation. A passage with maintenance wording (*hibaelhárítás* (fault repair),
*csőtörés* (burst pipe), *kátyúzás* (pothole filling), *javítás* (repair)) and
no upgrade wording (*rekonstrukció*, *korszerűsítés* (modernization),
*felújítás* (renovation), *hőszigetelés* (insulation)) gets a "Maybe routine
maintenance" warning, and its suggestion is capped at "related, but
indirect."

## Evidence older than the strategy

A source published before the strategy's baseline year can only be background:
any "done" wording in it describes work from before the promise. The baseline
is `BASELINE_YEAR`; if that's unset, Paper Trail takes the earliest `/YYYY/MM/`
in a document URL. The link's reasons say so, for example "published 2019 —
predates the strategy, so it can only be context."

## Limits

The rules don't understand meaning, so these limits apply:

- A cancellation worded in a way the lists don't cover goes unflagged. That's
  why a person reviews every link.
- A gap means "no accepted evidence on the official sources searched," not
  "proven not done." The rules can't see documents the search never found.
- The rules are only as good as the language profile. A new country needs its
  own cue lists and ID patterns first.

## Next steps

See how warnings and findings look to a reviewer in [[Reviewing]], and where
these rows live and who may write them in [[Database]].
