# Research data: An Integrated Blind Wavelet-Domain Watermarking Framework for Chest Radiographs with Pilot-Based Rotation Synchronization and Error-Protected Text

**Authors:** Reda Alout and Habib Ayad, Laboratory of Computer Science, Artificial Intelligence and Cybersecurity, École Normale Supérieure de l'Enseignement Technique (ENSET), Hassan II University of Casablanca, BP 159, Boulevard Hassan II, Mohammedia, Morocco.

**Purpose:** this record holds the result files and experiment records that support the article of the same title, submitted to *Signal, Image and Video Processing*.

**Version 4 (2026-12-14).** All result files and the notebook come from a new top-to-bottom run of the research notebook in which both tree ensembles were retrained (training time 8,378 s), in a newer software environment (Python 3.13.17, numpy 2.5.5, scipy 1.18.1, scikit-learn 1.10.0, opencv-python 5.1.0.95, PyWavelets 1.10.0; `metadata/environment_information.txt`). Code, settings, seeds, splits and test images are unchanged, and the vote-based main-evaluation outcomes are identical to those of version 3 on all 2,700 image-condition pairs. With the retrained models the learned receiver recovered 2,393 of 2,600 identifiers in the main evaluation (93 at JPEG 30) instead of 2,391 (91); validation accuracy was 0.7494 (logo) and 0.8617 (text) instead of 0.7504 and 0.8615; and the two serialized models occupy 645,272,898 bytes. Some outcomes that do not use the trees (for example the non-blind reference, the external baselines and the decoder ablation with the rotation search off) also differ slightly, which is consistent with the change of software versions; the cause was not established. The models of version 3 were not kept. The files of version 3 (commit 81fb3da0) are no longer in this repository; the tree outcomes of that run are given in Online Resource 2 of the article (`decoder_comparison_details_earlier_run.csv`). `results/main_experiment/blind_ml_config.json` is still the configuration file of version 3; the configuration file written by the version-4 run is not included.

Version-4 modifications relative to the notebook outputs follow §12: in the result files with a `cover_path` column and in the saved notebook outputs, the private Windows home folder was replaced by `<HOME>` (22 occurrences in the notebook, all in saved outputs; cell sources, execution counts and metadata unchanged). SHA-256 of the original notebook: `def4ff96e4427170491466162e24ce5cfd9637046d88247c562f102289a02edb`; of the archived one: `3ad76ac15356daf464f512ed6deb6f117cdd5c4535cec3265af9f3b1680e1709`. Result files with a substituted path (original, archived SHA-256):

| File | Original | Archived |
|---|---|---|
| `results/bch_ablation/section11l_bch_rep_ablation_details.csv` | `eefb9f06980368790b58d3ce1fafbfa0f7460884be2ef7d3cc938ed9fedadfbb` | `492ecc099d4d4ce713399f610374c870f1f6527211def5d47eefe67cc1b648cc` |
| `results/decoder_ablation/section14e_ablation_details.csv` | `fc8be7872869903f505a58efb4571c66197e3d2b4d17ed850e9a0ed2929ed769` | `da88d034e4131be4f267d19d865eb6ceb6d6adc6f1a2bb01c5f45581658cdbf8` |
| `results/false_positives/false_positive_unmarked_covers.csv` | `30d498d5fc9b490128e907faffdb6d7659838f0d240704bf67911960689e13a2` | `2746c12bed8c15599b73566d07271833f4ead5a986f6b4c485faf73a5c64b467` |
| `results/main_experiment/blind_ml_attacks_long.csv` | `5954838a961b5da64bbb65f7209a9839b8f4fb28668b918c934302b63ac5fbfa` | `c927829dc5090531ebeb62b1dc7af29f09c470d77d21256ccde4e05bb4d015c6` |
| `results/main_experiment/blind_ml_summary_cases.csv` | `81a313a5f772e51c06ab714dcc45ce447bcb264b3709a0c6fe0028f5bd5d248d` | `7a6f7babb8cb7323c3ff4a16026cd0a7dea85310916c18492760ff91ec9df673` |

The paragraphs below were written for version 3 and describe that run where they give run dates, timings or software versions.

