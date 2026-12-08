# BENV0169 Group coursework (Matteo and Simon)

Data analysis of building operations for a five-zone VAV office (EnergyPlus model, Chicago TMY3 weather).

## Setup

1. Install **EnergyPlus 26.1 or 26.2** (the supplied `.idf` files only run on these versions).
2. Install Python 3.9+ and the packages: `pip install -r requirements.txt`.
3. Open `01_fault_scenarios_eda.ipynb` from inside this folder and run all cells. If EnergyPlus is not found
   automatically, set `ENERGYPLUS_EXE` in Section 0 to the full path of `energyplus.exe` (Windows) or
   `energyplus` (macOS/Linux).

The five simulations take about a minute in total. Raw EnergyPlus outputs go to `outputs/` (git-ignored);
model variants (`model/`), hourly CSVs (`data/processed/`), tables and figures (`results/`) are small and committed.

## Notebooks

| Notebook | Purpose |
|---|---|
| `01_fault_scenarios_eda.ipynb` | Builds faulty, corrected and single-fault model variants (F1 AHU 24/7, F2 outdoor air fixed at 30%, F3 supply fan capped at 0.56 m³/s), runs EnergyPlus and compares energy, peak demand, outdoor air, fan airflow, comfort and chiller performance. |

## Code provenance

Notebook 01 was written by Simon and revised with AI assistance (setup checks, third fault variant, sizing check,
fan-airflow section, HVAC electricity definition). Record further reuse of tutorial code here.
