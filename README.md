# MM Hya: December 2026 Outburst Photometry and Period Analysis

**Repository:** `ptsouth97/MM-Hya-2026`
**Status:** Reproducibility-audited research materials; Zenodo release preparation in progress. No archived release DOI has yet been assigned.

## Overview

This repository contains observations, Jupyter notebooks, and figures supporting an analysis of the December 2026 outburst of the dwarf nova MM Hya, together with historical survey-photometry context. The primary analysis examines four high-cadence observing sessions and compares several models of short-timescale variability. The analysis does **not** establish a unique phase-coherent superhump period.

The research is associated with a JAAVSO manuscript draft dated 28 December 2026. The manuscript is a draft, not a claim of publication or acceptance.

## Main results and interpretation

- **Four-night dataset:** 418 photometric measurements across observing sessions labeled 6, 9, 11, and 14 December 2026. The first session is labeled 6 December in the source file, although its Julian Dates correspond to 7 December UTC.
- **Four-night decline rate:** 0.0962 ± 0.0107 mag/day, with R² = 0.9760. This describes the sampled four-night interval, **not** the decline over the full outburst. The outburst was still ongoing in later survey observations.
- **Periodicity:** The preferred frequency depends on the waveform model and assumptions. Examples include a weighted Lomb–Scargle peak near 15.984 cycles/day and a constrained-model candidate at 16.50 cycles/day (period 1.45455 hours). These are model-dependent candidates, not a unique period determination.
- **Model-dependent nightly fundamental amplitudes at 16.50 cycles/day:** 0.0939, 0.0741, 0.0264, and 0.0368 mag for the four sessions, respectively. Observations use Clear and Luminance passbands; cross-filter differences must **not** be interpreted as calibrated intrinsic amplitude evolution.
- No robust period derivative, superhump stage, or mass ratio is established by these data.

## Repository organization

### Primary analysis notebooks

| Notebook | Purpose |
| --- | --- |
| `notebooks/MM_Hya_December_2026_Photometry.ipynb` | Four-session photometry, decline rate, periodicity models, and Figures 1–2. |
| `notebooks/MM_Hya_Physical_Model_Publication_Figure.ipynb` | Constrained physical-model fit and Figure 3 exports. |
| `notebooks/MM_Hya_Original_Physical_Model_Reconstruction.ipynb` | Reconstructs the earlier three-night model and its 16.50 cycles/day candidate. |
| `notebooks/MM_Hya_ASASSN_Historical_Outbursts.ipynb` | ASAS-SN historical survey analysis, candidate-event processing, and Figure 4. |

Additional research notebooks are present under `notebooks/`, including model comparisons and survey verification. They should not be assumed to have the same level of independent end-to-end validation as the primary notebooks listed above.

### Primary input files

- `data/2026-12-06 MM Hya time-series-truncated.xlsx`
- `data/2026-12-09 MM Hya time-series.xlsx`
- `data/2026-12-11 MM Hya time-series-truncated.xlsx`
- `data/2026-12-14 MM Hya time-series.xlsx`
- `data/asassnV3-data.csv`

Other survey and derived-data files in `data/` are described under **Data provenance**. Inclusion of third-party raw exports in a public release remains subject to source-specific terms and final release-file review.

### Figure outputs

- `results/figures/MM_Hya_Figure1_Combined.png`
- `results/figures/MM_Hya_Figure2_Nightly.png`
- `results/MM_Hya_Figure3_Three_Night_Physical_Model.png` (also PDF and SVG)
- `results/figures/MM_Hya_Figure4_ASASSN_Historical.png`

## Reproducing the analysis

Use a Python environment compatible with the versions in `requirements-lock.txt`. The verified execution environment used Python 3.8.10, NumPy 1.24.4, pandas 2.0.3, SciPy 1.10.1, Matplotlib 3.7.5, Astropy 5.2.2, and openpyxl 3.1.5. The general requirements are in `requirements.txt`; the lock file records the audited installed package versions. A fully independent clean-environment installation of the final lock file has not yet been certified.

From the repository root on Linux or macOS:

```bash
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.txt
jupyter lab
```

For closer version matching, use `python -m pip install -r requirements-lock.txt` instead of the general requirements command, subject to Python/platform compatibility.

Run notebooks with the working directory set to `notebooks/`, so paths such as `../data` and `../results` resolve correctly. In JupyterLab, open a notebook, restart its kernel, and run all cells. The original four Excel files are required for the main analysis. The historical notebook requires `data/asassnV3-data.csv`.

### Reproducibility audit status

- Main four-night analysis: fresh-kernel numerical reproduction passed in an isolated test copy, including 418 observations, decline fit, and selected model statistics. The corrected repository notebook was validated for change scope; a separate post-edit execution of that exact file has not been recorded.
- Figures 1 and 2: regenerated files matched the existing PNGs byte-for-byte.
- Figure 3: numerical results and PNG reproduced; SVG agreed after normalizing generation metadata. The PDF was not established as byte-for-byte identical.
- Three-night reconstruction: portable test notebook executed in a fresh kernel (325 retained observations, 16.500 cycles/day, χ² = 1193.357, BIC = 1280.114). The one-line path correction was subsequently applied to the original with a verified backup and scoped validation.
- Figure 4: isolated execution produced a 4169 × 1765 PNG, visually compared with the manuscript; the repository PNG exists. The repository file's checksum has been recorded, but it has not been proven byte-identical to the temporary export. The modified original notebook has not been independently rerun after application.

These checks support the specified results but do not imply that every exploratory notebook has been independently reproduced.

## Historical ASAS-SN photometry and candidate-event catalogs

### Dataset and observation intervals

