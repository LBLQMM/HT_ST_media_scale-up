# Data file manifest

All paths are relative to the release root (`/app/HT_ST_media_scale-up` inside the ART container).
Notebook abbreviations:

| Abbreviation | Notebook |
| --- | --- |
| DBTL1 | `CLEARED-DBTL1_C_Initial_Media_Designs.ipynb` |
| DBTL2 | `CLEARED-DBTL2_C_ART_Media_Designs_DMR.ipynb` |
| DBTL3 | `CLEARED-DBTL3_C_Media_Designs_DMR.ipynb` |
| AMBRC1 | `CLEARED-AMBRC1_select_designs.ipynb` |
| C2 | `CLEARED-DBTL_AMBR_C2_recommendations.ipynb` |
| Final | `Final_notebook_for_MS.ipynb` |

## Shared inputs (`data/`)

| File | Contents | Used by |
| --- | --- | --- |
| `Rhodo_media_bounds.csv` | Lower/upper bounds of the media components (Urea, MgCl2, DMR/sugars) | all notebooks |
| `Rhodo_media_bounds_low_DMR.csv` | Bounds for the low-DMR exploitation recommendations | DBTL2 |
| `Rhodo_media_bound_high_DMR.csv` | Bounds for the high-DMR exploitation recommendations | DBTL2 |
| `Rhodo_media_bounds_factor.csv` | Factor levels for the initial DBTL1 design | DBTL1 |
| `standard_recipe_concentrations.csv` | Concentrations of the standard (control) medium | all notebooks |

## BioLector DBTL cycles

| File | Contents | Written by | Used by |
| --- | --- | --- | --- |
| `Exp01-Exp04/data_exp_01.csv` … `data_exp_04.csv` | Measured media compositions and 3HP titers of BioLector DBTL1-4 | (experimental data) | Final, C2, AMBRC1, DBTL3 |
| `DBTL1/recommendations_initial.csv` | Initial DBTL1 media designs | DBTL1 | DBTL1 |
| `DBTL1/target_concentrations.csv` | DBTL1 designs as stock-solution target concentrations | DBTL1 | DBTL1 |
| `DBTL1/designs_pairwise.png` | Pairwise plot of the DBTL1 designs | DBTL1 | — |
| `DBTL1/art.cpkl` | ART object saved automatically while building the DBTL1 designs | DBTL1 | — |
| `DBTL1/Midnight_exp-01-results_growth rate_20240314.csv` | DBTL1 BioLector results used to train the DBTL2 model | (experimental data) | DBTL2 |
| `DBTL2/art_DBTL2.cpkl` | ART model trained on DBTL1 (used to recommend DBTL2 media) | DBTL2 (only if `retrain_model = True`) | DBTL2 |
| `DBTL2/art.cpkl` | ART object saved automatically during DBTL2 model building; not loaded by any notebook | DBTL2 | — |
| `DBTL2/recommendations_DBTL2.csv` | DBTL2 media recommendations that were tested | DBTL2 (only if `overwrite_outputs = True`) | — |
| `DBTL2/target_concentrations.csv` | DBTL2 recommendations as stock-solution target concentrations | DBTL2 (only if `overwrite_outputs = True`) | — |
| `DBTL2/train_pred.csv` | DBTL2 model predictions on its training data | DBTL2 (only if `overwrite_outputs = True`) | — |
| `DBTL2/*metric_3HP[gl].csv`, `DBTL2/predictions_vs_observations*.png` | ART fit / cross-validation metrics and plots for `art_DBTL2.cpkl` | ART (auto-saved) | — |
| `DBTL3/target_concentrations.csv` | DBTL3 media designs as stock-solution target concentrations (with corrected MgCl2) | DBTL3 | — |

## Ambr250 campaigns

