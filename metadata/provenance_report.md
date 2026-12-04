# Provenance and verification report

This report documents where every archived file of version 3 comes from, what changed since version 2, what was changed when the files were archived, what was left out, and how the content was verified. Verification date: 2026-12-04. Table and figure numbers refer to the manuscript submitted to *Signal, Image and Video Processing*.

## 1. Source

- **Notebook:** `DWT_SVD_Watermarking.ipynb` (79 cells: 52 code, 27 Markdown). It was run from top to bottom in one kernel session: execution counts 1–49 in order for cells 2–76, then 53 and 54 for cells 77 and 78, no error output, and one empty final cell.
- **Run dates:** the configuration was created on 2026-12-03 at 12:27:27 (`created_at` in `blind_ml_config.json`). Model training took 8,508.44 s and the main test evaluation 7,718.76 s (outputs of cell 37).
- **Results folder:** `results/` written by that run.

## 2. Runs, keys and seeds

Cell numbers count every cell of the notebook from 1.

| Run | Notebook cell | Covers | Embedding key | Attack-noise seed tag | Archived folder |
|---|---|---|---|---|---|
| Main evaluation | 37 (export: 49, 51, 53) | 100 test | per cover: `_blind_seed('test-case', 2025, i)` | `'eval-attack'` | `main_experiment/` |
| Decoder and synchronization ablation | 38 (stats: 40, 42; families: 60) | 100 test | per cover: `_blind_seed('abl-test-case', i)` | `'ablation-attack'` | `decoder_ablation/`, `statistical_analysis/` |
| Quality-oriented point R_img = 1 | 76 | 100 test | same keys as the decoder ablation | `'ablation-attack'` | `quality_operating_point/` |
| Coding-layer ablation | 71 | 100 test | single default key (`GLOBAL_SEED = 2025`) | per cover `'section11l'` | `bch_ablation/` |
| External baselines | 59 | calibration: first 10 validation; test: 100 | positions seeded by 2025 | `'extbase'` | `baselines/` |
| Synchronization tuning | 58 | first 20 validation | per cover `'synctune'` | `'synctune-attack'` | `synchronization/sync_*` |
| Off-grid rotations | 62 | first 50 test | single default key | — | `synchronization/offgrid_*` |
| Rotation then JPEG | 75 | first 20 test | single default key | `'combo'` | `synchronization/combined_*` |
| Random payloads | 64 | first 20 test | single default key | `'payload'` | `random_payloads/` |
| Key sensitivity | 56 | first 50 test | per cover `'keysens'` vs `'wrongkey'` | — | `key_sensitivity/` |
| False positives | 78 | 100 test, not watermarked | decoded with `_blind_seed('test-case', 2025, i)` | — | `false_positives/` |
| Fig. 3 (watermarked example) | 77 | test case 18 | main-evaluation key of that cover | — | not in this record (image) |
| Permutation importance | 57 | validation | — | — | `feature_importance/` |
| Payload and blindness audit | 55 | — | — | — | `payload_and_audit/` |
| Model training | 37 | 500 train (+ validation for monitoring) | — | — | not in this record |
| Cover split and patient check | 35 (functions), 36 (check) | 700 | — | — | `metadata/splits/` (rebuilt, §7) |

The main evaluation, the decoder ablation and the coding-layer ablation use the same 100 test covers in the same order. They are nonetheless **independent runs** with different keys and attack realizations, so their values differ (for example, exact 96-bit messages at JPEG QF = 30 with the complete decoder: 91/100 in the main evaluation, 91/100 in the decoder ablation and 89/100 in the coding-layer ablation).

## 3. Changes from version 2

**Notebook.** Compared with the notebook of version 2, the code differs only in these points:

- cell 35: `make_article_cover_splits` now splits by patient. It deduces a patient identifier from each file name (`_article_patient_id`: `personN_bacteria_…` or `personN_virus_…` → patient N; `IM-N-…` or `NORMAL2-IM-N-…` → normal subject N), groups the 700 covers by patient, shuffles the patients with `np.random.default_rng(2025)`, fills the training, validation and test sets in that order with whole patients, and shuffles the images of each set with the same generator. `assert_cover_splits_disjoint` now checks that no patient is shared;
- cell 36 (new): calls the split function and prints the check: 500 images from 433 patients, 100 from 87 and 100 from 89, no shared identifier;
- cell 77 (Fig. 3): the cover is now read from `blind_ml_summary_cases.csv` instead of recomputing the split, and the expected cover and values were updated (`person648_virus_1230.jpeg`, PSNR 36.2238 dB, SSIM 0.854149; the cell output confirms them).