**Version 3 (2026-12-04).** All result files and the notebook come from a complete new run of the research notebook (configuration created 2026-12-03 at 12:27:27), and the split lists were rebuilt for it. The covers are now split **by patient**: no patient appears in more than one of the training, validation and test sets. These files replaced those of version 2 (2026-12-01) and version 1 (2026-11-12), which are no longer in this repository. What changed and why is described in §9 and in `metadata/provenance_report.md`.

---

## 1. What this record contains

- the result files written by the research notebook (`results/`), byte-for-byte except for one documented path substitution (§12);
- the research notebook `DWT_SVD_Watermarking.ipynb` that wrote these files, with its saved outputs (§7, §12);
- the cover and logo split lists and the logo assignment (`metadata/splits/`);
- a manifest of every result file with its experiment, run, notebook cell and manuscript reference (`metadata/experiment_manifest.csv`);
- the software environment (`metadata/environment_information.txt`) and a provenance and verification report (`metadata/provenance_report.md`);
- `CHECKSUMS.sha256` for all files.

It contains **no medical images and no logo images** (§6). The trained models are not part of this record (§7).

## 2. Directory structure

```text
blind-watermarking-chest-xray-data/
├── README.md
├── CHECKSUMS.sha256
├── DWT_SVD_Watermarking.ipynb    research notebook (all experiments)
├── results/
│   ├── main_experiment/          Tables 3, 8, 9; Figs. 3, 5, 6
│   ├── statistical_analysis/     Table 12
│   ├── decoder_ablation/         Tables 4, 5, 9, 13; Fig. 4
│   ├── quality_operating_point/  Tables 9, 13
│   ├── baselines/                Table 13; Sect. 5.6
│   ├── bch_ablation/             Tables 9, 10
│   ├── synchronization/          Tables 6, 7; Sect. 5.3
│   ├── random_payloads/          Tables 9, 11
│   ├── key_sensitivity/          Sect. 5.7
│   ├── false_positives/          Sect. 5.7
│   ├── feature_importance/       Fig. 7
│   └── payload_and_audit/        Table 14; Sect. 3.6
└── metadata/
    ├── experiment_manifest.csv
    ├── environment_information.txt
    ├── provenance_report.md
    └── splits/
```

## 3. Experiments and runs

Covers are 512 × 512 grayscale chest radiographs. The 700 covers are split into 500 training, 100 validation and 100 test covers, from 433, 87 and 89 patients respectively. The evaluation suite has 27 conditions: no attack plus 26 attacks, of which 6 are rotations. The embedded 96-bit text is the 12-character message `CHU Casa R01`, except in the random-message experiment. Several independent runs exist; **do not mix them**:

| Run | Covers | Embedding key | Stored in | Manuscript |
|---|---|---|---|---|
| Main evaluation | 100 test | one key per cover (`'test-case'`, 2025, i) | `main_experiment/` | Tables 3, 8, 9; Figs. 3, 5, 6; abstract |
| Decoder and synchronization ablation | 100 test | one key per cover (`'abl-test-case'`, i) | `decoder_ablation/`, `statistical_analysis/` | Tables 4, 5, 9, 12, 13; Fig. 4 |
| Quality-oriented point (R_img = 1) | 100 test | same keys as the decoder ablation | `quality_operating_point/` | Tables 9, 13 |
| Coding-layer ablation (BCH, repetition) | 100 test | single key (seed 2025) | `bch_ablation/` | Tables 9, 10 |
| External baselines | calibration: 10 validation; evaluation: 100 test | fixed positions (seed 2025) | `baselines/` | Table 13; Sect. 5.6 |
| Synchronization threshold tuning | first 20 validation | one key per cover (`'synctune'`) | `synchronization/sync_*` | Sect. 5.3 |
| Off-grid rotations | first 50 test | single key | `synchronization/offgrid_*` | Table 6 |
| Rotation followed by JPEG | first 20 test | single key | `synchronization/combined_*` | Table 7 |
| Random 96-bit messages | first 20 test | single key | `random_payloads/` | Tables 9, 11 |
| Key sensitivity | first 50 test | correct vs wrong per-cover key | `key_sensitivity/` | Sect. 5.7 |
| False positives on unmarked covers | 100 test, not watermarked | main-evaluation key of each cover | `false_positives/` | Sect. 5.7 |
| Permutation importance | validation | — | `feature_importance/` | Fig. 7 |

