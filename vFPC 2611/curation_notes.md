<!-- Copied from vFPC-Hub Documentation/butler/airac_curation_ledger.md § AIRAC 2611 on 2026-11-27. RAD check results: Documentation/butler/airac_2611_rad_baseline.md. -->

## AIRAC 2611

Source folder:
`C:\Users\jkino\Desktop\vFPC files\Historical Files\vFPC 2611`

**Not uploaded; archived only (Janet, 2026-11-27).** AIRAC 2612 was already in
effect when 2611 was finished, so production ran 2610.2 for the whole 2611
period. The final candidate (`out.2611.json`, SHA-256 `C572A8E5…79F7`) is in
`airac-data` for the record, and all of this curation carries forward into 2612. Every class below has a backup
(`Routes.csv.pre-<tag>.<timestamp>.bak`) and an audit JSON
(`Routes.<tag>.<timestamp>.json`) in the source folder. The match specs are in
`data/local/2611/tmp/`.

### Summary

| Class | Rows | Action | Carry-forward rule |
|---|---:|---|---|
| SRD-CF-001 JUSGE -> JUGSE | 0 | **Retired**: NATS corrected the spelling in the 2611 SRD | None |
| SRD-CF-002 Confirmed RAD-denial packet family | 75 | Re-applied, same as 2610 | As 2610 |
| SRD-CF-003 EG2983 DUBLIN_GROUP Q63 entry | 46 | Re-applied | As 2610 |
| SRD-CF-004 EG2269 NIRIF/EVTOL | 61 | Re-applied | As 2610 |
| SRD-CF-005 BATLI Y250 OBOXA | 12 | Re-applied. **Reason corrected:** Y250 *is* continuous `BATLI-RIMTO-KEFTE-OBOXA` in the AIP; the rows are illegal because they are filed FL255-660 while Y250 BATLI-KEFTE tops out at FL245 | Re-test every AIRAC against AIP vertical limits |
| SRD-CF-006 MEDOG DCT VATRY | 137 | Re-applied | As 2610 |
| SRD-CF-007 PEMOB DCT VATRY -> M17 | 162 | Re-applied | As 2610 |
| SRD-CF-008 Annex 2A city-pair caps | 303 | Regenerated plan. 321 -> 303 because 2611 made the **EG4017** cap time-limited, and time-limited caps are not applied | Regenerate every AIRAC; re-check EG4017 against note 295 |
| SRD-CF-009 EG2444A / VFP-60 | 3 | Re-applied | As 2610 |
| **SRD-CF-010 EG2768 NICXI Q63 VATRY (new)** | 29 | Remove `EIDW` rows via `NICXI ... Q63 VATRY`. EG2768: link route "only avbl" while EGD201A/EGD201AZ1 is active, and "when there is no activity ... no traffic may use this ATS route portion". Never active on VATSIM. Every affected departure keeps an `M17`/`BAGSO` alternative | Re-test every AIRAC; retire if VFP-439 lands an RSA-polarity fix and NATS keeps the rule |
| **SRD-CF-011 EG2838 Q38 above FL285 (new)** | 1 | Remove `EGAE,,255,335 ... SOSIM Q38 MALUD ... EGTE`. `Q38 GIGTO-SOSIM` upper limit is FL285, and EG2838 has no exception for EGTE (VFP-441) | Re-test every AIRAC |
| **SRD-CF-012 EG5512 EGSS DCT BKY cap (new, edit)** | 1 | `EGSS,,MC,155,DCT BKY DCT,,EGSH`: Max 155 -> 75. EG5512 says EGSS DCT BKY is not available above FL075 in EG. Before the edit the parser published FL155-155 (pure-DCT MC capped to Max) (VFP-444) | Re-test every AIRAC; report to NATS |
| **SRD-CF-013 EG2721 EGLL GASGU (new)** | 2 | Remove `EGLL,GASGU,65,75 ... SAM` to EGHH/EGHI. EG2721: GASGU not available for DEP EGLL except via `GASGU N866 SAM` / `GASGU N514 EVTES`. IFPUV P1 refused (`EG2721A`), P2 (GOGSI) clean, and the GOGSI twin rows stay (VFP-462) | Re-test every AIRAC |
| **SRD-CF-014 EG3619 INREV (new)** | 2 | Remove `EGGD,BCN,255,285 ... KEFTE <FRA> INREV ... EGPT` and `EGNM,NELSA,255,660 ... TIPTA <FRA> INREV DCT EDN`. EG3619: INREV is not available for ARR EGPN/EGPT/EGQL except via RIBEL/LEHOC. IFPUV P3/P4 refused (`EG3619A`). The RIBEL rows stay (VFP-461) | Re-test every AIRAC |
| **SRD-CF-015 EG2328 MARUK M195 LORKU (new)** | 1 | Remove `EGTC,,245,660 ... SAM N621 MARUK M195,,LORKU`. EG2328: the remark says EGTC (and others) "shall file SAM N866 LORKU". IFPUV P5 refused (`EG2328A`), P6 (N866) clean. The sibling row `... SAM M195,,LORKU` is handled by SRD-CF-019 (VFP-445) | Re-test every AIRAC |
| **SRD-CF-016 EG3577 EGVA N864 compulsory (new)** | 3 | Remove `EGVA,,255,660 ... GIVPO <FRA> LARGA DCT` to INBOB/PENUN/SOPTO. EG3577 makes N864 KISWO AVTIC compulsory for DEP EGVA via EGPX above FL155. IFPUV P7 refused (`EG3577A`). Our checker never evaluates EG3577 (VFP-464), and its EG3474/EG5793 denial was not reproduced (VFP-440, VFP-465) | Re-test every AIRAC; re-check once VFP-464 lands |
| **SRD-CF-017 EG3502 T420 HEMEL (new, edit)** | 1 | `EGLL,ULTIB,MC,195,T420 WELIN,HEMEL1E,EGNX`: Route -> `T420 HEMEL`. EG3502 closes HEMEL T420 WELIN to ARR MIDLANDS_GROUP ("connect to the HEMEL STAR at HEMEL"). IFPUV P8 refused, P9 clean. This now matches the EGBB row (VFP-443) | Re-test every AIRAC; report to NATS |
| **SRD-CF-018 EG3639 KEFTE (new)** | 6 | Remove rows via `KEFTE` to SCOTTISH_GROUP (EGPF/EGPH/EGPK from EGJJ SKERY), EGPE (EGGD BCN) and RATSU (EGFF/EGGD BCN ... KEFTE <FRA> BARKU). EG3639: KEFTE is not available for ARR (SCOTTISH_GROUP, EGPE) or via (EGPXSOL, EGGXFIR, RATSU); "this traffic shall file via RIBEL/LEHOC". IFPUV P3/P11/P12 refused (`EG3639A/B/D`). **Our checker passes these rows** (VFP-464). Each pair keeps routes at other levels; FL255–285 is the gap | Re-test every AIRAC by rule text, not by the bulk eval, until VFP-464 lands |
| **SRD-CF-019 EG2328 EGTC SAM N866 (new, edit)** | 1 | `EGTC,,245,660,... Q41 SAM M195,,LORKU`: Route -> `... Q41 SAM N866`. M195 runs SAM-MARUK-LORKU, so the row breaks EG2328, and the RAD remark says EGTC "shall file SAM N866 LORKU". IFPUV P10 refused the old row (`EG2328A`), P6 accepted N866 for EG rules. **Our checker passed the old row** (VFP-445 comment) | Re-test every AIRAC |

