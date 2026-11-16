# HT/ST Media Scale-Up Code and data

This repository contains the notebooks and data used for the manuscript *Multi-fidelity modeling for bioprocess scale-up*. The notebooks reproduce the DBTL design, recommendation, Ambr250 scale-up, and manuscript figure workflows.

> **Requirement:** running these notebooks requires an active installation of the Automated Recommendation Tool (ART). ART is not open source; see [art.lbl.gov](https://art.lbl.gov) to obtain it.

Once you have access to ART follow the instructions to install it [here](https://github.com/JBEI/AutomatedRecommendationTool/blob/master/docs/Installing.md) 

## Directory Structure

The notebooks expect `data/` and `notebooks/` to be sibling directories available at `/app/HT_ST_media_scale-up` inside the ART Jupyter environment. Place this repository inside the ART repository as a directory named `HT_ST_media_scale-up`.

```text
AutomatedRecommendationTool/
├── run_jupyter.sh
└── HT_ST_media_scale-up/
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

**An active installation of the Automated Recommendation Tool (ART) is required to run these notebooks.** ART is not open source and is not included in this repository. To obtain an ART license and installation, see [art.lbl.gov](https://art.lbl.gov).

Run the notebooks from the ART Jupyter environment launched by `./run_jupyter.sh`.

From the ART repository root, clone or copy this repository as `HT_ST_media_scale-up`:

```bash
cd /path/to/AutomatedRecommendationTool
git clone https://github.com/azournas/HT_ST_media_scale-up.git
```

Start the ART Jupyter server:

```bash
./run_jupyter.sh
```

In Jupyter, open `/app/HT_ST_media_scale-up/notebooks` and run the notebooks from there. Running the notebooks regenerates the figures in `/app/HT_ST_media_scale-up/data/final_plots`. Model training is commented out in the notebooks: the trained ART models are shipped in `data/` and loaded, so the figures can be reproduced without retraining (retraining some models takes over an hour). The DBTL2 media recommendations are stochastic, so the DBTL2 notebook only overwrites the shipped recommendation files when `overwrite_outputs = True`.

The notebooks import `art` and `warning_utils` from the ART repository and `edd_utils` from the ART Docker image; no extra packages are needed.

## Notebook Guide

| Notebook | Purpose |
| --- | --- |
| `CLEARED-DBTL1_C_Initial_Media_Designs.ipynb` | Generates the initial DBTL1 media designs and target concentration table. |
| `CLEARED-DBTL2_C_ART_Media_Designs_DMR.ipynb` | Uses DBTL1 results and ART to generate DBTL2 DMR media recommendations and model outputs. |
| `CLEARED-DBTL3_C_Media_Designs_DMR.ipynb` | Generates corrected DBTL3 DMR media designs, including the corrected MgCl2 concentration calculations. |
| `CLEARED-AMBRC1_select_designs.ipynb` | Selects Biolector conditions for the first Ambr250 scale-up campaign and writes the campaign 1 recommendation table. |
| `CLEARED-DBTL_AMBR_C2_recommendations.ipynb` | Trains/uses ART models for Ambr250 campaign 2 recommendations and generates Figure S2. |
| `Final_notebook_for_MS.ipynb` | Generates manuscript Figures 2-6 and Supplementary Figures S1, S3, S4 and S5 from the shipped models and experimental data (written to `data/final_plots/`). |

See [`docs/MANIFEST.md`](docs/MANIFEST.md) for the full data file manifest, including which notebook produces each figure and which ART model each figure uses.