| File | Contents | Written by | Used by |
| --- | --- | --- | --- |
| `DBTL_AMBR_C1/recommendations.csv` | BioLector conditions selected for Ambr250 campaign 1 | AMBRC1 | — |
| `DBTL_AMBR_C1/3HP_results_averaged.csv` | Campaign 1 final titers (Ambr250 vs BioLector) | (experimental data) | Final, C2 |
| `DBTL_AMBR_C1/3HP_results_time_series.xlsx` | Campaign 1 glucose / xylose / 3HP time series | (experimental data) | Final |
| `DBTL_AMBR_C1/scale_up_prediction.csv` | Campaign 1 data with BioLector-model predictions | C2 | — |
| `DBTL_AMBR_C2/3HP_results_time_series.xlsx` | Campaign 2 glucose / xylose / 3HP time series | (experimental data) | Final |
| `DBTL_AMBR_C2/all_recommendations.csv` | Campaign 2 candidate media (unsorted) | C2 (earlier run) | — |
| `DBTL_AMBR_C2/all_recommendations_sorted.csv` | Campaign 2 candidate media, sorted; the media run in campaign 2 (Figure S2) | C2 (earlier run) | C2 |
| `DBTL_AMBR_C2/all_recommendations_new*.csv` | Output of a later re-run of the C2 recommendation step (not used for the experiment) | C2 (writes are commented out) | — |
| `DBTL_AMBR_C2/art_Exp123.cpkl` | BioLector model (Model 1) trained on DBTL1-3, as used in C2 | C2 | C2 |
| `DBTL_AMBR_C2/art_ambr_no_biolector.cpkl` | Ambr250 model without the BioLector input (Model 2a) | C2 | C2 |
| `DBTL_AMBR_C2/art_ambr_yes_biolector.cpkl` | Ambr250 model with the BioLector prediction as input (Model 2b) | C2 | C2 |
| `DBTL_AMBR_C2/*metric_3HP*.csv`, `DBTL_AMBR_C2/predictions_vs_observations*.png` | ART fit / cross-validation metrics and plots | ART (auto-saved) | — |

## 2 L run

| File | Contents | Used by |
| --- | --- | --- |
| `2L_run/raw_data.csv` | 2 L bioreactor time series | Final (Figure 6) |

## Manuscript figures and models (`data/final_plots/`)

### Figures (written by Final unless noted)

| File | Paper figure |
| --- | --- |
| `Figure_2.png` | Figure 2: BioLector DBTL1-3 titers |
| `Figure_3.png`, `Figure_3.pdf` | Figure 3: panels A and B combined, with "DBTL 1-3" / "DBTL 1-4" titles |
| `Figure_3A.png`, `Figure_3B.png` | Figure 3A, 3B: cross-validated predictions, DBTL1-3 and DBTL1-4 models |
| `Figure_4A-D.png` | Figure 4A-D: Ambr250 campaign 1 time series |
| `Figure_5A-F.png`, `Figure_5G.png` | Figure 5: Ambr250 campaign 2 time series and model comparison |
| `Figure_6.png`, `Figure_6.pdf` | Figure 6: 2 L scale-up |
| `Figure_S1.png` | Figure S1: DMR vs synthetic hydrolysate |
| `Figure_S2.png` | Figure S2: Ambr250 campaign 2 recommendations (written by C2) |
| `Figure_S3A-C.png`, `Figure_S3A-C.pdf` | Figure S3: media performance rank at each scale |
| `Figure_S4.png`, `Figure_S4.pdf` | Figure S4: panels A-C combined, with "DBTL 1" / "DBTL 1-2" / "DBTL 1-3" titles |
| `Figure_S4A-C.png` | Figure S4A-C: cross-validated predictions, DBTL1, DBTL1-2, DBTL1-3 models |
| `Figure_S5.png`, `Figure_S5.pdf` | Figure S5: BioLector vs Ambr250 R² |

### ART models

| File | Training data | Used for |
| --- | --- | --- |
| `art_Exp123.cpkl` | BioLector DBTL1-3 | Model 1: BioLector titer predictions in Figures 4, 5, 6, S3 and S5 |
| `art_Exp1.cpkl` | BioLector DBTL1 (8-fold CV, seed 42) | Figure S4A |
| `art_Exp12.cpkl` | BioLector DBTL1-2 (10-fold CV, seed 42) | Figure S4B |
| `art_Exp123_cv.cpkl` | BioLector DBTL1-3 (10-fold CV, seed 42) | Figures 3A and S4C |
| `art_Exp1234.cpkl` | BioLector DBTL1-4 (10-fold CV, seed 42) | Figure 3B |
| `art_exp05_no_biolec.cpkl` | Ambr250 campaign 1, without BioLector input | Model 2a (Figures 4, 5, S3B) |
| `art_exp05_yes_biolec.cpkl` | Ambr250 campaign 1, with BioLector prediction as input | Model 2b (Figures 4, 5, 6, S3C, S5) |
| `art_exp05_06.cpkl` | Ambr250 campaigns 1+2, with BioLector input | Media prediction for the 2 L run (Figure 6 section) |
| `art_exp05_06_no_tpot.cpkl`, `art_exp05_06_no_tpot_no_biolector.cpkl` | Ambr250 campaigns 1+2, without TPOT models (with / without BioLector input) | Comparison models in the Figure 6 section |
