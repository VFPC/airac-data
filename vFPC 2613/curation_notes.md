# AIRAC 2613 curation notes (production)

Production run, VFP-473. The rehearsal record is
`vFPC-Hub\data\local\scratch_cycles\vFPC 2613\curation_notes.md`; its
decisions are repeated here as they are applied.

## Sources

Fetched 2026-12-24 with `python -m src fetch --cycle 2613 --skip-sct`.

- **Sector file: `UK_2026_13.sct` from VATSIM-UK UK-Sector-File release
  `2026/13`** (published 2026-12-23 21:59 UTC, asset `UK_2026_13.zip`),
  SHA-256 `26A1AC4F4D19633BB0B486B6DBF68394F43FD31CF4658F78BFB485FA2EDCCD00`.
  The fetcher's usual source, the `uk-controller-pack` release, had not been
  published (newest `2026_12`). Rather than carry `UK_2026_12.sct` forward on
  Christmas Eve with no date for the pack, the fetch ran with `--skip-sct` and
  the carried-forward file was replaced by the UK-Sector-File one (Janet,
  2026-12-24). The repo is the source the pack is built from; the pack is
  what controllers load. For 2612 the two files differed only in the build-date
  comment line.
- SRD workbook: `UK and Ireland SRD_24 December 2026_Excel and Notes Version 2.xlsx`.
- RAD workbook: `RAD_2613_v1_13.xlsx`.
- `in.json` copied from `airac-data\vFPC 2612\in.json`.
- Irish ENR 4.4 (HTML and `EI_ENR_4_4_EN.pdf`) not available: AirNav returned
  404 for the 2026-12-24 AIRAC, as on 2026-12-21.
- Untouched NATS export: `Routes.csv.pristine-nats-export.20261224-092519.bak`.

- NATS sector XML: `EG_LAC_PC_SECTOR_DS_FULL_20261126.xml` (SHA-256 checked),
  the rehearsal's download. On 2026-12-24 the NATS page lists only
  `..._20270218` (effective AIRAC 2702), so the 20261126 file is the one in
  force for 2613. Designator set unchanged (130) in both; alias review skipped.

## AIP files

All five regenerated (AIRAC 2026-12-24): 1,222 segments, 464 airspace layers,
54 navaids, 1,555 restricted areas, 116 airports. Content identical to the
rehearsal apart from metadata. `enr44_points.json`: 1,066 points.

## in.json changes

`in.json.pre-2613-curation.20261224-093235.bak` is the untouched copy. The
rehearsal's two edits, applied in place; the result equals the rehearsal
`in.json` (ignoring line endings).

- Notes diff 2612 -> 2613: one note added (530), none removed or changed.
- **Note 530** (new, EGGW positioners): yellow warning only, "Intended for use
  in positioning aircraft." (Janet, 2026-12-22).
- **Note 524** (Farnborough Airshow 2026): comment now starts "Not coded:" and
  says its rows are removed by SRD-CF-021.
- `Notes.csv` cleaned (3 conflicting Note 524 cells, as in the rehearsal);
  backup `Notes.csv.pre-cleanup.20261224-093226.bak`.
- Linter: 0 errors, the 7 known Note 516 `ONLY_AVAILABLE_COMPLEMENT_TIME_MISMATCH`
  warnings.

## Routes.csv standing corrections

Rehearsal order, SRD-CF-008 regenerated after SRD-CF-009 (316 rows capped):
32,520 -> 32,078 rows, byte-identical to the rehearsal's curated `Routes.csv`.
SRD-CF-002 removed 71 (4 gone: NATS rewrote the EGAC rows); the 4 rewritten
EGAC rows removed under tag `srd-cf-002-confirmed-rad-denial-family-egac-rewrite`;
SRD-CF-021 removed the 64 Note 524 rows. All other classes matched their 2612
counts.

## RAD

Workbook `RAD_2613_v1_13.xlsx` (the rehearsal had v1.11). Only Annex 2B
changed: new EG3683 and EGEI1050, amended EG2983 and EG3437 (all dated
22 DEC 2026). Bundle 2,650 rules (rehearsal 2,648). RAD-Parser 918e887.

