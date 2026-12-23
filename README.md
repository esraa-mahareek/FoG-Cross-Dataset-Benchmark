# FoG prediction benchmark: code and results

Code and results for the paper *How Far Ahead Can Freezing of Gait Be Predicted? A Cross-Dataset Benchmark of Single Lower-Back Accelerometer Models for Preventive Cueing in Parkinson's Disease* (Mahareek & Elpeltagy).

## Folder layout

```
notebooks/            Kaggle notebooks that produced every result in the paper
  01_Our_Models_Fusion_FewShot.ipynb   GBM, CNN, TCN, avg, stack, fusion, concat, +sn, few-shot
  02_Published_Methods.ipynb           Bächlin 2010, Naghavi 2019, Kaggle 8th and 1st place
  03_Recent_Methods.ipynb              Borzì 2025 light CNN, WaveFoG 2026, FM-FoG 2025
  04_Risk_Cueing.ipynb                 risk-gated cueing (H = 10/30/60 s), coverage vs. cue burden
results/              outputs of the four notebooks (CSV tables + test-set predictions)
  01_our_models_fusion_fewshot/        results.csv, summary.csv, paired_tests.csv, threshold_sweep.csv,
                                       gate_by_class.csv, fewshot_*.csv, preds/*.npz
  02_published_methods/                results.csv, compare_*.csv, paired_tests_vs_published.csv, preds/
  03_recent_methods/                   results.csv, compare_*.csv, paired_tests_vs_recent.csv, preds/
  04_risk_cueing/                      risk_summary*.csv, risk_curves.csv, risk_tests.csv, scores/
  summary/                             all_auc_pre.csv (all 14 models x 8 settings), gate_by_class.csv,
                                       result_numbers.json (numbers quoted in the paper)
figure_code/          scripts that draw the paper figures
figures/              Figure1.png ... Figure14.png as they appear in the paper
paper/                the manuscript (.docx)
earlier_experiments/  Phase-1 benchmark and v4 ensemble notebooks (preliminary; not reported in the paper)
```

## Where each table and figure comes from

| Paper item | Source |
|---|---|
| Table 4 (datasets) | notebook 01, `sanity.csv` |
| Table 6 (pre-FoG AUC of our models) | notebook 01, `summary.csv` / `results.csv` |
| Table 7, Figure 8 (episode level, threshold sweep) | notebook 01, `results.csv`, `threshold_sweep.csv` |
| Figure 7 (gate weights) | notebook 01, `gate_by_class.csv`; drawn by `figure_code/fig07_11_12_14_results.py` |
| Figure 9 (few-shot) | notebook 01, `fewshot_summary.csv`, `fewshot_tests.csv` |
| Table 8, Figure 10 (comparison) | notebooks 02 + 03, `compare_auc_pre.csv`; `results/summary/all_auc_pre.csv` |
| Figure 11 (AUC heatmap), Figure 12 (per-patient differences) | `figure_code/fig07_11_12_14_results.py` (uses `preds/`) |
| Paired tests (Section 5.4) | `paired_tests_vs_published.csv`, `paired_tests_vs_recent.csv` |
| Table 9, Figures 13–14 (risk-gated cueing) | notebook 04, `risk_summary_mean.csv`, `risk_curves.csv`, `risk_tests.csv` |
| Figure 1 (intro timeline), Figure 2 (pipeline), Figure 4 (architecture) | `figure_code/fig01_intro_timeline.py`, `fig02_pipeline.py`, `fig04_architecture.py` |

Figures 3, 5, 6, 8, 9, 10 and 13 are included as images in `figures/`; their numbers are in the CSV files listed above.

## How to run the notebooks on Kaggle

1. Open the Kaggle competition *Parkinson's Freezing of Gait Prediction* (`tlvmc-parkinsons-freezing-gait-prediction`) and accept its rules.
2. *File > Import Notebook* and upload one notebook.
3. *Add Input > Competitions >* "Parkinson's Freezing of Gait Prediction".
4. Settings: *Accelerator = GPU T4 x2*, *Internet = On* (Daphnet is downloaded from the UCI repository).
5. Optional checkpoints: *Add-ons > Secrets*, add `KAGGLE_USERNAME` and `KAGGLE_KEY` and attach them to the notebook. Finished folds are then saved to a private Kaggle dataset, so an interrupted session resumes where it stopped. Never write the key into the notebook itself.
6. *Run All*. Results are written to `/kaggle/working/` in the same layout as `results/`.

Run notebook 01 first; notebooks 02 and 03 reuse its folds and validation splits, so every model is evaluated on exactly the same windows. Notebook 04 is independent.

All runs use a fixed seed (0). The public datasets are not redistributed here; the notebooks download or read them directly.

## Regenerating the result figures

```
pip install numpy pandas matplotlib scipy
python figure_code/fig07_11_12_14_results.py
```

The script reads `results/` and writes the figure PNGs to the current folder.

## Prediction files (`preds/*.npz`)

Each file holds the test-set windows of one model in one setting (all folds pooled): `label` (0 normal, 1 pre-FoG, 2 FoG), `prob` (class probabilities, n × 3), `subject` (patient id), `index` (window index) and `threshold` (the validation threshold). Window-level and per-patient metrics can be recomputed from these files without retraining.