The original ASAS-SN Sky Patrol V3 photometry file, `data/asassnV3-data.csv`, contains **6,576 observations** of MM Hya, including **308 reliable detections** under the adopted photometric quality criteria.

The historical analysis notebook, `notebooks/MM_Hya_ASASSN_Historical_Outbursts.ipynb`, uses this dataset to investigate historical brightening events, observational coverage, and candidate outbursts.

For Figure 4, the notebook explicitly restricts the displayed observations to **January 1, 2021, through December 31, 2026**. This interval contains:

- **3,828 observations**
- **137 reliable detections**

Both observation counts and reliable-detection counts have been independently verified against the original CSV. The difference between the full-dataset and Figure 4 counts reflects the selected observation interval, **not inconsistent source datasets**.

### Candidate-event catalogs

Two preserved catalogs contain **17 candidate events each**:

- `notebooks/MM_Hya_ASASSN_candidate_outbursts.csv`: 8 sustained candidates, 6 uncertain brightenings, and 3 short-duration candidates.
- `data/MM_Hya_ASASSN_candidate_outbursts.csv`: 13 strong candidates and 4 possible candidates.

An independent comparison matched all 17 events by peak calendar date. The catalogs also agree on the tested event properties, including:

- First and last detection dates
- Brightest observed magnitude
- Peak magnitude uncertainty
- Number of detections
- Observed event duration
- Number of observing nights

The catalogs employ different classification schemes. Their classifications should therefore not be treated as interchangeable.

### Interpretation and limitations

The historical analysis uses a bright-state screening threshold of **15.5 mag**, a minimum signal-to-noise ratio of **5**, and a magnitude-uncertainty cutoff **below 0.30 mag**.

These criteria identify candidate brightening events but do not independently establish their physical classification as superoutbursts.

Incomplete survey coverage, observational gaps, and uncertain event maxima limit the determination of outburst durations and recurrence intervals.

The historical recurrence analysis consequently retains alternative cycle assignments and does not establish a statistically significant change from the previously published approximately **362.3-day supercycle**.

### Data provenance

The original ASAS-SN photometry export is preserved without modification.

Its SHA-256 checksum is:

`50d77555975282a0fabfeb66c6ec9cd1f54e7dca2722a0de11ede14c755231d8`

The file contains ASAS-SN Sky Patrol V3 citation information, processing metadata, and observation-level provenance.

Redistribution permissions for the original photometry and derived catalogs remain under review with the ASAS-SN team. The repository's MIT software license does not automatically apply to these survey measurements.

## Data provenance and reuse

### Original observations

The four December 2026 time-series spreadsheets represent the author's original observations. The archive should identify their creator, observing setup, time conventions, passbands, and applicable reuse license before publication.

### ASAS-SN

For the ASAS-SN Sky Patrol V3 photometry, cite the Sky Patrol V3 paper (Shappee et al., in preparation), Kochanek et al. (2017), and Shappee et al. (2014), following https://asassn-v3.ifa.hawaii.edu/docs/citation.html . The original export records job ID `a4909cc1a04e4483a968b2a3fefb03b4` and download timestamp `2026-12-15T12:27:28.535Z`; its release and serve identifiers have not been recovered. Public accessibility is not blanket permission to redistribute or relicense the data.

### ZTF

`data/MM_Hya_ZTF_light_curves.csv` contains 628 observations downloaded anonymously from the NASA/IPAC Infrared Science Archive (IRSA) Zwicky Transient Facility light-curve service.

Original query:

https://irsa.ipac.caltech.edu/cgi-bin/ZTF/nph_light_curves?POS=CIRCLE%20138.55833%20-6.79583%200.0014&FORMAT=csv

Query parameters:

- ICRS right ascension: 138.55833 degrees
- ICRS declination: -6.79583 degrees
- Search radius: 0.0014 degrees (5.04 arcseconds)
- Output format: CSV
- Authentication: none
- Collection: default public ZTF release
- Observations: 628
- Program IDs: 1 (495), 2 (84), 3 (49)

Because the query did not specify a collection, IRSA selected its default public release. The exact release identifier was not recorded at download time. Subsequent execution of this query may return a different public release.

IRSA states that most public datasets are available under CC0, with appropriate archive and mission acknowledgments.

References:

- https://irsa.ipac.caltech.edu/data_use_terms.html
- https://irsa.ipac.caltech.edu/docs/program_interface/ztf_lightcurve_api.html

The original ZTF measurements retain their source-specific reuse terms and are not relicensed under this repository's MIT software license.

### ATLAS

`data/job5507405.txt` has the characteristic columns of astronomical ATLAS forced photometry. Confirm the original download provenance and the service's current redistribution and acknowledgment requirements before including the raw export in a public archive. This is the astronomical ATLAS survey, not the CERN particle-physics experiment.

### Derived tables

Derived event catalogs and classification tables should credit the underlying survey observations. Different versions or classification schemes must remain distinguishable.

## Citation and licensing status

The repository includes a validated `CITATION.cff` (version `1.0.0`, Blake Crosby, ORCID: https://orcid.org/0009-0009-7995-7414) and an MIT software `LICENSE` (copyright 2026-2027 Blake Crosby). A Zenodo DOI has not yet been assigned. Before the first release:

1. Confirm the author list, title, version, and intended citation.
2. Select a license for original code and clearly distinguish the licenses/terms of original observations and third-party survey data.
3. Decide exactly which untracked input data, derived tables, notebooks, and figure files belong in the public release.
4. Exclude local `backups/`, `.ipynb_checkpoints/`, temporary execution files, and unrelated artifacts from the archive.
5. Review the staged file list, create a versioned GitHub release, and archive that release through Zenodo only after approval.

**No GitHub release or Zenodo deposit is implied by this README draft.**
