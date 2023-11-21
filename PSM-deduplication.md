In certain cases, it is desirable to keep only one PSM per, e.g. scan or precursor.
This behavior can be turned on with the `--post-processing-tdc` (short: `-Y`) flag.

### Deduplication behavior

Deduplication takes place on unique combinations of the `ScanNr`, `FileName` and `ExpMass` columns.
Note that the `FileName` and `ExpMass` columns are optional in the input file, and omitting them will simply result in deduplication on the remaining 1 or 2 columns.

For example, the following input

| PSMId | Label | ScanNr | FileName | ExpMass | ... |
|:------|:------|:-------|:---------|:--------|:----|
| scan_123_1 |  1 | 123 | file_a | 101.34 | ... |
| scan_123_2 | -1 | 123 | file_a | 101.34 | ... |
| scan_123_3 |  1 | 123 | file_a | 101.34 | ... |

Would only retain one of the three PSMs in the PSM-level output file.

In cases where one wants to keep multiple PSMs per scan, e.g. because the spectrum is chimeric, the recommended way is to adjust the `ExpMass` column to contain the accurate precursor mass.

For example, the following input

| PSMId | Label | ScanNr | FileName | ExpMass | ... |
|:------|:------|:-------|:---------|:--------|:----|
| scan_123_1 |  1 | 123 | file_a | 101.34 | ... |
| scan_123_2 | -1 | 123 | file_a | 101.34 | ... |
| scan_123_3 |  1 | 123 | file_a | 101.67 | ... |

Would retain only one of the first two PSMs, but would also keep the third PSM (because of the different value in the `ExpMass` column) in the PSM-level output file.