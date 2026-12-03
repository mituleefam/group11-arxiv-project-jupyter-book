# data/m2 — aggregated data of Milestone 2

The notebooks of the Milestone 2 part (`notebooks/m2/`) read this folder when the book is built. It holds only
aggregated tables (counts, sizes, statuses, timings), no sentences, formulas or reference titles of the papers, so it
is committed to the book repository. Without `meta.json`, the Milestone 2 chapters still build and say there is no
data yet.

Regenerate it with the code repository's script once all five ranges are parsed, validated and counted and their
tables are merged (sections 3.1–3.2 of the code repository's README):

```bash
python src/export_report_data_m2.py R1=DIR_1 R2=DIR_2 R3=DIR_3 R4=DIR_4 R5=DIR_5 \
    --merged MERGED --out <book repository>/data/m2
```

Each range is given as `NAME=PATH`, where `PATH` is the range's data folder or a `<range>_m2.tar.gz` archive of it, in
the order of the book; `MERGED` holds the merged tables with `group_report/` and `export_logs/`. (`--results FOLDER`
instead reads one `<range>_m2.tar.gz` per range and `_merged/` from a single folder.) The script reads archives
directly, without extracting them, sends no request and changes nothing in the results.

| File | Content |
| :--- | :--- |
| `meta.json` | export time, code commit, CPU and `run_id` of each range, the merge run, warnings |
| `members.csv` | `group_benchmark_m2.csv`: one row per range and the `group` row |
| `statistics.csv` | `summary_statistics_m2.csv` of each range |
| `papers.csv.gz` | one row per paper: `parse_log.csv` joined with `reference_log.csv` |
| `versions.csv.gz` | one row per version: `gathering.json` and the tree shape (nodes, depth, nodes per kind) |
| `headings.csv` | headings per level |
| `problems.csv` | problems while merging files, per kind |
| `validation_counts.csv`, `validation_issues.csv.gz` | results of `validate_m2.py` (counts per check; WARN/FAIL rows) |
| `benchmark_runs.csv` | the parsing run of each range and the merge run |
| `performance_samples.csv.gz` | RAM samples over time of those runs |
| `tables.csv` | `tables.json` of each range and of the merged tables |
| `bbl.csv` | results of `fetch_bbl.py` (when the range has `bbl_log.csv`) |
| `handtyped_papers.csv`, `handtyped_check.csv`, `handtyped_summary.json` | the experiment on reference lists typed by hand (Chapter 14, Section 6): counts per paper, the check by hand of 60 entries, the totals. Written from the output of the code repository's `src/handtyped_refs.py` (see its `docs/m2_handtyped_refs.md`), not by `export_report_data_m2.py`, which leaves them in place |