Because of the inserted cell, every cell from 36 onward has a number one higher than in version 2.

**Covers.** The pool of 700 covers is the same as in versions 1 and 2; only its partition changed. Of the 100 new test covers, 20 were test covers in version 2, 17 were validation covers and 63 were training covers.

**Effect on the result files.** The models were retrained and every experiment was run again. Two files are byte-identical to versions 1 and 2: `synchronization/sync_angle_by_attack.csv` and `payload_and_audit/section11m_blindness_verification_table.csv`. All other result files changed, including the four external-baseline files, which use the new test covers and are calibrated on the first 10 new validation covers. No file was added or removed.

**Model.** The retrained models occupy 459,753,724 bytes (`section11m_payload_size_table.csv`); those of version 2 occupied 465,036,444 bytes. The compressed size was not recorded. The trained models are not part of this record.

**Reproducibility.** Version 3 comes from a single run that has not been repeated. Version 1 had been reproduced byte for byte by a full re-run on 2026-10-26, except for the intentionally corrected coding-layer ablation (§4), the run-time table and the creation date in the configuration file; its model then differed from the original one in a single byte (the last float of the pickle, a stored validation AUC).

## 4. Correction history: coding-layer ablation (Table 10)

In an early run (before all versions of this record), the context manager `_toggle_bch` did not change the global flag `BLIND_USE_BCH`, so the two "without BCH" variants were evaluated with an inconsistent configuration. The notebook was fixed on 2026-10-23 (`global BLIND_USE_BCH`). All versions of this record come from the corrected code.

## 5. Changes made when archiving

**Path substitution.** In the 5 archived files with a `cover_path` column, the byte string of the private Windows home folder of the account that ran the experiments was replaced by `<HOME>`, once per row. No other byte was changed. Line endings and every value are preserved. In the notebook, the same folder appears in saved outputs only, written with escaped backslashes and sometimes in lower case; each of these occurrences was replaced by `<HOME>`, and the cell sources, execution counts and metadata were checked to be unchanged. Hashes before and after substitution:

| File | Replacements | SHA-256 original | SHA-256 archived |
|---|---|---|---|
| `results/main_experiment/blind_ml_summary_cases.csv` | 300 | `447d1935ed255f2cc1af4aa963845a2a6df2dc7ddd2bb0c2d0a9c3683700bc27` | `45faa8f8ad72439aa60309a0211b6a39205bcc18658a735dcd23e601ced212a1` |
| `results/main_experiment/blind_ml_attacks_long.csv` | 8,100 | `f569bd6805bd339ed39dd97ef5aa1480a46c061209bc6be9487cf57665786794` | `81318795dbb64ba692bb461121c403a847404fc7cb0d88cb7f3cafa50cd12aa9` |
| `results/decoder_ablation/section14e_ablation_details.csv` | 18,900 | `3932aba49e6d6d3a73331704a547e280faa942aae21a9830ee1cb620601412f9` | `4b6f173fabff6ea9c18707052a27ff3914aeceb095fe4d67b3fae86e11f0f343` |
| `results/bch_ablation/section11l_bch_rep_ablation_details.csv` | 13,500 | `c8026282562364f980a26d1444fd0abf6aa535941df26cc859b0cf248adc1c5d` | `a87c7a1995cba1e7d7b484b901af22a24eea721359b777ff44d281b7f9c1ac44` |
| `results/false_positives/false_positive_unmarked_covers.csv` | 200 | `2196f34e45f2e54aca8df9a3e44814b2f1c14c5790bc5c3f38f8fb4459683911` | `97a111cdf4691537941c0369cfd5eb2e41edd163a56ff527d60c8537db73509a` |
| `DWT_SVD_Watermarking.ipynb` (saved cell outputs only) | 96 | `514a96f1ed9e78dcf41c7ee4b3bfc50bb947777f9e98c01958e04002145c2ebf` | `ab730b60ec4005352a50fa7f66a6848d01ba2d0d5faafe673181d08a48244260` |

