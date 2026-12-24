# INEC Election Results Calculator & Integrity Monitor

Production-ready, dependency-free Python system that:

1. **Calculates** results only from records whose `source_url`/`sheet_url` are
   allow-listed official INEC HTTPS URLs (exact hosts only: INEC/IReV
   portal hosts plus the current IReV sheet-storage hosts
   `irev-results.lon1.digitaloceanspaces.com` and
   `inc-s3-cache.incportals.com`; the lapsed `inecelectionresults.net`
   is deliberately rejected).
2. **Declares provisionally**: reports a provisional leader from available data,
   and a *projected* winner only when reporting is complete or the leader is
   mathematically uncatchable **and** the constitutional spread test is met.
   Only INEC and its Returning Officers can legally declare a winner.
3. **Monitors** official pages for availability and content-hash changes, and
   flags integrity anomalies for human verification.

> IReV publishes scanned polling-unit result sheets (Form EC8A), not a public
> structured vote API. This system therefore snapshots official pages/sheets
> by SHA-256 and ingests verified transcriptions/OCR output of those official
> sheets in CSV/JSON, rejecting any record not sourced to an official URL.
> Never present demo data as official: the bundled sample is labelled
> `DEMO-NOT-OFFICIAL`.

## Winner rules implemented

- **Presidential**: highest votes + at least 25% in the required spread.
  Default `fct_as_state`: ≥25% in at least 25 of the 36 states + FCT.
  Alternative `--spread-rule 24_states_plus_fct`: ≥25% in ≥24 states and FCT.
  Both counts are always shown, because the FCT point has been litigated.
- **Governorship**: highest votes + ≥25% in at least two-thirds of LGAs
  present in the data.
- **Other offices**: plurality.

## Manipulation / integrity detection

Alerts (flags for verification, **not proof** of manipulation):

- votes exceeding accredited voters; total cast exceeding accredited
  (overvoting); accredited exceeding registered;
- candidate votes not summing to valid votes; valid + rejected ≠ total cast;
- inconsistent polling-unit fields; duplicate PU/candidate conflicts;
- records deleted, votes changed, or source-sheet hash changed between
  official snapshots/batches;
- turnout statistical outliers within a state (robust MAD, ≥20 PUs);
- official page unreachable/blocked, or page content hash changed.
- Every ingest/monitor event is written to a SHA-256 hash-chained audit log
  (`verify-audit`).

## Run

```bash
cd inec-election-monitor
python3 -m pip install -e .          # or: PYTHONPATH=src
inec-monitor --db data.sqlite3 ingest data/sample-format-DEMO-NOT-OFFICIAL.csv
inec-monitor --db data.sqlite3 calculate --office presidential --expected-pus 176846
inec-monitor --db data.sqlite3 anomalies
inec-monitor --db data.sqlite3 monitor https://www.inecnigeria.org/ https://irev.inecnigeria.org/
inec-monitor --db data.sqlite3 verify-audit
INEC_MONITOR_ADMIN_TOKEN='long-random-token' \
  inec-monitor --db data.sqlite3 serve --host 127.0.0.1 --port 8000
```

Dashboard: `http://127.0.0.1:8000/` · API: `/health`, `/api/summary`,
`/api/history`, `/api/anomalies`, `/api/snapshots`, `/api/records` (raw PU
records, latest batch); authenticated `POST /api/ingest`, `POST /api/extract`,
`POST /api/monitor/run` (Bearer token).

## PU raw extraction

`extract-pu` normalises structured raw polling-unit data actually present in
an official payload — JSON (including JSON embedded in IReV HTML pages),
HTML tables, or CSV transcription/OCR output — into per-candidate PU
records with provenance (`source_url`, payload SHA-256, `observed_at`).
Field aliases are recognised (e.g. `polling_unit_code`, `votes_obtained`);
PU context (state/LGA/ward/accredited/registered/valid/rejected/cast)
propagates to candidate rows; exact duplicates are removed, conflicting
figures for the same PU/candidate are kept and counted for anomaly
detection, and official EC8A sheet links found in HTML are reported.
Nothing is invented: rows without a vote count are skipped and counted.

```bash
# From an official URL (snapshotted + hash-audited), ingest as a batch:
inec-monitor --db data.sqlite3 extract-pu https://irev.inecnigeria.org/<pu-page> \
  --election-id 2027-presidential --ingest
# From a local raw file (official source URL required):
inec-monitor --db data.sqlite3 extract-pu raw-pu.json \
  --source-url https://irev.inecnigeria.org/<pu-page> \
  --election-id 2027-presidential --out extracted.json
```

