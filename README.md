# AI-Based Network Intrusion Detection: DDoS Detection on CIC-DDoS2019

Detecting DDoS attacks from network-flow data with five machine-learning models, tested on attack families the models never saw during training, and explained with SHAP.

> **MSc Thesis**, MSc in Data Science and Statistical Learning, Department of Mathematics and Statistics, University of Limerick.
> Supervisor: Dr. Kashif Naseer Qureshi

## Headline result

On a held-out test set containing attack families absent from training, the default XGBoost model achieved:

| Accuracy | Precision | Recall | F1 | False-alarm rate |
|---|---|---|---|---|
| 97.63% | 99.99% | 97.17% | 98.56% | 0.04% (21 of 49,599 benign flows) |

## Contents
- [Motivation](#motivation)
- [Research questions](#research-questions)
- [Dataset](#dataset)
- [Methodology](#methodology)
- [Results](#results)
- [Key findings](#key-findings)
- [Limitations](#limitations)
- [Future work](#future-work)
- [Repository structure](#repository-structure)
- [How to run](#how-to-run)
- [Tech stack](#tech-stack)
- [Thesis and citation](#thesis-and-citation)

## Motivation

Distributed denial-of-service (DDoS) attacks remain a serious threat to network availability. Signature-based intrusion detection systems only catch attacks they already know, so new or disguised attacks slip through. This project tests whether machine-learning detectors trained on labelled network flows can detect DDoS traffic **including attack families not seen in training**, while keeping false alarms low and decisions explainable.

The thesis reviews 18 studies (4 surveys and 14 primary studies) and identifies five recurring gaps: data, class imbalance, interpretability, adversarial robustness and deployment readiness. This work addresses the first three and discusses the other two as future work.

## Research questions

1. How well can supervised models trained with class weighting (no resampling) detect DDoS attacks with high precision and recall?
2. Which model family (classical, ensemble, neural) generalises best to attack families absent from the training data?
3. How does unsupervised anomaly detection trained on benign traffic compare with supervised detection?
4. Can SHAP provide interpretable explanations of why a flow is flagged?

## Dataset

**CIC-DDoS2019**, created by the Canadian Institute for Cybersecurity. Flow-level data (summary statistics per network conversation) covering benign traffic and reflection and exploitation DDoS families.

- **Download:** [CIC-DDoS2019 on Kaggle](https://www.kaggle.com/datasets/dhoogla/cicddos2019) (original dataset by the [Canadian Institute for Cybersecurity, UNB](https://www.unb.ca/cic/datasets/ddos-2019.html)). The raw data is **not included** in this repository because of its size; see [`data/README.md`](data/README.md).
- Raw flows: 431,371 with 77 features plus a `Label` column.

**Cleaning**
- No missing or infinite values found.
- 5,295 exact duplicate rows removed (426,076 flows remain).
- 12 constant (zero-variance) columns dropped, leaving 65 features plus the label.

**Target:** binary, `Attack = 0` for Benign and `1` for any attack family.
Class balance after cleaning: 331,372 attack flows (77.8%) and 94,704 benign flows (22.2%).

**Train/test split:** by day of capture (the dataset's native structure), **not random**. Several attack families, including NTP and TFTP reflection, appear only in the test set. This measures generalisation to unseen attack families rather than memorisation.

| Set | Flows | Benign | Attack |
|---|---|---|---|
| Train | 121,676 | 45,101 | 76,575 |
| Test | 298,601 | 49,599 | 249,002 |

<!-- TODO: train + test totals (420,277) are lower than the cleaned dataset (426,076). Add one line here explaining the difference. -->

![Class distribution in training and test sets](<img width="2068" height="1467" alt="fig_class_distributionn" src="https://github.com/user-attachments/assets/4393477b-c213-4292-bf83-567ccf881502" />

)
*Figure 1: Number of benign and attack flows in the training and test sets after cleaning and splitting.*

![Attack families in the test set, seen vs unseen](<img width="3787" height="2827" alt="fig_seen_vs_unseenn" src="https://github.com/user-attachments/assets/8749efdf-80f0-49d9-91e5-3971c9af016b" />

)
*Figure 2: Attack families in the test set. Differently coloured bars are families with no examples in the training set.*

## Methodology

The pipeline has five phases:

1. **Preprocessing:** merge capture files, deduplicate, drop constant columns, build the binary target.
2. **Model design:** five detectors with class imbalance handled by weighting.
3. **Implementation:** a single reproducible pipeline with fixed random seeds; the scaler is fit on the training set only to prevent leakage.
4. **Evaluation:** one held-out test set with precision, recall, F1, macro-F1, ROC-AUC and false-alarm rate (accuracy alone is misleading on imbalanced data).
5. **Interpretation:** SHAP feature attribution for the best model.

**Models**

| Model | Configuration |
|---|---|
| Logistic regression | L2 regularisation, `class_weight='balanced'` |
| Random forest | 100 trees, `class_weight='balanced'` |
| XGBoost | 300 estimators, max depth 6, learning rate 0.1, `scale_pos_weight` = benign/attack ratio |
| MLP | Two hidden layers (64, 32), ReLU, early stopping |
| Autoencoder | Trained on benign flows only; 65-32-16-8-16-32-65; flows with reconstruction error above a high percentile of benign errors are flagged |

**Tuning:** randomised search over 20 XGBoost configurations (3-fold stratified CV, scored on F1), then re-validated with 5-fold stratified CV on the training set.

All features were standardised with `StandardScaler` (fit on training data only).

## Results

### Model comparison (held-out test set)

| Model | Accuracy | Precision | Recall | F1 | Macro-F1 | ROC-AUC | False-alarm rate |
|---|---|---|---|---|---|---|---|
| Logistic regression | 0.9562 | 0.9993 | 0.9481 | 0.9730 | 0.9281 | 0.9962 | 0.0032 |
| Random forest | 0.9723 | 0.9998 | 0.9670 | 0.9831 | 0.9531 | 0.9956 | 0.0009 |
| **XGBoost** | **0.9763** | **0.9999** | **0.9717** | **0.9856** | **0.9595** | **0.9995** | **0.0004** |
| MLP | 0.9701 | 0.9996 | 0.9645 | 0.9817 | 0.9495 | 0.9987 | 0.0021 |
| Autoencoder (unsupervised) | n/a | n/a | 0.3395 | 0.5008 | n/a | 0.9119 | 0.0819 |

### Error analysis

| Model | TN | FP | FN | TP |
|---|---|---|---|---|
| Logistic regression | 49,438 | 161 | 12,927 | 236,075 |
| Random forest | 49,556 | 43 | 8,222 | 240,780 |
| XGBoost | 49,578 | 21 | 7,045 | 241,957 |
| MLP | 49,496 | 103 | 8,832 | 240,170 |
| Autoencoder | 45,537 | 4,062 | 164,476 | 84,526 |

### Hyperparameter tuning

Best search result: `n_estimators=600`, `max_depth=6`, `learning_rate=0.2`.

| | F1 | Recall | False-alarm rate |
|---|---|---|---|
| Untuned (defaults) | 0.9856 | 0.9717 | 0.0004 |
| Tuned | 0.9856 | 0.9718 | 0.0011 |

Cross-validation F1 on the training set was 0.9997 ± 0.0001, while test F1 was 0.9856. The gap shows that in-distribution cross-validation can overstate performance when the test families differ from the training ones.

### Interpretability (SHAP)

SHAP values were computed for the tuned XGBoost model on a random sample of 1,000 test flows. The top features were `Bwd Packets/s` (more than double the impact of any other feature), `Packet Length Min`, `Fwd Packet Length Min`, `URG Flag Count` and `ACK Flag Count`.

![SHAP feature importance](<img width="3788" height="4508" alt="fig_shap_importancee" src="https://github.com/user-attachments/assets/6ae61bf0-1c63-4687-bbab-5612f77d2959" />

)
*Figure 3: Mean absolute SHAP value per feature (top 20) for the tuned XGBoost model.*

## Key findings

- **RQ1:** Class weighting alone, without resampling, gave near-perfect precision and 95 to 97% recall across the supervised models. XGBoost was best on every imbalance-aware metric.
- **RQ2:** XGBoost caught 97.2% of test attacks, most of which came from families unseen in training, followed closely by the random forest.
- **RQ3:** The benign-only autoencoder detected only 34% of attacks with an 8.2% false-alarm rate, so labelled attack data carries substantial information that unsupervised methods do not recover on this dataset.
- **RQ4:** SHAP rankings matched domain intuition (packet rates, packet sizes and flag counts) and give analysts a traceable reason for each alert.
- Hyperparameter tuning barely changed test performance, suggesting that on this data, which families the model has seen matters more than tuning.

## Limitations

- Evaluated on **one dataset**. Generalisation to other datasets is untested.
- **Binary detection only**; attack families are not classified.
- Results are reported as overall recall; a **per-family recall breakdown** for unseen families is not yet included.
- No adversarial-robustness evaluation and no latency or throughput benchmarking.
- The decision threshold was fixed at 0.5 for all models.

## Future work

- Per-family recall analysis and threshold tuning (precision-recall trade-off).
- Cross-dataset evaluation (for example on CIC-IDS2017).
- Multiclass attack-family classification.
- Adversarial robustness testing.
- Inference latency and throughput benchmarking, including a two-stage cascade.

## Repository structure

```
.
├── README.md
├── LICENSE
├── requirements.txt
├── notebooks/
│   └── 01_ddos_detection_pipeline.ipynb
├── figures/
│   ├── fig_class_distributionn.png
│   ├── fig_seen_vs_unseenn.png
│   └── fig_shap_importancee.png
├── data/
│   └── README.md        # how to obtain CIC-DDoS2019 (data not included)
└── docs/
    └── MSc_Thesis_DDoS_Detection.pdf
```

## How to run

1. Clone the repository:
   ```
   git clone https://github.com/Eniyadarshini/ddos-intrusion-detection-cic-ddos2019.git
   cd ddos-intrusion-detection-cic-ddos2019
   ```
2. Create an environment and install dependencies:
   ```
   python -m venv .venv
   source .venv/bin/activate        # Windows: .venv\Scripts\activate
   pip install -r requirements.txt
   ```
3. Download CIC-DDoS2019 following [`data/README.md`](data/README.md) and place the files in `data/`.
4. Open `notebooks/01_ddos_detection_pipeline.ipynb` and run all cells. Random seed: 42.

## Tech stack

Python, pandas, NumPy, scikit-learn, XGBoost, TensorFlow/Keras, SHAP, Matplotlib. [add versions]

## Author

**Eniya Darshini Nagarajan**: [LinkedIn](https://www.linkedin.com/in/eniya-darshini) · [GitHub](https://github.com/Eniyadarshini)

## License

Code released under the MIT License. The dataset belongs to its original creators and is subject to their terms.