`Routes.csv`: 32,721 -> 32,343 rows.

EGVA now has no route to INBOB, PENUN or SOPTO (all 3 removed under
SRD-CF-016). The EGVN equivalents stay: IFPUV P13 raised neither EG3474 nor
EG5793 for them (VFP-465).

### Other 2611 changes

- **`in.json`:** `UTFAV` exit `EVEN` -> `ODD` (AIP ENR 3.2: M85 DAGGA-ITVIP is
  odd levels only; IFPUV doesn't enforce parity, 4/4 probes passed). Peter's
  [VFPC/airac-data#6](https://github.com/VFPC/airac-data/issues/6), VFP-463.
  Backup: `in.json.pre-utfav-odd-2611.20261127-114542.bak`.
- **`in.json`:** comment-only entries added for new notes **526** (weekends
  and public holidays), **527** (night fuel-efficient routing; FIR-entry rows
  only) and **528** (Annex 2A capping, applied via SRD-CF-008). Without
  them the `InJsonLinter` gate aborts the build.
- **New-SRDParser:** uses `UK_2026_11.sct` (PR #220).
  [PR #221](https://github.com/VFPC/New-SRDParser/pull/221) fixes the MC
  "DCT floor equals Max" collapse. N601 rows that NATS moved from `MC,245` to
  `MC,255` had collapsed to FL255-255, and about 230 `MC,245` rows had been
  published as FL245-only for several cycles.
- **IFPUV probes P1–P13** (`vFPC 2611\ifpuv_probes_2611_residuals.txt`,
  results 2026-11-27) resolved the residuals as SRD-CF-013 to SRD-CF-019.
  The final release check has **2 accepted residuals**: VFP-442 (EGJJ G27
  NEVIL to EGKK; a published STAR with an "approved by UKFMP" RAD exception)
  and VFP-465 (EGVN CONKO-GIVPO; evaluator false positive). Evaluator gaps
  found by the probes are tracked as VFP-464 and VFP-465.