Regenerate the GitHub Pages page (charts use embedded history data, so they
render without `/api/*`): `inec-monitor export-static static/index.html`.

## 2023 presidential PU proof batch — Bayelsa

One state first (Bayelsa, smallest by polling units: 2,244 PUs, 8 LGAs,
105 wards; 2,166 uploaded to IReV = 96.52%, 78 not uploaded). The proof
batch (`src/inec_monitor/proof_batch.py`, report at
`data/bayelsa-2023-presidential-proof-batch.json`, dashboard section,
`/api/proof-batch`) inventories the state, sets the INEC-declared Bayelsa
totals as the reconciliation target (valid 165,325; PDP 68,818, LP
49,975, APC 42,572, NNPP 540, other 14 parties 3,420), and enforces the
acceptance rule: a PU figure is accepted only with an allow-listed
official sheet URL + SHA-256, two independent readings agreeing exactly
on all 18 parties and PU fields, and reconciling arithmetic. Anything
else is quarantined with its conflicts and never totalled — including
third-party transcriptions, which are used only to locate sheets. Two
located Yenagoa sheets (06/08/01/034, 06/08/05/028) are quarantined
because their readings conflict. No PU figure has passed verification
yet, so the provisional batch total is empty.

```bash
inec-monitor proof-batch                       # inventory + status report
inec-monitor proof-batch transcriptions.json   # validate candidate PUs
```

Docker:

```bash
INEC_MONITOR_ADMIN_TOKEN='long-random-token' docker compose up --build -d
```

Schedule monitoring (cron example, every 5 minutes during collation):

```cron
*/5 * * * * cd /opt/inec-election-monitor && inec-monitor --db /data/inec.sqlite3 monitor https://www.inecnigeria.org/ https://irev.inecnigeria.org/ >> /var/log/inec-monitor.log 2>&1
```

## Input format

CSV/JSON rows: `election_id, office, state, lga, ward, pu_code, candidate,
party, votes, accredited_voters, registered_voters, valid_votes,
rejected_votes, total_cast, source_url, sheet_url, source_sha256,
observed_at`. Polling-unit-level fields repeat on each candidate row.
Transcribe/OCR each EC8A sheet twice (independent double entry) and only
ingest rows that agree; keep `source_sha256` as the hash of the official
sheet image so later sheet substitution is detectable.

## Visualisations & analytics (past + present)

- **Past**: INEC-declared presidential totals for 2015, 2019 and 2023
  (`/api/history`; 2023 = all 18 candidates from INEC's official
  declaration, *Report of the 2023 General Election* Annexure 2 p.418,
  inecnigeria.org — smaller 14 sum to 648,474, reconciling to valid votes;
  collected PVCs 87,209,007) — vote-share bars/donuts, states won, 25% spread (2023),
  turnout/register/votes-cast trends, winner votes & share, rejected-ballot
  share, margins and top-two share, party-share grouped bars, 100%-stacked
  vote-share composition, winner-vs-runner-up, competitiveness (top-two vs
  rest), accreditation-vs-turnout, valid-vs-rejected, non-voters,
  between-election change, winner-as-%-of-registered, election timeline (2015→present, present marked provisional), party share slope comparison, turnout-vs-non-voters stacked bars, states-won comparison, and per-election
  participation funnels (registered → accredited → cast → valid), absolute
  candidate votes and candidate share of registered voters. Historical comparison only; never mixed
  into live totals.
- **Present**: live provisional KPIs, candidate share bars/donut, schematic state tile-grid map (36 states + FCT, provisional leader per tile), ranked state-leader bars, turnout and polling-unit-coverage gauges, states won,
  25% spread progress, geopolitical-zone totals, coverage/turnout/
  accreditation/rejected analytics and a state-leaders table, all from
  available official data (`analytics` in `/api/summary`).
- **Bayelsa proof batch**: PU upload-coverage donut (2,166/2,244 uploaded, 0 verified), PUs-by-LGA bars, INEC-declared vote-share donut (reconciliation target) and turnout funnel.
- Charts are dependency-free inline SVG/CSS (no CDN). `static/index.html`
  is a self-contained export (history embedded; present section awaiting
  official feed) for GitHub Pages-style hosting.

## Tests

```bash
python3 -m pytest -q
```

## Production notes

- Put the dashboard behind HTTPS/reverse proxy; keep the admin token secret;
  back up the SQLite file and audit chain; monitor `/health`.
- Respect INEC site terms/rate limits: poll politely (minutes, not seconds),
  cache snapshots, and do not attempt to bypass access controls/CAPTCHAs.
- A page-hash change can be legitimate (new uploads); always diff and verify
  against the signed EC8A sheet before alleging manipulation.
