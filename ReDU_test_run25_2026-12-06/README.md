# ReDU table, local test run 25 (2026-12-06)

`ReDU_test_run25_2026-12-06.zip` (29.5 MB) unzips to `ReDU_test_run25_2026-12-06.tsv` (1.81 GB, tab-separated):
the merged ReDU table with 1,436,645 rows (one per file, keyed by `USI`) and 85 columns. The `.parquet` (17.7 MB)
is the same table. sha256 of the TSV: `642a930c2356fbeab9ebc354f13e3c288f808fcd2d84c806f137700813c64ff9`.

| DataSource | Rows | Datasets |
|---|---:|---:|
| MetaboLights | 627,644 | 3,197 |
| Workbench | 513,052 | 3,166 |
| GNPS (MassIVE) | 283,077 | 1,688 |
| NORMAN | 12,872 | 85 |
| Total | 1,436,645 | 8,136 |

## How it was made

A complete Nextflow run (24.04.4) of the
[PublicDataset_ReDU_Metadata_Workflow](https://github.com/Wang-Bioinformatics-Lab/PublicDataset_ReDU_Metadata_Workflow)
from a fresh clone of master
[`3e11315`](https://github.com/Wang-Bioinformatics-Lab/PublicDataset_ReDU_Metadata_Workflow/commit/3e11315), run the
way the ReDU server runs it, with the live ReDU table of 2026-12-06 as the earlier table. ReDU_metadata was the
version on GitHub that day. It was the rehearsal for redeploying redu.gnps2.org, which still runs the code of
2026-10-23.

## Not in this table

These changes were pushed on 2026-12-10, after this run:

- GNPS coordinates that were dragged down with the spreadsheet's fill handle (`32.5|-117.25`, `32.5|-117.26`,
  `32.5|-117.27`, ...) take the value the drag started from: about 1,900 rows in 14 datasets.
- `0|0`, and the ReDU template's example point, are cleared on rows whose Country is elsewhere.
- ENVOEnvironmentMaterial of environmental samples is filled from SampleTypeSub1 (kinds of water and organic
  matter): 2,019 rows in 22 datasets.
- Workbench country aliases (`USA`, `UK`, ...) are read, and 'Isolated Traditional' counts as Rural (e.g. ST002320).
- The dataset cache table (MASST supplement) is downloaded in Python.
- ReDU_metadata:
  - the MSV000085843 sheet (it was filed as MSV000083772);
  - new overrides: EU Dust positions; EMP500 blanks, 6mix and QC mix; MTBLS5228, ST004671 and MSV000085843.

## Known problems

- YearOfAnalysis is missing for MTBLS2273, MTBLS13066 and MTBLS127 (9,099 rows): EBI refused the download of their
  investigation files. The live table has these years.
- The dataset cache table could not be downloaded, as on the server at that time. So about 10,000 duplicate MASST
  rows stay, and about 4,000 cells that the cache would fill are empty.
- HHEAR and CHEAR reference urine runs in 14 Workbench studies (1,082 runs, e.g. `*_HHEAR_U2_*`, `*_CHEAR_U_*`) are
  labelled as participant samples (`animal` / `biofluid`), not as reference material.