## Candidate out.2613_rc1.json

12,965 constraints, identical to the rehearsal's rc3. MC 4361/4361. Versus
live 2612 (12,993): EGAC +288/-289 (NATS rewrite), EGLL -29 (SRD-CF-021),
EGGW +5/-3 (Note 530), small changes at EGFF, EGGD, EGNM, EGNT, EGPD, EGPH, EGTE.

## Bulk check (rc1) - BLOCKED on EG2983

| Run | missing | errors | time-cond. | not asserted | unexpected |
|---|---|---|---|---|---|
| no EOBT | 0 | 0 | 25 | 510 | 49 |
| winter 2027-01-06T08:30Z | 0 | 0 | 0 | 510 | 49 |

Unexpected: EGLF1034 and EG3474 (accepted residuals) and **47 x EG2983**,
London-area departures to EIDW via `NICXI M17 VATRY` (FL155-195, FL195-245
and FL245+ bands).

Cause (RAD-Parser, not the source): the v1.13 amendment of EG2983 struck every
line break in its Time column and typed a space after it. RAD-Parser's
`visible_text()` dropped the struck line breaks, the Time column became one
line, and the whole cell's EGD201 activation landed on every `a.` exception,
including 3a `VIA (LEMGU M17 VATRY)`. With no danger area active, 3a never
applied and section 3 (ARR DUBLIN_GROUP above FL155) denied. (The
`EXC / EXC / )` seen first was a read that included struck-through text; the
visible text is well formed.)

Fix: RAD-Parser PR #374 (`fix/struck-newline-visible-text`), Janet asked for
it 2026-12-24. Exports with the fix: 2613 v1.13 changes EG2983 only; 2612 v1.16
and 2613 v1.11 unchanged. Bundle re-assembled (2,650 rules, SHA-256
`CC773BEA...583F`). Bulk check on rc1 with the fix:

| Run | missing | errors | time-cond. | not asserted | unexpected |
|---|---|---|---|---|---|
| no EOBT | 0 | 0 | 25 | 510 | 2 |
| winter 2027-01-06T08:30Z | 0 | 0 | 0 | 510 | 2 |

The 2 are the accepted residuals EGLF1034 and EG3474. Release acceptance met.
#374 merged (CI green) as RAD-Parser `d5e9a6c`; the exports, bundle and both
runs were repeated from `main` with the same result (passed 14,704 / 15,341
no EOBT, 14,723 winter). Traces `full_trace_2613_rc1_{noeobt,winter}.*` in Hub
`data\local\2613\tmp` (the pre-fix traces were replaced).

IFPUV probes offered to Janet (EIDW destination, an agreed exception to the
EG-to-EG rule because section 3 is ARR DUBLIN_GROUP): EGKK IMVUR ... NICXI M17
VATRY FL220, EGLL CPT Q63 ... NICXI M17 VATRY FL180, EGLL CPT L9 ... KRAGY
PEMOB M17 VATRY FL260. Janet ran all three on 2026-12-24: no errors in any
(2613 P1-P3, `ifpuv_probes_2613_eg2983.txt`). IFPS agrees with the fixed
parser.

Known, not fixed: per-clause time keys are the letter only (`1. b.`'s
activation also lands on 3b and 4b, as in v1.11), and the new numbered-only
`7. (EGD201H ...) ACT` is not mapped, so section 7 (VIA EGGXFIR) is H24. No
2613 SRD route is affected.

## Tests (Step 10)

New-SRDParser fixtures rolled with `roll_test_fixtures.py --cycle 2613`. Three
failures asserted 2612 values and were updated: EG3421 RUKOH rows now at SRD
CSV lines 29026 (REDFA) and 29032 (SOMVA), AIP fixture `source_airac`
2026-12-24. `dotnet test` 1124 passed / 2 skipped; `test_dep_nodep_behavior.py`
passed. Merged as New-SRDParser PR #242 (`0183590`).

