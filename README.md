# MM Hya ASAS-SN Historical Outburst Analysis

1. Scientific purpose: Identify candidate historical outbursts of MM Hya using ASAS-SN Sky Patrol V3 photometry.
  * The repository reproduces the complete MM Hya historical recurrence analysis. ZTF, ATLAS, and supercycle component integration is pending.
2. Data provenance: Original ASAS-SN export containing 6,576 observations.
3. Quality criteria: SNR ≥ 5, magnitude uncertainty < 0.30, and bright-state threshold < 15.5 mag.
4. Event grouping: Maximum 20-day separation between successive bright detections.
5. Verified results: 17 candidate events, including 8 sustained, 6 short-duration, and 3 uncertain brightenings.
6. Limitations: Sustained brightening does not independently establish a superoutburst.
7. Reproduction: Instructions for installing dependencies and executing the notebook from a clean Jupyter kernel.

## Setup (Linux/macOS)
Dependencies: requirements.txt contains the general dependencies, while requirements-lock.txt records the exact environment used for the verified execution.

From the extracted project root:

    python3 -m venv .venv
    . .venv/bin/activate
    python -m pip install -r requirements.txt
    jupyter lab

For Windows PowerShell, use `py -3 -m venv .venv`, `.venv\Scripts\Activate.ps1`, then `python -m pip install -r requirements.txt` and `jupyter lab`.

The notebook lives in `notebooks/`. JupyterLab may start its kernel there. To run from that folder, change the input path in Cell 1 to `DATA_FILE = Path("../data/asassnV3-data.csv"), or ensure the kernel working directory is the project root. Check with `Path.cwd()` before running.

## Input data requirements
* Source: ASAS-SN Sky Patrol V3
* Target: MM Hya
* Input filename: asassnV3-data.csv
* Observations: 6,576
* Required columns: JD, mag, mag_err, flux(mJy), flux_err, Limit, and qual

## Reproducibility
1. Activate the project's Python environment.
2. Launch JupyterLab.
3. Open notebooks/MM_Hya_ASASSN_Historical_Outbursts.ipynb.
4. Select Kernel → Restart Kernel and Run All Cells.
5. Verify the following results:
  * Total observations	6,576
  * Reliable detections	308
  * Bright detections	279
  * Candidate events	17
  * Sustained candidates	8
  * Short-duration candidates	6
  * Uncertain brightenings	3

## Known issues
1. Scientific limitations 
  * `qual` is not interpreted as a vetted mask; 20-day clustering has not been sensitivity-tested.
  * This notebook covers ASAS-SN only, not ZTF, ATLAS or supercycle fitting.
2. Software limitations
