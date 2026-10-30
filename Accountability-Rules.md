Real governance has failure modes a naive "promise ↔ press release"
matcher misses. These rules close them. All of them are deterministic,
read the matched passage only, and **only add warnings or hints**: none
can accept anything. The code lives in `ml/accountability.py`
(`PassageAuditor`, `FinancialAuditor`) and `services/gazetteer.py`
(`PlaceResolver`).

## 1. Umbrella contracts and split tenders

**Risk.** One framework contract covers 45 streets, or a project is split
into small contracts below procurement thresholds. One-to-one linking
misses both.

**Rule.** Every passage is scanned for official ids: EKR procurement
numbers (`EKR001234562021`) and EU programme codes (`VEKOP-…`, `KEHOP-…`,
`TOP-…`). Each id becomes one **implementation artifact**, and every passage
that names it points to it (`artifact_evidence`). Commitments reach
artifacts through their evidence, so one contract connects to many
commitments and one commitment to many contracts. Chunk-level retrieval
finds a street name inside a 200-page framework annex.

## 2. Zombie tenders

**Risk.** A project is budgeted and procured, then the contract is
cancelled or materially amended months later. Old evidence keeps saying
"under way".

**Rule.** Every passage gets a **polarity**: `affirmative`, `amendment`
(*szerződésmódosítás*, *határidő-módosítás*, *átütemezés*) or
`termination` (*meghiúsult*, *felmondta*, *eredménytelen*). An amendment or
termination escalates the artifact's status (active → amended →
terminated, never back). Every other passage naming that artifact then
shows a **regression warning**, computed at read time so it also reaches
evidence a reviewer already accepted. Their automatic hints are capped,
and accepted direct-implementation evidence with a regression no longer
moves the commitment's status. A termination passage never counts as
progress.

## 3. Budget shell games

**Risk.** A planned appropriation is read as money spent, while mid-year
amendments quietly removed it.

**Rule.** Money figures are classified into budget states, in this order
of precedence:

| State | Typical source |
|---|---|
| `estimated_cost` | the strategy |
| `initial_appropriation` | the budget decree (and grant awards) |
| `amended_appropriation` | mid-year budget amendments |
| `contracted_price` | the signed contract (EKR, Üvegzseb disclosures) |
| `actual_expenditure` | the final accounts decree (*zárszámadás*) |
| `reported_expenditure` | a report says it was spent, **not verified** |

Kinds are never summed or merged. A commitment counts as **financially
executed** only with an accepted `actual_expenditure` figure or a signed
handover certificate (*műszaki átadás-átvételi jegyzőkönyv*). The trail
lists findings: appropriated but not proven spent, spending only
reported, and the unspent part of the latest appropriation per year and
currency. EUR and HUF stay separate.

## 4. Jurisdiction

**Risk.** A district doesn't own water mains, district heating or
arterial roads. Searching only the district's sites produces false gaps.

**Rule.** Each commitment has an `asset_owner_jurisdiction`
(`district_municipality`, `metropolitan_municipality`,
`public_utility_water`, `public_utility_heating`, `national_government`),
suggested from its wording at acceptance and changeable by the reviewer
(the "Asset owner" picker, `POST /api/commitments/{id}/jurisdiction`). The
evidence search covers registry sources without an owner (the
municipality's own) plus sources registered for that owner, and adds the
owner's name to those queries. Which domains belong to which owner is
**data in the `official_sources` table**, not code:

```sh
python -m paper_trail.maintenance source add https://www.vizmuvek.hu/hu/beruhazasok \
  --publisher "Fővárosi Vízművek" --jurisdiction public_utility_water
python -m paper_trail.maintenance source list
```

## 5. Parcel numbers vs street names

**Risk.** Strategies say "Kálvária tér"; contracts and land records say
"36542/1 hrsz.". Semantic search doesn't connect them.

**Rule.** A local gazetteer (`places`) holds the district's streets,
squares and parks from OpenStreetMap (ODbL), seeded once with
`scripts/ops/seed_gazetteer.py`. Parcel numbers found in passages resolve
to their street; an unknown parcel is recorded **unconfirmed** with the
street written next to it, for a person to confirm. Resolved street names
are added to the passage's locations, which the matcher compares with the
commitment's. Hungarian parcel registers are not open data, so the
parcel side grows from the sources the pipeline reads.

## 6. Maintenance posing as climate action

**Risk.** Pothole repairs or burst-pipe fixes counted as climate
adaptation.

**Rule.** Maintenance wording (*hibaelhárítás*, *csőtörés*, *kátyúzás*,
*karbantartás*) without any upgrade wording (*rekonstrukció*,
*energetikai korszerűsítés*, *vezetékcsere*, *zöldtető*) flags the passage
**maybe routine maintenance** and caps the hint at `related_but_indirect`.

## Where the cue words live

Cue lists are language knowledge and live in the language profile
(`ml/lang.py`, Hungarian and an English baseline). Deployment facts
(which sites, which owners, which streets) live in the database.
