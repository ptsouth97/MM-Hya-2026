# MM Hya ASAS-SN local Jupyter project

This is a **port, not a corrected or independently validated pipeline**. The original notebook and saved outputs are retained. Only the input path was changed to `data/asassnV3-data.csv`.

## Setup (Linux/macOS)
From the extracted project root:

    python3 -m venv .venv
    . .venv/bin/activate
    python -m pip install -r requirements.txt
    jupyter lab

For Windows PowerShell, use `py -3 -m venv .venv`, `.venv\Scripts\Activate.ps1`, then `python -m pip install -r requirements.txt` and `jupyter lab`.

The notebook lives in `notebooks/`. JupyterLab may start its kernel there. To run from that folder, change the input path in Cell 1 to `../data/asassnV3-data.csv`, or ensure the kernel working directory is the project root. Check with `Path.cwd()` before running.

Vim remains useful for README, requirements and later `.py` modules. Use the JupyterLab browser UI to execute the `.ipynb` file.

## Known issues intentionally not corrected
- `UT_date` parsing in Cell 2 produces `NaT`.
- Event catalog omits `brightest_mag` and duplicates the `first_detection` dictionary key.
- Two bright measurements suffice for `Strong candidate`, even on one night.
- `qual` is not interpreted as a vetted mask; 20-day clustering has not been sensitivity-tested.
- This notebook covers ASAS-SN only, not ZTF, ATLAS or supercycle fitting.

Do not publish the saved outputs as evidence of a clean local run. Re-run and verify first.