**Duplicates stored once.** The notebook writes these pairs under two names, with byte-identical content:

| Archived | Not archived (identical copy) |
|---|---|
| `section14e_ablation_details.csv` | `blind_ml_ablation_details.csv` |
| `section14e_ablation_summary.csv` | `blind_ml_ablation_summary.csv` |
| `section14e_ml_gain_stats.csv` | `blind_ml_ml_gain_stats.csv` |

## 6. Files not archived, and why

| File | Reason |
|---|---|
| `blind_extractors.pkl.gz`, `blind_ml_models.pkl` | trained models, not part of this record |
| `claims_allowed_for_article.csv`, `blind_ml_claims_allowed.csv` | hand-written notes printed by the notebook; not results, and partly outdated |
| `blind_ml_article_checklist.csv`, `blind_ml_literature_template.csv` | templates, not results |
| `fairness_of_comparison_table.csv`, `blind_ml_fairness_table.csv` | qualitative description, not results |
| `section11k_literature_comparison_verified.csv` | literature values, not results of this study |
| `section11n_q1_executive_summary.csv` | derived summary of archived files, with rounded or outdated entries |
| `section11i_q1_threshold_check.csv` | internal development targets, not results; not cited in the manuscript |
| PNG figures | figures of the article; `watermarked_example.png` shows a chest radiograph and `qualitative_logos.png` shows third-party logos without a licence |
| chest X-ray and logo images | third-party datasets; see the README |

## 7. Split lists

`metadata/splits/` (`train_covers.txt`, `val_covers.txt`, `test_covers.txt`, `logo_files.txt`, `cover_logo_assignment.csv`) is not written by the notebook. It was rebuilt on 2026-12-04 from the file listing of the Kaggle datasets with the notebook's own code: the cover pool of cell 8 (500 covers drawn from the Kaggle `train` folder, 100 from `test`, and the 16 images of `val` completed by 84 more from `train`, with `np.random.RandomState` seeds 2025, 2026 and 2028), then the patient split of cell 35. Paths are relative to the Kaggle dataset root. Checks:

- `test_covers.txt` equals, in order, the 100 covers recorded in the five version-3 files that store cover paths (main evaluation, decoder ablation, coding-layer ablation, false positives);
- the three lists contain 500, 100 and 100 distinct covers from 433, 87 and 89 patients, as printed by cell 36, and no patient identifier appears in two lists;
- the logo of cover *i* of each list is `logo_files[i mod 57]`, as recorded (`watermark_id`) for the test covers in the main evaluation;
- the same procedure run with the version-2 split function reproduces the version-2 lists byte for byte;
- no result file records the training and validation lists; they come from this rebuild only.

The field `split_rule` of `blind_ml_config.json` still reads "train/val/test by cover image". It is a fixed text that was not updated when cell 35 changed; the split of this run is by patient.

## 8. Independent verification

Every summary file was recomputed from its per-observation file (pandas, scipy; models not loaded):

| Experiment | Values compared | Result |
|---|---|---|
| Main evaluation (Tables 3, 8; summary by method, per-cover summary, per attack, pooled, per-attack gains and their Wilcoxon p-values) | 1,780 | 1,770 exact; 10 per-cover values differ by 1 × 10⁻⁴ because per-cover summaries are rounded to 4 decimals (note 1) |
| Decoder ablation and paired statistics (Tables 4, 5, 12), including Wilcoxon p-values and the seeded bootstrap intervals | 134 | all exact (note 8) |
| Proposed rows by family (Table 13) | 56 | all exact |
| External baselines (Table 13; Sect. 5.6: summary, by family, by attack) | 256 | all exact |
| Coding-layer ablation (Table 10: means, effects of each removal, standard deviations) | 46 | all exact; the standard deviations follow a different definition (note 2) |
| Off-grid rotations (Table 6) | 64 | all exact |
| Rotation then JPEG (Table 7) | 30 | all exact |
| Random payloads (Table 11) | 30 | all equal once rounded to 4 decimals, as stored |
| Quality-oriented point by family (Table 13) | 12 | all equal once rounded to 4 decimals, as stored; the R_img = 5 rows equal the decoder-ablation values |

