# AIRAC Data Archive

Long-term version-controlled archive of prepared input files for each AIRAC cycle, used by the [VFPC](https://github.com/VFPC) ecosystem.

Files are prepared by [airac-data-fetcher](https://github.com/VFPC/airac-data-fetcher) and archived by [airac-archiver](https://github.com/VFPC/airac-archiver), then staged here for manual review before committing.

---

## Repository structure

Each cycle occupies its own subdirectory. A recent cycle looks like this
(`vFPC 2612`, shortened):

```
vFPC 2612/
  Routes.csv, Notes.csv              ← SRD inputs, after curation
  in.json                            ← parser configuration
  UK_2026_12.sct                     ← VATSIM UK sector file
  out.2612.json                      ← the uploaded parser output
  curation_notes.md                  ← what was done this cycle, upload record
  Routes.srd-cf-*.json               ← curation audits the next cycle replays
  ifpuv_probes_2612_*.txt            ← IFPUV probes and responses
  discord_announcement.md
  UK and Ireland SRD *.xlsx, RAD_*.xlsx, EG-ENR-*.html, ad2/   ← raw sources
  aip_*.json, bundle/, rad/, nats/   ← AIP extracts and RAD/Hub artifacts
  manifest.md                        ← archiver manifest with SHA256s
```

The full list of archived files is in the
[airac-archiver README](https://github.com/VFPC/airac-archiver#allowlisted-archive-files).
Older cycles hold fewer files, because the archiver's allowlist grew over time.

---

## Which file went live

One row per cycle. Use this to find the file to roll back to (vFPC-Hub
`Documentation/out_json_release_runbook.md`, "Rolling back an upload"): the
file that was live before is the **last** file listed in the most recent row
that has one, not necessarily the previous AIRAC.

The archive name and the `cycle` field inside the file do not always match
for older files, so both are shown. **Add the cycle's row in the cycle's
archive PR** (vFPC-Hub cycle template, Step 15).

| Cycle | Effective | Went live, in order (archive file: `cycle` field, date) | Other files in the folder |
|-------|-----------|----------------------------------------------------------|---------------------------|
| 2603 | 2026-03-19 | One of `out.2603.1.json`, `.2`, `.3` (all `2603`); `/version` showed `2603` on 2026-03-30 | Which of the three was uploaded last is not recorded. `.3` was archived as the production parse after the EGPH TLA corrections |
| 2604 | 2026-04-16 | `out.2604.2.json`: `2604.1`, 2026-04-19; later uploads not recorded; last `out.2604.7.json`: `2604.7`, 2026-05-13 | `out.2604.1.json` (`2604`) and `.3` to `.6`: uploads not recorded |
| 2605 | 2026-05-14 | `out.2605.1.json`: `2605`, 2026-05-14; `out.2605.4.json`: `2605.4`, 2026-05-16 | `.2` (`2605.1`) and `.3` (`2605.2`) not uploaded. `.5`, `.6` and `.9` (archived 2026-06-08 as the production candidate): uploads not recorded |
| 2606 | 2026-06-11 | Not archived; whether a 2606 file was uploaded is not recorded | |
| 2607 | 2026-07-09 | `out.2607.json`: `2607`, 2026-07-13 | |
| 2608 | 2026-08-06 | Skipped; 2607 stayed live | |
| 2609 | 2026-09-03 | `out.2609.json`: `2609`, 2026-09-07; `out.2609.1.json`: `2609.1`, 2026-09-09 | |
| 2610 | 2026-10-01 | `out.2610.1.json`: `2610.1`, 2026-10-02; `out.2610.2.json`: `2610.2`, 2026-10-11 | |
| 2611 | 2026-10-29 | Not uploaded; 2610.2 stayed live | `out.2611.json` (`2611`), archived only |
| 2612 | 2026-11-26 | `out.2612.json`: `2612`, 2026-11-27 | |
| 2613 | 2026-12-24 | `out.2613.json`: `2613`, 2026-12-25 | |

Sources for the older rows: each cycle's `curation_notes.md` and the
vFPC-Hub butler records (`project_status.md`, `session_status_summary.md`).
"Not recorded" means nothing in those records says; it does not mean the
file was not uploaded.

### out.json names

The archiver names the file from the `cycle` field inside it: `out.2612.json`
for a first upload, `out.2612.1.json` for a different file uploaded after
`2612` was live. Pre-upload rebuilds are `out.<cycle>_rc<n>.json` in the
cycle folder and are not archived. The rule is in vFPC-Hub
`Documentation/out_json_release_runbook.md`, "Cycle versioning". Cycles
2603-2605 and 2610 have only dot names, from the earlier practice.

---

## Manifest format

Each `manifest.md` records:

- Cycle ident, effective date, expiry date
- Date and user who created the archive
- SHA256 checksums for every file
- Warnings for any expected files that were absent
- Notes, for example a sector file carried forward from an earlier cycle

See any cycle's `manifest.md` for an example.

---

## How to add a new cycle archive

The ordered procedure is the vFPC-Hub cycle template,
`.github/ISSUE_TEMPLATE/airac-cycle.md`. In short:

```
# 1. Fetch the source files into the cycle folder (in airac-data-fetcher);
#    in.json is copied from the newest cycle archived here
python -m src fetch --cycle 2701

# 2. Run New-SRDParser with CYCLE=2701: it writes out.2701_rc<n>.json
#    candidates into the cycle folder; the accepted one is copied to
#    out.json (template Step 11) and uploaded (Step 12)

# 3. After the upload, stage the archive (in airac-archiver; template Step 15)
python -m src archive --cycle 2701

# 4. Review what was staged; add the cycle's row to "Which file went live"
cd <this repo>
git status
git diff --cached

# 5. Commit on a branch and merge through a pull request
git switch -c archive/2701
git add README.md
git commit -m "archive: 2701 cycle files"
git push -u origin HEAD
gh pr create --fill; gh pr merge --merge --delete-branch
```

A cycle that is archived but not uploaded (2611) still gets a row.

The `archive` command copies flat files and manifest and runs `git add`, but never auto-commits. You always review before committing. It also deletes and rebuilds the cycle's folder here (keeping its `out.*.json` files), so check `git status` for deletions.

---

## Carry-forward SRD/data patches

Manual curation that may need to survive a new AIRAC cycle is tracked in the
vFPC-Hub curation ledger, `Documentation/butler/airac_curation_ledger.md`: the
`SRD-CF` classes applied each cycle and a watch list of known SRD problems not
yet curated. Each cycle folder here keeps the `Routes.srd-cf-*.json` audits that
the next cycle replays.

Before the first production parser run for a new cycle, apply only classes whose
source conditions still hold, and record the applied/skipped/retired decision in
the new cycle's `curation_notes.md`.

The older `srd_carry_forward_patches.json` ledger (last reviewed 2605) was
removed on 2026-12-05; see git history.

---

## Related repos

| Repo | Purpose |
|------|---------|
| [VFPC/airac-archiver](https://github.com/VFPC/airac-archiver) | Collects allowlisted files and stages them in this repo |
| [VFPC/airac-data-fetcher](https://github.com/VFPC/airac-data-fetcher) | Downloads and prepares the files that end up in these archives |
| [VFPC/New-SRDParser](https://github.com/VFPC/New-SRDParser) | Reads `Routes.csv`, `.sct`, `in.json` from the cycle folder and writes `out.<cycle>_rc<n>.json` candidates there |