`metadata/experiment_manifest.csv` gives, for each file, the notebook cell, run, partition, number of covers, conditions, metrics, manuscript reference and validation status.

## 4. Column labels

The notebook writes some labels in French:

| Label | Meaning |
|---|---|
| `Methode`, `Variante`, `Attaque`, `Famille` | method, variant, attack (condition), family |
| `Blind + ML` / `Blind sans ML` / `Non-blind actuel` | complete decoder / vote-based comparator / non-blind reference |
| `Blind + ML complet`, `image seul`, `texte seul` | both learned decoders, image decoder only, text decoder only |
| `Blind vote-hard (sans soft)` | majority vote with hard reconstruction |
| `pilotes ON` / `pilotes OFF` | pilot search enabled / disabled |
| `Sans BCH`, `Sans répétition image`, `Sans répétition texte` | without BCH, without image repetition, without text repetition |
| `NC attaques`, `BER attaques` | mean over the 26 attacks of one cover |
| `PSNR_cible` | target PSNR of a baseline calibration |
| `RDWT-SVD bloc (baseline)` | the **block DWT-SVD** baseline of the manuscript: a simplified re-implementation on a single-level decimated DWT with 4 × 4 blocks (historical label) |
| `R_img=5 (ce run)` | the proposed configuration (R_img = 5), from the decoder-ablation run whose keys the quality-oriented point reuses |
| `vote` / `full` (false positives) | vote-based comparator / complete decoder |
| `Cropping 10%`, `Cropping 25%` | occlusion by a black square (not a geometric crop) |
| `Scaling 0.5x`, `Scaling 1.5x` | resampling round trip (output stays 512 × 512) |
| `faux positifs (non-rot)`, `echecs (rotations)`, `erreur totale` | false-positive rate, failure rate, total error rate |
| `bonne cle`, `cle fausse` | correct key, wrong key |
| `Insertion`, `Extraction`, `Entraînement`, `Modèles` | embedding, extraction, training, models |
| `Oui` / `Non` | yes / no |

## 5. Mapping between results and the manuscript

| Manuscript item | File(s) |
|---|---|
| Table 3 | `main_experiment/blind_ml_summary_by_method.csv`, `blind_ml_summary_cases.csv` |
| Fig. 3 | cover chosen from `main_experiment/blind_ml_summary_cases.csv` (case 18); the image is regenerated by notebook cell 77 and is not included |
| Table 4 | `decoder_ablation/section14e_ablation_details.csv` |
| Table 5, Fig. 4 | `decoder_ablation/section14e_ablation_summary.csv`, `section14e_ablation_details.csv` |
| Table 6 | `synchronization/offgrid_rotation_details.csv`, `offgrid_rotation_summary.csv` |
| Table 7 | `synchronization/combined_attack_details.csv`, `combined_attack_summary.csv` |
| Table 8, Figs. 5, 6 | `main_experiment/blind_ml_attacks_long.csv`, `blind_ml_attack_by_method.csv`, `section11j_per_attack_gain_table.csv` |
| Table 9 | `main_experiment/blind_ml_attacks_long.csv`, `decoder_ablation/section14e_ablation_details.csv`, `bch_ablation/section11l_bch_rep_ablation_details.csv`, `quality_operating_point/quality_point_details.csv`, `random_payloads/random_payload_details.csv` |
| Table 10 | `bch_ablation/*` |
| Table 11 | `random_payloads/*` |
| Table 12 | `statistical_analysis/section14e_ml_gain_stats.csv`, `section14e_per_image_paired_tests.csv` |
| Table 13 | `baselines/*`, `decoder_ablation/proposed_by_family.csv`, `decoder_ablation/section14e_ablation_details.csv`, `quality_operating_point/*` |
| Table 14 | `payload_and_audit/section11m_payload_size_table.csv`, `section11m_runtime_table.csv` |
| Fig. 7 | `feature_importance/feature_importance_text.csv` |
| Sect. 3.6 | `payload_and_audit/section11m_blindness_verification_table.csv` |
| Sect. 4.1 | `metadata/splits/*` |
| Sect. 5.3 | `synchronization/sync_hysteresis_tuning.csv`, `sync_angle_by_attack.csv` |
| Sect. 5.7 | `key_sensitivity/key_sensitivity.csv`, `false_positives/false_positive_unmarked_covers.csv` |

