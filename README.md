# CIC-IDS2017 intrusion detection
Bekarys Kazybekov, Merey Sagimbay, Bekzat Mukash · CS-2418 · Deep Learning in Cybersecurity
https://github.com/befru1/DLC-A1-CS2418

## Team contributions

| Contributor | Tasks | Notebooks |
| --- | --- | --- |
| Bekarys Kazybekov | 1–2. Audit and preparation | 01, 02 |
| Merey Sagimbay | 3–4. Classical baselines and MLP | 03, 04 |
| Bekzat Mukash | 5–6. Evaluation and leakage experiment | 05 |

Bekarys initially committed the team’s files in the [original repository](https://github.com/befru1/DLC-Assignment-1). This repository starts with notebooks 01 and 02 from revision b067345. Appendix B lists the team repository commits for each contributor. The instructions below describe the complete project with all five notebooks.

## Environment
The experiments ran on a 12-core Apple M6 CPU with 24 GB RAM, Python 3.15.3 and PyTorch using two CPU threads. Allow about 15–30 minutes for the full workflow on comparable hardware. Shut down each kernel after saving to release memory.

## Setup
Download MachineLearningCSV.zip and MachineLearningCSV.md5 from https://www.unb.ca/cic/datasets/ids-2017.html under CIC-IDS-2017/CSVs. In the download folder run md5 MachineLearningCSV.zip and compare with the supplied checksum, which may name MachineLearningCVE.zip. Verified MD5 4f83860afbf29cac8163854095bf6cf7. Extract eight CSV files directly to data/MachineLearningCVE/ with original filenames. Keep data/ local.

From the project root on macOS run:

    python3.15 -m venv .venv
    source .venv/bin/activate
    python -m pip install -r requirements.txt
    jupyter notebook

Open each file from notebooks/ in a fresh kernel with notebooks/ as the working directory. Run all cells in order.

1. 01_data_audit.ipynb inspects the raw data.
2. 02_clean_split.ipynb creates data/processed/ arrays and results/split_manifest.npz.
3. 03_classical_baselines.ipynb trains both baselines and records validation grids.
4. 04_mlp.ipynb trains three seeds and saves learning curves and checkpoints.
5. 05_evaluation_and_leakage.ipynb selects F1 thresholds on validation, scores each model on the clean test split, inspects errors and runs a separate naive experiment.

Manifest keys train, validation and test contain original zero-based indices after concatenating files in sorted filename order. Use df.loc[indices] before resetting any index. Reproduction replaces matching outputs. Use a fresh copy. Seed 42 controls splits and classical models. MLP seeds are 42, 123 and 2026. AP denotes average precision. Do not retune on test data.

Aggregate tables and figures are in results/. Only the aggregate CSV files listed in .gitignore are exempt from the CSV exclusion. Checkpoints in models/ can be regenerated. The Moodle archive includes git_history.txt with full commit IDs for this repository.

## Saved execution history

Notebook 05 contains the original outputs for cells 10–20 and a later run of the first nine cells (counters 22–30). The counters record the actual order of execution. The first nine cells load the models, select thresholds, measure prediction time and evaluate the classifiers. The remaining cells analyse the results and run the separate leakage experiment. For reproduction, use the displayed order in a fresh kernel. Keep the validation thresholds fixed when evaluating the test split.

## Reading the outputs
The original evaluation used test AP to pick the model for error analysis. The saved code uses validation AP following revision 5a640fc in the original repository. Both selected gradient boosting. Test scoring was repeated during verification. No model or threshold was changed on the basis of that check. Timing varies across runs. final_test_results.csv uses the latest timings. leakage_comparison.csv retains the original paired timings.

Check that the three pairwise hash overlaps are zero before and after preprocessing. The original flow files and generated arrays are deliberately excluded from the submission. Only the split manifest is included. The naive experiment is intentionally invalid for deployment and is separate from the clean evaluation.

## Sources and assistance
The experiments use NumPy, pandas, scikit-learn, Matplotlib, joblib and PyTorch. OpenAI ChatGPT (Codex) assisted with code, troubleshooting, checking outputs and documentation. See Appendix B of the report for the scope of assistance.

Data citation: I. Sharafaldin, A. H. Lashkari and A. A. Ghorbani, “Toward Generating a New Intrusion Detection Dataset and Intrusion Traffic Characterization,” ICISSP, 2018.
