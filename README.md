# Selective ECG classification across sampling rates

**Habib Hamam · v1.0.0 · MIT**

How much coverage is retained when the choice of ECG processing pipeline can depend on the recording? This software tests every routing rule on a fixed partition of the available information. A dynamic program computes the largest exact binomial tail without enumerating all rules.

## Reproduce the study

Use Python 3.11 or 3.12 in a fresh virtual environment. Install the dependencies with `python -m pip install -r requirements.txt` and launch `jupyter lab`. Download both notebooks locally if the web preview is unavailable.

1. **[Patient-level analysis](ECG_Cohort_Executed.ipynb)**. Download the complete [PTB-XL 1.0.3 ZIP](https://physionet.org/content/ptb-xl/1.0.3/) and set the environment variable `PTBXL_ZIP` to its absolute path before launching Jupyter. On Colab, put `ptb-xl-1.0.3.zip` in `MyDrive/Datasets`. Run all cells in order. The notebook checks the release, re-scores the waveforms with nine archived networks, reconstructs the evaluation splits and uses one recording per patient. No retraining is needed.
2. **[Archived score replay](ECG_Routing_Executed.ipynb)**. Run independently without waveform downloads. This record-level comparison includes exhaustive checks of the count recursion. Its denominators differ from the patient-level study.
3. **[Analysis files](Analysis.zip)**. Extract into an empty directory. From that directory run `python verify.py` to check the exact algorithm and pilot replay. Run `python patient_figures.py` to regenerate the manuscript plots in the parent directory's Figures folder. The 12 patient-level summary tables are in `patient_results/`. The historical record-level tables are in `results/`.

## Reference results

Among 1,877 test patients, the table counts those accepted by every pipeline at the selected thresholds. The selective error target and test level were both 5%.

| Training seed | Class and confidence | Quality and device | Label-aware oracle |
|---|---:|---:|---:|
| 0 | 496 | 552 | 352 |
| 1 | 502 | 562 | 453 |
| 2 | 531 | 310 | 310 |

The seeds share the same patients. No threshold passed the separate normal-only test for either observable family. These retrospective results have no external validation. This software is for research use.

## Data and attribution

The notebooks embed model checkpoints and archived score arrays as needed. The arrays contain probabilities, binary labels and split indicators without patient identifiers. Raw ECGs and the reconstructed patient linkage table are excluded. Keep locally generated row-level files under Outputs private.

The MIT license covers the software. PTB-XL retains its [CC BY 4.0 license](https://creativecommons.org/licenses/by/4.0/). The software derives scores, binary classes and aggregate statistics from the recordings and annotations.

Wagner P, Strodthoff N, Bousseljot R-D, Samek W, Schaeffter T. [PTB-XL, a large publicly available electrocardiography dataset, v1.0.3](https://doi.org/10.13026/kfzx-aw45). PhysioNet, 2022. [Dataset paper](https://doi.org/10.1038/s41597-020-0495-6).

## Software citation

Hamam, Habib (2026). *Selective ECG classification across sampling rates* (v1.0.0). [GitHub](https://github.com/hamamh66/ecg-routing-risk).