Tables 1 and 2 contain no experimental results; Figs. 1 and 2 are diagrams of the method.

## 6. Datasets (not included)

- **Covers:** Kaggle "Chest X-Ray Images (Pneumonia)", https://www.kaggle.com/datasets/paultimothymooney/chest-xray-pneumonia (`paultimothymooney/chest-xray-pneumonia`, version 2, 5,856 images). The data were originally deposited at Mendeley Data by Kermany *et al.* (2018), https://doi.org/10.17632/rscbjbr9sj.2, under the CC BY 4.0 licence.
- **Logos:** Kaggle "copyright-logo", https://www.kaggle.com/datasets/bibekcse/copyright-logo (`bibekcse/copyright-logo`, 57 images). The uploader specifies no licence, so the logos are not redistributed here.
- **How to obtain them:** download both datasets from Kaggle under their own terms. `metadata/splits/` lists the covers of each split and the logo assigned to each cover. Each line is the path of one file inside the downloaded Kaggle dataset, for example `chest_xray/train/NORMAL/IM-0702-0001.jpeg` for a cover and `Copyright logo/10.png` for a logo.
- **Kaggle folders are not the splits of this study:** the 700 covers were drawn from the Kaggle `train`, `val` and `test` folders and then re-partitioned by patient (Sect. 4.1 of the article). The split of a cover is given by the file that lists it (`train_covers.txt`, `val_covers.txt` or `test_covers.txt`), not by its Kaggle folder name; for instance, 85 of the 100 covers of `test_covers.txt` are under `chest_xray/train/`.
- **Patient identifier:** the dataset gives no patient metadata, so the notebook deduces the patient from the file name: `personN_bacteria_…` and `personN_virus_…` belong to patient N, and `IM-N-…` and `NORMAL2-IM-N-…` to normal subject N.

## 7. Trained models and source code

- **Trained models:** not included in this record. They occupy 459,753,724 bytes (`payload_and_audit/section11m_payload_size_table.csv`); their compressed size was not recorded in this run. Running the notebook retrains them.
- **Source code:** the research notebook `DWT_SVD_Watermarking.ipynb` (79 cells: 52 code, 27 Markdown) is included, with the outputs of the run described in `metadata/provenance_report.md`. `metadata/experiment_manifest.csv` gives the notebook cell that writes each result file.

## 8. Dependencies

See `metadata/environment_information.txt`. Main packages of the run: Python 3.11.9, numpy 2.4.4, scipy 1.17.1, scikit-learn 1.9.0, scikit-image 0.26.0, opencv-python 4.13.0.92, PyWavelets 1.9.0, pandas 3.0.3, matplotlib 3.10.9.

## 9. Changes from version 2 and observed reproducibility

- **Why the values changed.** In version 2 the 700 covers were split image by image: 19 of the 100 test covers shared a patient with the training or validation images. In version 3 the split function (notebook cell 35) groups the same 700 covers by patient, shuffles the patients with the seed 2025 and fills the training, validation and test sets in turn. A new cell 36 checks that no patient is shared. The 100 test covers changed: 20 were test covers in version 2, 17 were validation covers and 63 were training covers. The cell that regenerates Fig. 3 (cell 77) now reads the cover from the saved results instead of recomputing the split. The notebook was then run from top to bottom and the models were retrained, so every experiment has new values.
- **Unchanged code.** The method, the parameters, the message, the keys and the seeds are those of version 2. Apart from cells 35, 36 and 77, the code of the notebook is identical.
- **Unchanged files.** `synchronization/sync_angle_by_attack.csv` and `payload_and_audit/section11m_blindness_verification_table.csv` are byte-identical to versions 1 and 2. The external-baseline files changed this time, because they use the new test covers and are calibrated on the first 10 new validation covers.
- **Reproducibility.** Version 3 comes from a single run, which has not been repeated, so its byte-level reproducibility has not been checked. Version 1 was reproduced byte for byte by a full re-run (2026-10-26), apart from the intentionally corrected coding-layer ablation, the run-time table and the creation date in the configuration file.

