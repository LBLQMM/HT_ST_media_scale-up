# HT/ST Media Scale-Up Code and data

This repository contains the notebooks and data used for the manuscript o`Machine learning assisted multi-scale media optimization for 3-hydroxypropionic acid  production in Rhodotorula toruloides`. The notebooks reproduce the DBTL design, recommendation, Ambr250 scale-up, and manuscript figure workflows.

## Directory Structure

The notebooks expect `data/` and `notebooks/` to be sibling directories available at `/app/Midnight` inside the ART Jupyter environment. The recommended layout is to place this release inside the ART repository as a directory named `Midnight`.

```text
AutomatedRecommendationTool/
├── run_jupyter.sh
├── .dockerignore
└── Midnight/
    ├── README.md
    ├── data/
    │   ├── 2L_run/
    │   ├── DBTL1/
    │   ├── DBTL2/
    │   ├── DBTL3/
    │   ├── DBTL_AMBR_C1/
    │   ├── DBTL_AMBR_C2/
    │   ├── Exp01-Exp04/
    │   └── final_plots/
    ├── docs/
    │   └── MANIFEST.md
    └── notebooks/
        ├── CLEARED-AMBRC1_select_designs.ipynb
        ├── CLEARED-DBTL1_C_Initial_Media_Designs.ipynb
        ├── CLEARED-DBTL2_C_ART_Media_Designs_DMR.ipynb
        ├── CLEARED-DBTL3_C_Media_Designs_DMR.ipynb
        ├── CLEARED-DBTL_AMBR_C2_recommendations.ipynb
        └── Final_notebook_for_MS.ipynb
```

## Running The Notebooks

An active installation of the Automated Recommendation Tool (ART) is necessary to run these notebooks. See [ART website](art.lbl.gov)

Run the notebooks from the ART Jupyter environment launched by `./run_jupyter.sh`.

From the ART repository root, clone or copy this release as `Midnight`:

```bash
cd /path/to/AutomatedRecommendationTool
git clone https://github.com/azournas/HT_ST_media_scale-up.git Midnight
```



Start the ART Jupyter server:

```bash
./run_jupyter.sh
```

In Jupyter, open `/app/Midnight/notebooks` and run the notebooks from there. Running the notebooks may overwrite generated outputs in `/app/Midnight/data`.

## Notebook Guide

| Notebook | Purpose |
| --- | --- |
| `CLEARED-DBTL1_C_Initial_Media_Designs.ipynb` | Generates the initial DBTL1 media designs and target concentration table. |
| `CLEARED-DBTL2_C_ART_Media_Designs_DMR.ipynb` | Uses DBTL1 results and ART to generate DBTL2 DMR media recommendations and model outputs. |
| `CLEARED-DBTL3_C_Media_Designs_DMR.ipynb` | Generates corrected DBTL3 DMR media designs, including the corrected MgCl2 concentration calculations. |
| `CLEARED-AMBRC1_select_designs.ipynb` | Selects Biolector conditions for the first Ambr250 scale-up campaign and writes the campaign 1 recommendation table. |
| `CLEARED-DBTL_AMBR_C2_recommendations.ipynb` | Trains/uses ART models for Ambr250 campaign 2 recommendations and generates Figure 6 outputs. |
| `Final_notebook_for_MS.ipynb` | Generates the final manuscript figures and supplemental figure outputs from the preserved model and experimental data files. |

See `docs/MANIFEST.md` for the full data file manifest.
