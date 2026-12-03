# Detecting Attacks in IoT Network Traffic Using Machine Learning

**RT-IoT2022 Dataset Analysis**

> **Final Project: From Question to Insight**  
> **Course:** CPE IPC 311 - Introduction to Data Analytics  
> **Institution:** Cebu Technological University - Danao Campus, BSCpE 3-DAY  
> **Instructor:** Engr. Maxine Rae Tayros

## Team

| Name | GitHub username |
| --- | --- |
| Retuya, Tim Vincent L. | [ShinNameless](https://github.com/ShinNameless) |
| Parilla, Al Gian | [VegetableShrek](https://github.com/VegetableShrek) |
| Abelo, Chryzyne Jilz | [ZYNE31](https://github.com/ZYNE31) |
| Lavador, Lex Leynard | [Revenno](https://github.com/Revenno) |

## Table of Contents

- [1. About the Project](#1-about-the-project)
- [2. Dataset](#2-dataset)
- [3. Repository Structure](#3-repository-structure)
- [4. Setup](#4-setup)
- [5. How to Run the Project](#5-how-to-run-the-project)
- [6. Methods in Brief](#6-methods-in-brief)
- [7. Key Findings](#7-key-findings)
- [8. Limitations](#8-limitations)
- [9. Use of AI Tools and Outside Code](#9-use-of-ai-tools-and-outside-code)
- [10. References](#10-references)

## 1. About the Project

Internet of Things (IoT) devices, such as sensors, smart bulbs, and speakers, are often poorly protected, which makes them easy targets for network attacks. This project analyzes a recent dataset of IoT network traffic to determine how attack traffic differs from normal traffic and whether a simple machine learning model can detect attacks better than a baseline that always predicts the most common class.

### Questions

1. How do flow characteristics, such as flow duration, packet rates, and payload size, differ between normal traffic and attack traffic?
2. Is protocol type associated with whether a flow is normal or an attack?
3. Can a classifier detect attack flows more accurately than a baseline that always predicts the most common class, and which attack types are hardest to detect?

### Why It Matters

Network administrators and IT security teams, including campus IT offices that manage connected devices, need to understand how attack traffic looks and how reliably it can be detected. The project also provides practice in honest, reproducible analysis, including the risks of overly optimistic results on a dataset built in a controlled testbed.

## 2. Dataset

| Item | Details |
| --- | --- |
| Name | RT-IoT2022 |
| Source | [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/942/rt-iot2022) |
| Authors | B. S. Sharmila and R. Nagapadma |
| Year | 2023 (donated to the UCI repository in January 2024) |
| License | CC BY 4.0 |
| Size | 123,117 rows; 83 features plus the target column `Attack_type` |
| Rows after cleaning | 117,922 (5,195 exact duplicate rows removed) |
| One row represents | One network flow, captured with the Zeek monitoring tool and its Flowmeter plugin |
| Target column | `Attack_type` (12 traffic types in the file), plus a two-class version (`is_attack`: 1 for attack, 0 for normal) created by the project |
| Download date | 29 November 2026 |

### Data Location

- **Original, unedited file:** `data/raw/RT_IOT2022.csv` (approximately 52 MB). The `.csv` extension was added to the downloaded file name.
- **Cleaned file:** `data/processed/clean.csv.gz` (117,922 rows and 86 columns: the 83 features, `Attack_type`, and two new columns, `is_attack` and `attack_group`). It is created by notebook 01.

The raw file includes an unnamed first column containing row numbers. It is not a feature, so load the data with `index_col=0`:

```python
import pandas as pd

df = pd.read_csv("data/raw/RT_IOT2022.csv", index_col=0)
print(df.shape)  # (123117, 84)
```

### Traffic Types

Counts checked on 29 November 2026:

| Group | Traffic type | Flows (raw) | Flows (after cleaning) |
| --- | --- | ---: | ---: |
| Attack | DOS_SYN_Hping | 94,659 | 90,089 |
| Attack | ARP_poisioning | 7,750 | 7,625 |
| Attack | NMAP_UDP_SCAN | 2,590 | 2,584 |
| Attack | NMAP_XMAS_TREE_SCAN | 2,010 | 2,010 |
| Attack | NMAP_OS_DETECTION | 2,000 | 2,000 |
| Attack | NMAP_TCP_scan | 1,002 | 1,002 |
| Attack | DDOS_Slowloris | 534 | 533 |
| Attack | Metasploit_Brute_Force_SSH | 37 | 36 |
| Attack | NMAP_FIN_SCAN | 28 | 28 |
| Normal | Thing_Speak | 8,108 | 7,654 |
| Normal | MQTT_Publish | 4,146 | 4,142 |
| Normal | Wipro_bulb | 253 | 219 |
|  | **Total** | **123,117** | **117,922** |

The dataset contains 110,610 attack flows (approximately 89.8%) and 12,507 normal flows (approximately 10.2%) before cleaning, and the split stays at approximately 89.8% and 10.2% after cleaning. A baseline that always predicts `attack` would therefore achieve approximately 89.8% accuracy, so the project also reports precision, recall, and F1-score.

Two attack types have fewer than 40 flows and are grouped into `Other_attack` for the multi-class analysis.

### Citation

> Sharmila, B. S., & Nagapadma, R. (2023). *RT-IoT2022* [Data set]. UCI Machine Learning Repository. https://doi.org/10.24432/C5P338

## 3. Repository Structure

```text
IPC-DATASET/
|-- README.md
|-- requirements.txt
|-- .gitignore
|-- data/
|   |-- raw/                 # Original dataset, never edited
|   `-- processed/           # Cleaned dataset
|-- notebooks/
|   |-- 01_cleaning_and_exploration.ipynb
|   `-- 02_analysis_and_model.ipynb
`-- figures/                 # Saved charts (created by the notebooks)
    |-- 01_class_counts.png
    |-- 02_duration_by_group.png
    |-- 03_protocol_share.png
    |-- 04_packet_rate_by_group.png
    |-- 05_packet_rate_by_type.png
    |-- 06_correlation_heatmap.png
    |-- 07_tree_depth_cv.png
    |-- 08_binary_model_comparison.png
    |-- 09_confusion_binary.png
    |-- 10_tree_feature_importance.png
    |-- 11_confusion_multiclass.png
    |-- binary_model_results.csv
    `-- multiclass_per_type_results.csv
```

## 4. Setup

Tested on Windows with **Python 3.14.7**. Python 3.11 or newer and Git are required.

### Step 1: Clone the Repository

```powershell
git clone https://github.com/ShinNameless/IPC-DATASET.git
cd IPC-DATASET
```

### Step 2: Create and Activate a Virtual Environment

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

On macOS or Linux, activate the environment with:

```bash
source .venv/bin/activate
```

### Step 3: Install the Packages

```powershell
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

## 5. How to Run the Project

1. The data is already in `data/raw/RT_IOT2022.csv`. If it is missing, download it from the [UCI dataset page](https://archive.ics.uci.edu/dataset/942/rt-iot2022) and save it at that location.
2. Open `notebooks/01_cleaning_and_exploration.ipynb` in VS Code.
3. Select **Python Environments** under **Select Kernel**, then choose the `.venv` environment.
4. Run all cells in notebook 01. It checks and cleans the data (117,922 rows remain), creates exploration charts in `figures/`, and saves `data/processed/clean.csv.gz`.
5. Open `notebooks/02_analysis_and_model.ipynb` and run all cells. It performs statistical tests, trains and evaluates the models, and saves results and charts to `figures/`.

All randomness uses `random_state=42`, so a fresh run should produce the same results.

## 6. Methods in Brief

> **Project status:** Cleaning, exploration, statistical tests, and models are finished (notebooks 01 and 02). Charts and results tables are saved in `figures/`.

### Cleaning

Checked the size, column types, missing values, duplicates, and class counts. No values were missing. Removed 5,195 exact duplicate rows (4.2%), 88% of them from the SYN flood attack, which repeats identical packets. They were removed so the same row cannot appear in both the training and test sets. Kept `service = "-"` as its own category, because it means no service was identified. Created `is_attack` from `Attack_type` and grouped the two attack types with fewer than 100 flows (`Metasploit_Brute_Force_SSH` and `NMAP_FIN_SCAN`) as `Other_attack` for the multi-class analysis. Every step is documented in the cleaning log in notebook 01.

### Outliers

Checked `flow_duration` with the interquartile range rule on a log scale. It flagged 18,783 flows (15.9%), but 11,927 of them are normal traffic, which is 99.3% of all normal flows. Most attack flows are extremely short, so the rule treats longer flows as extreme. All values are valid (the minimum is 0 and none are negative), and long flows are natural for IoT devices that keep connections open. All flows were kept, because removing them would delete almost the whole normal class.

### Statistical Tests

- **Chi-square test of independence** between protocol and the normal-versus-attack label, with Cramer's V as the effect size. ICMP has only 34 flows and one expected count below 5, so it was left out and the test used TCP and UDP only. A 95% confidence interval was calculated for the difference in TCP share.
- **Mann-Whitney U test** to compare flow duration, packet rate, and payload rate between normal and attack flows, with the rank-biserial correlation as the effect size. A t-test was not used because these features are extremely skewed.

### Prediction Models

All models used an 80/20 stratified train-test split with `random_state=42`.

- **Binary task (`is_attack`):** a baseline that always predicts `attack`, logistic regression (log-transformed and scaled inside a pipeline), and a decision tree. The tree depth (8) was chosen with 5-fold cross-validation on the training data only.
- **Multi-class task (`attack_group`, 11 classes):** a baseline that always predicts the biggest class, a decision tree, and a random forest. Per-type precision and recall are reported.

### Leakage and Overfitting

- Dropped the unnamed row-number column and the label columns (`Attack_type`, `attack_group`, `is_attack`) from the features.
- Removed duplicate rows before splitting the data.
- Trained and evaluated models with and without port columns, because ports may identify an attack tool instead of the attack behavior.
- Fit encoders and scalers on training data only (inside a pipeline).
- Limited tree depth, used cross-validation, and compared training, cross-validation, and test scores.
- Ran a robustness check after removing the most important feature (`flow_iat.min`).

## 7. Key Findings

### Findings So Far (Cleaning and Exploration)

1. **Duplicates.** About 4.2% of the rows (5,195) were exact duplicates, and 88% of them came from the SYN flood attack.
2. **Class imbalance.** Attack flows make up about 89.8% of the data (105,907 attack flows and 12,015 normal flows after cleaning). A baseline that always predicts `attack` scores about 89.8% accuracy, so accuracy alone is misleading. `DOS_SYN_Hping` alone is about 76% of all rows.
3. **Normal flows last longer than attack flows.** The median duration is 0.89 seconds for normal traffic and about 0 seconds for attacks. 14.3% of attack flows have a duration of exactly 0, compared with 0.7% of normal flows.
4. **Attack flows send packets much faster.** The median is about 493,000 packets per second for attacks and about 16 for normal traffic, roughly 31,000 times faster.
5. **Protocol mix differs.** Attack flows are 92.2% TCP and 7.8% UDP. Normal flows are 65.8% TCP and 34.0% UDP. This looks related to the label, and the chi-square test below confirms it. ICMP has only 34 flows in total (9 attack, 25 normal), so it needs careful handling in the test.
6. **Some attacks look like normal traffic.** The fast attacks (SYN flood and the Nmap TCP, OS detection, and XMAS scans) have median packet rates of about 289,000 to 524,000 per second. The slow ones (`NMAP_UDP_SCAN` about 0, `DDOS_Slowloris` about 0.6, `ARP_poisioning` about 8.5, and `Other_attack` about 10.7) are in the same range as normal traffic (0.3 to 25). We expected these to be the hardest to detect. Notebook 02 shows this is only partly true (see the results below).
7. **Feature relationships.** Spearman correlations with the attack label are +0.36 for packet rate and +0.31 for payload bytes per second, and -0.77 for total forward packets, -0.60 for total backward packets, and -0.50 for flow duration. These are associations, not causes.

The summary statistics are heavily skewed (the means are far above the medians), so the analysis uses medians, log scales, and rank-based tests instead of t-tests.

### Charts

| | |
| --- | --- |
| ![Flows per traffic type](figures/01_class_counts.png) | ![Flow duration](figures/02_duration_by_group.png) |
| ![Protocol share](figures/03_protocol_share.png) | ![Packet rate by group](figures/04_packet_rate_by_group.png) |
| ![Packet rate by type](figures/05_packet_rate_by_type.png) | ![Correlation heatmap](figures/06_correlation_heatmap.png) |

### Results (Notebook 02)

#### Statistical tests

| Test | Question | Result |
| --- | --- | --- |
| Chi-square (TCP vs UDP) | Is protocol associated with the label? | chi-square = 8,001, 1 df, p < 0.001, Cramer's V = 0.26 (small to moderate). Attack flows are 92.2% TCP vs 65.9% for normal flows. The difference is 26.3 percentage points (95% CI 25.5 to 27.2). |
| Mann-Whitney U: flow duration | Do durations differ? | p < 0.001, r = -0.95. Attack flows are almost always shorter. |
| Mann-Whitney U: packets per second | Do packet rates differ? | p < 0.001, r = +0.68. Attack flows send packets faster (median 493,448 vs 15.8). |
| Mann-Whitney U: payload bytes per second | Do payload rates differ? | p < 0.001, r = +0.59. |

The p-values are so small that they print as 0, so the effect sizes carry the meaning. These are associations, not causes.

#### Binary models (normal vs attack, test set of 23,585 flows, no port columns)

| Model | Test accuracy | Attack F1 | Normal F1 | Normal recall |
| --- | ---: | ---: | ---: | ---: |
| Baseline (always attack) | 0.898 | 0.946 | 0.000 | 0.000 |
| Logistic regression | 0.995 | 0.997 | 0.977 | 0.984 |
| Decision tree (depth 8) | 0.997 | 0.999 | 0.987 | 0.980 |

- The baseline looks good on accuracy but never finds a normal flow, so the normal-class scores matter more.
- Results with port columns are almost identical, so the models are not just recognizing attack tools by their ports.
- Overfitting is small: the tree scores 99.86% on training data, 99.77% in cross-validation, and 99.74% on the test set.
- The tree wrongly labeled 47 of 2,403 normal flows as attacks and missed 15 of 21,182 attack flows.
- One feature, `flow_iat.min`, carries about 93% of the tree's importance. Removing it does not hurt the score (99.79% accuracy), so other features carry the same information.

#### Multi-class models (11 traffic types, no port columns)

| Model | Test accuracy | Macro F1 |
| --- | ---: | ---: |
| Baseline (biggest class) | 0.764 | 0.079 |
| Decision tree (depth 8) | 0.996 | 0.962 |
| Random forest | 0.998 | 0.976 |

Hardest types for the random forest (recall, number of test flows): `Other_attack` 0.77 (13), `Wipro_bulb` 0.93 (44), `DDOS_Slowloris` 0.95 (107), `NMAP_UDP_SCAN` 0.98 (517). Every other type is at 0.99 or higher. Our exploration suggested the slow attacks would be hardest, but this is only partly true: Slowloris and `Other_attack` are hard, while `ARP_poisioning` (0.99) is detected well. The weakest classes are also the ones with the fewest flows, so small sample size matters as much as attack behavior. The `Other_attack` result is unreliable because it has only 13 test flows.

#### Charts

| | |
| --- | --- |
| ![Tree depth](figures/07_tree_depth_cv.png) | ![Binary model comparison](figures/08_binary_model_comparison.png) |
| ![Binary confusion matrix](figures/09_confusion_binary.png) | ![Feature importance](figures/10_tree_feature_importance.png) |
| ![Multi-class confusion matrix](figures/11_confusion_multiclass.png) | |

### Recommendation

For this testbed, a small decision tree can separate normal and attack IoT traffic very well, and simple timing and rate features are enough. A campus IT team should treat this as a starting point, not as proof of real-world detection. Before using such a model, test it on traffic from its own network, and watch the rare attack types and the smaller normal device classes, where it is least reliable.

## 8. Limitations

- The attacks were simulated in a controlled testbed, and the data comes from a single testbed, so the results may not generalize to other networks.
- Published reviews warn that very high accuracy on intrusion datasets can reflect class imbalance, repetitive attack patterns, and dataset-specific artifacts rather than real detection ability ([Reddy & Kumar, 2026](https://doi.org/10.3389/fdata.2026.1878260)).
- The classes are heavily imbalanced (one attack type represents about 76% of all rows after cleaning), and two attack types have fewer than 40 flows.
- Removing duplicates may discard some real repeated packets from attacks. They were removed to keep the training and test sets separate, which slightly shrinks the SYN flood class.
- Flow duration separates normal and attack traffic so strongly that a high model score may reflect how this testbed generated its attacks, not how real attacks behave.
- Flows from the same session are not fully independent, and no session identifier is available, so the split cannot separate sessions.
- The model scores are very high (about 99.7% accuracy). Given the single testbed and repetitive attack traffic, real networks would likely give lower scores.
- Some classes are tiny. `Other_attack` has only 13 test flows, so its per-type results are unreliable.
- Correlation is not causation. For example, a high packet rate is associated with a flooding attack, but it does not by itself prove that an attack occurred.

## 9. Use of AI Tools and Outside Code

As required by the course, this project documents the use of AI tools and outside code.

We used Claude (Anthropic) to help find candidate datasets, draft the project proposal and this README, explain Python, Git, and VS Code setup, and provide starter code for the cleaning, outlier checks, exploration charts, statistical tests, and models in notebook 02, which we ran, checked, and adapted. We will update this section if we use AI tools or outside code in later steps. Every team member is responsible for understanding and being able to explain each step.

## 10. References

Reddy, D. S., & Kumar, K. A. (2026). A dataset-centric review of IoT and IIoT intrusion detection: Realism, evaluation biases, and future research directions. *Frontiers in Big Data, 9*, Article 1878260. https://doi.org/10.3389/fdata.2026.1878260

Sharmila, B. S., & Nagapadma, R. (2023a). Quantized autoencoder (QAE) intrusion detection system for anomaly detection in resource-constrained IoT devices using RT-IoT2022 dataset. *Cybersecurity, 6*(1), Article 41. https://doi.org/10.1186/s42400-023-00178-5

Sharmila, B. S., & Nagapadma, R. (2023b). *RT-IoT2022* [Data set]. UCI Machine Learning Repository. https://doi.org/10.24432/C5P338