## 10. Verifying integrity

```bash
cd blind-watermarking-chest-xray-data
sha256sum -c CHECKSUMS.sha256        # Linux / macOS / Git Bash
```

## 11. Results verification

All summary files were recomputed independently from the per-observation files with Python and pandas, and the split lists were rebuilt from the dataset file listing. All values were reproduced. The only differences come from rounding in per-cover summaries; they are explained in `metadata/provenance_report.md`, together with a standard-deviation definition and how the CSV files must be read to reproduce the p-values exactly.

## 12. Modifications relative to the notebook outputs

- In the five result files that contain a `cover_path` column, the private Windows home folder of the account that ran the experiments was replaced by `<HOME>`. No other byte was changed: line endings and all values are preserved. `metadata/provenance_report.md` gives the SHA-256 of both versions.
- In the saved outputs of `DWT_SVD_Watermarking.ipynb`, the same home folder was replaced by `<HOME>` (96 occurrences, all in saved cell outputs: printed text and displayed tables). No code cell and no other byte was changed. SHA-256 of the original notebook: `514a96f1ed9e78dcf41c7ee4b3bfc50bb947777f9e98c01958e04002145c2ebf`; of the archived one: `ab730b60ec4005352a50fa7f66a6848d01ba2d0d5faafe673181d08a48244260`.
- Byte-identical duplicates written by the notebook under two names were stored once (listed in the provenance report).

## 13. Known limitations

- Per-cover values in `blind_ml_summary_cases.csv` are the means of the 26 already-rounded per-attack values, rounded again to 4 decimals. Each text BER in `blind_ml_attacks_long.csv` is k/96 (k erroneous bits among the 96 information bits) rounded to 4 decimals by the notebook. Consecutive multiples of 1/96 are more than 0.0001 apart, so k = round(96 × BER) is recovered uniquely for every case; the raw bit predictions are not saved, so these counts are a reconstruction from the saved values, not a recount. The exact mean attacked text BER is therefore 6,551 and 10,586 reconstructed bit errors out of 249,600, i.e. 0.026246 (complete decoder) and 0.042412 (vote-based comparator), a relative reduction of 38.12 %. Means of the rounded per-cover values give 0.026212 and 0.042444 (38.24 %), an artefact of the double rounding. The decoder ablation (`decoder_ablation/`) is a separate run whose text BERs are stored at full precision: 10,312 → 6,420 bit errors, a reduction of 37.74 %.
- In `section11l_bch_rep_ablation_summary.csv`, the `*_attacks_std` columns are standard deviations over all (cover, attack) rows, not across covers.
- The QIM-DWT baseline was calibrated with one logo. Its test-set PSNR depends on the embedded logo (per-logo means from 31.3 to 44.0 dB at the 35.91 dB target and from 36.2 to 47.9 dB at the 40.64 dB target) and averages 33.46 / 38.28 dB instead of the 35.91 / 40.64 dB targets.
- The learned image decoder changes the logo BER in 697 of the 2,600 (cover, attack) decodings. Its net effect is +356 correct bits out of 10,649,600 (BER_logo 0.110058 → 0.110025).
- Run-time measurements are machine-dependent. The hardware of the run was not recorded.
- Patients are identified from the file names only (§6). The field `split_rule` of `blind_ml_config.json` still reads "train/val/test by cover image": it is a fixed text that the notebook did not update; the split of this run is by patient.
- One modality (chest X-ray) and one dataset; no clinical evaluation.

## 14. Licence and citation

- **Licence:** the files in this record (results, notebook, metadata and documentation) are released under the Creative Commons Attribution 4.0 International licence (CC BY 4.0, https://creativecommons.org/licenses/by/4.0/). Third-party data are not included: the chest radiographs (Kermany *et al.*, 2018, CC BY 4.0) must be obtained from their source, and the logos (no licence specified by their uploader) are not redistributed.
- **Citation:** cite this record and the article.