Values from the key-sensitivity and false-positive files were also recomputed: with the wrong key, text BER 0.4960 ± 0.0535 and NC_hard 0.5797 ± 0.0768 (correct key: 0 and 1.0000); on unmarked covers, mean text BER 0.5069 with the complete decoder and 0.4995 with the vote-based comparator (minimum 0.3646 and 0.3333), no exact message, no estimated angle other than 0, and a maximum pilot score of 0.667.

Notes:

1. **Rounding of per-cover summaries.** `blind_ml_summary_cases.csv` stores each cover's mean of the 26 already-rounded per-attack values, rounded again to 4 decimals, and `blind_ml_summary_by_method.csv` averages those rounded values. Each text BER in `blind_ml_attacks_long.csv` is itself k/96 rounded to 4 decimals. Because consecutive multiples of 1/96 are more than 0.0001 apart, every integer count k is recovered uniquely as round(96 × BER); the raw bit predictions are not saved, so the counts below are a reconstruction from the saved values, not a recount. The exact means are: 6,551 reconstructed bit errors (learned decoder) and 10,586 (vote-based) out of 249,600 bits, i.e. 0.026246 and 0.042412, a relative reduction of 38.12 %. The rounded summaries give 0.026212 and 0.042444 (38.24 %), an artefact of the double rounding. The decoder ablation is a separate run whose text BERs are stored at full precision: 10,312 → 6,420 bit errors (37.74 %).
2. **Standard deviations in `section11l_bch_rep_ablation_summary.csv`.** The `*_attacks_std` columns are computed over all 2,600 (cover, attack) rows, not across the 100 covers as in the other summaries.
3. **Counts in `section11j_per_attack_gain_summary.csv`** ("15/26 attacks with NC gain > 0", "4/26" with a loss) use 4-decimal-rounded gains. With unrounded gains, NC improves on 19 attacks, degrades on 6 and is unchanged on 1. Text BER improves on 4 attacks: JPEG QF = 10, JPEG QF = 30 and median 5 × 5 with p < 10⁻¹¹, and average 3 × 3 (gain 0.0007, p = 0.18).
4. **QIM-DWT calibration.** The calibration used the first logo only, on the first 10 validation covers. On test covers, QIM-DWT PSNR depends on the embedded logo (per-logo means 31.3–44.0 dB at the 35.91 dB target and 36.2–47.9 dB at the 40.64 dB target). The two test covers that carry the calibration logo reach 35.80 and 40.49 dB, while the overall means are 33.46 and 38.28 dB. Block DWT–SVD PSNR depends much less on the logo (35.6–36.1 dB and 40.3–40.8 dB).
5. **Learned image decoder.** It changes the logo BER in 697 of the 2,600 (cover, attack) cases, for a net gain of 356 correct bits out of 10,649,600 (BER_logo 0.110058 → 0.110025; NC_hard 0.911888 → 0.911875).
6. **Synchronization threshold.** Without margin, τ = 0.75, 0.80 and 0.85 all give zero validation error, and 21 of the 49 (margin, τ) pairs do. The run uses margin 0 and τ = 0.80.
7. **Non-blind reference size.** `section11m_payload_size_table.csv` reports 8,374,708 bytes, the value for the first test cover. Across the 100 test covers the size ranges from 8,341,253 to 8,382,951 bytes (mean 8,370,699.65).
8. **Reading the CSV files.** The p-values are reproduced exactly only when the files are read with round-trip float parsing (pandas: `read_csv(..., float_precision="round_trip")`). The default parser can change the last bit of some values, which changes the ties among paired differences: the pooled text-BER Wilcoxon p-value of `section14e_ml_gain_stats.csv` then becomes 1.18 × 10⁻³⁹ instead of the stored 7.35 × 10⁻⁴⁰, and the per-image text-BER p-value of `section14e_per_image_paired_tests.csv` 3.888 × 10⁻¹⁸ instead of 3.891 × 10⁻¹⁸. No other recomputed statistic changes by more than 10⁻¹⁴.