Local stack loaded with `out.2613_rc1.json` (SHA-256 `20010DA5...0DE42`).
`verify_report.py` on `verification_report_20261224_200127.json`: 110 passed,
0 failed, 3 skipped (`ParseExcluded`, CSV lines 2-4, as in 2612), artifact
hash PASS. Stack torn down (`down -v`).

## RC2: Jersey caps removed (Step 7 review, 2026-12-25)

Step 7 found 17 EGFF/EGGD/EGTE -> EGJJ rows capped at FL095 (via SKERY) and
FL115 (via BIGNO) by SRD-CF-008. NATS did not change these rows. RAD 2613
v1.13 amended EG4165/EG4167 from `acft-eqpt NOT (D1..O4) Via SKERY/BIGNO: not
above FL095/FL115` to `VIA SKERY/BIGNO EXC ACFT-PBN (D1..O4): RFL
FL095/FL115`. Both forms restrict only non-PBN aircraft; the cap plan read the
new form as a route condition and ignored the exemption. Janet chose to leave
them uncapped, as in 2612 (equipment limitations are not applied on VATSIM).

Fix: vFPC-Hub PR #343 (`a85df72`): an equipment/type EXC is
`UNCERTAIN_CAPABILITY`, like the runtime evaluator. The 2613 plan regenerated
from `Routes.csv.pre-srd-cf-008-...20261224-083521.bak` has 299 edits (316 in
RC1; only the 17 EG4165/EG4167 rows dropped). The 2612 plan regenerated with
the fix is identical to the 303 applied in 2612.

`Routes.csv` rebuilt: RC1 curated file kept as `Routes.csv.rc1-curated.*.bak`;
restored the pre-SRD-CF-008 backup, applied the new SRD-CF-008 plan, then
re-applied SRD-CF-010 to 021 and the 002 EGAC rewrite with their RC1 specs in
the RC1 order. All counts equal RC1 except SRD-CF-008. Result: 32,078 rows;
differs from RC1 only in those 17 rows (Max back to 245). The 14 RC1 audit
files from SRD-CF-008 onward were renamed `*.superseded-rc1` so the next
cycle's dry run and the archiver read only the RC2 audits.

Candidate `out.2613_rc2.json`: 12,965 constraints, MC 4361/4361, linter 0
errors / 7 warnings. Versus RC1: 6 constraints at EGFF/EGGD/EGTE (EGJ max back
to FL245), nothing else. Versus live 2612: EGTE no longer differs; EGFF/EGGD
only the EXMOR change.

Bulk check (RAD-Parser `d5e9a6c`): no EOBT and winter 2027-01-06T08:30Z both
0 missing, 0 errors, 510 not asserted, 2 unexpected (EGLF1034, EG3474, the
accepted residuals); every count equals RC1. The restored EGJJ rows pass.
No IFPUV probes needed: no new denials.

Tests: fixtures re-rolled (17 `Routes.csv` rows); `dotnet test` 1124 passed;
`test_dep_nodep_behavior.py` passed. New-SRDParser PR #243 (`6990313`).
Local stack with `out.2613_rc2.json` (SHA-256 `279F9D16...0E3BCF`):
`verify_report.py` on `verification_report_20261225_093432.json` 110 passed,
0 failed, 3 skipped (`ParseExcluded`), artifact hash PASS. Stack torn down.

Replay from pristine (2026-12-25): starting from
`Routes.csv.pristine-nats-export.20261224-092519.bak` and applying the 21
`Routes.srd-cf-*.json` audits in the dry run's (timestamp, class) order
reproduced every recorded count and a `Routes.csv` byte-identical to
production. Janet decided no full re-run from the top was needed.

## Release

Step 7 approved by Janet 2026-12-25. RC2 promoted to `out.json` (SHA-256
`279F9D16...0E3BCF`, parser `0183590`, an ancestor of New-SRDParser
`origin/main`); cycle and repro manifests written. Janet uploaded it; the API
reports last updated 2026-12-25 08:53:46 UTC. `verify_live_publication.py`:
PASS, cycle 2613, 89 airports and 12,965 constraints live and local, content
match True. API schema unchanged, so `min_version` not bumped.
