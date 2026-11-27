<!-- Copied from vFPC-Hub Documentation/butler/airac_curation_ledger.md § AIRAC 2612 on 2026-11-27. RAD check results: Documentation/butler/airac_2612_rad_baseline.md. -->

## AIRAC 2612

Source folder:
`C:\Users\jkino\Desktop\vFPC files\Historical Files\vFPC 2612`

Fetched 2026-11-27 (SRD "26 November 2026", `UK_2026_12.sct`,
`RAD_2612_v1_16.xlsx`; Irish ENR 4.4 PDF unavailable, VFP-456). Pristine NATS
export: `Routes.csv.pristine-nats-export.20261127-132320.bak` (32,544 rows).
Specs are in `data/local/2612/tmp/` (`cf_carry_forward_dryrun.py` writes the
per-class specs from the 2611 audit JSONs; it keeps only rows still present).

### Summary

| Class | Rows | Action |
|---|---:|---|
| SRD-CF-002 to SRD-CF-007, SRD-CF-009 | 75 / 46 / 61 / 12 / 137 / 162 edits / 3 | Re-applied from the 2611 audits; every row still present |
| SRD-CF-008 Annex 2A city-pair caps | 303 edits | Plan regenerated for 2612: identical to 2611 (0 added, 0 dropped) |
| SRD-CF-010, 011, 013 to 016, 018 | 29 / 1 / 2 / 2 / 1 / 3 / 6 | Re-applied. SRD-CF-011's row only matches after SRD-CF-008 caps it (660 -> 335), so keep the 2611 order |
| SRD-CF-012, 017, 019 | 1 edit each | Re-applied |

| **SRD-CF-020 EG2686 EGPF DCS N57 POL (new, edit)** | 1 edit | `EGPF,LUSIV,125,195,L612 DCS N57 POL P17 BARTN L612 HON L15 FINMA,FINMA1L,EGSS`: Max 195 -> 145. New 2612 NATS row; EG2686 closes `DCS N57 POL` to SCOTTISH_GROUP -> LONDON_GROUP above FL145 ("shall file U/L612 HON U/L10 DTY"). IFPUV P1 (FL170) refused `EG2686C`, P2 (FL140) clean. Every other EGPF row via `DCS N57 POL` already tops out at FL145. Re-test every AIRAC; report to NATS |

`Routes.csv`: 32,544 -> 32,166 rows (same 378 net removals as 2611).

IFPUV probes 2026-11-27 (`vFPC 2612\ifpuv_probes_2612_residuals.txt`):

- **P3** EGPH -> EGLC `KEFTE DCT MAMUL DCT MOGLI DCT ODVOD` FL350 at 09:20
  was refused under `EG51184C`/`EG51147C`/`EG51148B`. Expected: those DCTs
  are only available 18:00-09:00 (17:00-08:00), which matches note 516 on
  the 6 rows (already coded as a 0901-1800 ban). No EG3639 refusal, so the
  new EG3639 clause is fine for these rows. No action.
- **P4/P5** EGCC `DESIG L603 DOLAS DCT MIMVA` FL290: 10:00 refused under
  `EG51254D` (DOLAS DCT MIMVA), 22:30 no EG errors. Confirms the note 527
  coding (2200-0500).

### `in.json` changes

- **Note 527** (night-time fuel-efficient route) is now on UK departure rows
  to the new exit MIMVA (about 60 rows, FL285+). It was comment-only in 2611
  because every row was FIR-entry. Now time-coded like notes 338/350:
  `start 2200`, `end 0500`, raw/winter local. The window is checked against
  filing time, not the LAMSO/MIMVA/NAVPI/RAVLO crossing time.
- **Note 529** (new; EGGD-EGFF via EXMOR SID with DAWLY1C/BAXUN1A STAR):
  comment-only, the single row already carries the SID and STAR.
- Backup: `in.json.pre-notes-527-529-2612.20261127-132207.bak`.
- `Notes.csv` in `SRD Testing Files` was de-padded for the linter (Note 524
  drag-fill artefact again); the production copy is untouched. Lint: 0
  errors, 7 warnings (all pre-existing note 516).


### Upload

- **Uploaded to production** by Janet on 2026-11-27 (`https://vfpcplugin.org/admin`, aerodrome file).
  `/version` reported cycle `2612`, last updated 27/11/2026 14:20:15.
- Uploaded file: `out.json` = `out.2612_rc2.json`, SHA-256
  `DA350B5E718AF542B6157CBBAB779D4662341D22A9CCF8E15E51B03B7DE34C20`.
- Live `/full` vs promoted file: 89/89 airports, 12,993/12,993 constraints,
  0 per-airport differences.
- Parser: `generated.gitSha` `a97d69b` (New-SRDParser PR #222, squash-merged
  as `74e4c51`); tag `srd-2612`.
- Includes the AIRAC 2611 NATS changes: 2611 was archived only, never uploaded.
