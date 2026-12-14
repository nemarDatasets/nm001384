[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001384-blue)](https://doi.org/10.82901/nemar.nm001384)

# EEG Dataset for Visual Imagery

## Overview
This BIDS `raw` dataset contains **125** continuous 1,000 Hz 33-channel Neuracle NeuSenW32 electroencephalography (EEG) recordings (**98.41 hours** total header-measured duration; **16,680** visual imagery trial events) from **22** healthy adult participants performing visual imagery (VI) tasks across three semantic categories:
- `task-avi`: **Animal visual imagery** (`dog`, `bird`, `fish`)
- `task-fvi`: **Figure visual imagery** (`circle`, `square`, `pentagram`)
- `task-ovi`: **Object visual imagery** (`cup`, `chair`, `watch`, `scissor`)

## Session & Recording Completeness (125 Recordings Across 22 Participants)
Each participant completed up to two sessions (`ses-01`, `ses-02`) separated by at least 48 hours, with three task runs (`avi`, `fvi`, `ovi`) per session. As documented on the upstream Figshare v4 record and in Gao & Zhao (*Scientific Data*, 2025), two participants completed only the first session (`ses-01`) due to personal scheduling reasons, and one second-session animal visual imagery run was not available upstream (`20 * 6 + 2 * 3 - 1 = 125` BDF recordings).

## Upstream Source Citation & Rights
- **Upstream title**: EEG Dataset for Visual Imagery
- **Upstream creators**: Jing'ao Gao, Lei Zhao
- **Pinned dataset release**: DOI `10.6084/m9.figshare.30227503.v4`, Version `4` (https://doi.org/10.6084/m9.figshare.30227503.v4)
- **Companion publication**: Gao, J., & Zhao, L. (2025). *An EEG Dataset for Visual Imagery-Based Brain-Computer Interface*. Scientific Data. https://doi.org/10.1038/s41597-025-06512-5
- **License**: Creative Commons Attribution 4.0 International (`CC-BY-4.0`)

## What Is Included vs. Omitted in This BIDS Conversion
- **Converted**: All **125** raw 1,000 Hz `.bdf` recordings (`32` 10-10 scalp EEG channels `Fpz..O2` in `uV` + `1` `Status` `TRIG` channel), all **125** author-supplied `*_events.tsv` trial tables restored from the upstream `sub-*.zip` archives, upstream participant and electrode coordinate metadata, and `derivatives/neuralreport/` QC summary. Non-standard sidecar keys (`ElectrodeFile`, `SoftwareFiltersApplied`) were normalized to valid BIDS 1.9.0 fields and task labels standardized to lowercase (`task-avi`, `task-fvi`, `task-ovi`).
- **Omitted**: Standalone stimulus `.jpg` images (`Animal_*.jpg`, `Figure_*.jpg`, `Object_*.jpg`), standalone Python baseline scripts (`EEGNet.py`, `Machine learning.py`, `Preprocess.py`), and outer `sub-*.zip` containers.

## De-identification & Ethics
- All 256-byte BDF headers were scrubbed (`Local Patient Identification` = `X X X X`, `Local Recording Identification` = `Startdate 01-JAN-1985 X X X`, `startdate` = `01.01.85`).
- **Ethics approval**: This study was approved by the Medical Ethics Committee of Kunming University of Science and Technology (approval number: KMUST-MEC-2023-029) and conducted in strict accordance with the Declaration of Helsinki.
