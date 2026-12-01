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
| Parilla, Algian | [VegetableShrek](https://github.com/VegetableShrek) |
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
| One row represents | One network flow, captured with the Zeek monitoring tool and its Flowmeter plugin |
| Target column | `Attack_type` (12 traffic types in the file), plus a two-class version (`normal` or `attack`) created by the project |
| Download date | 29 November 2026 |

### Data Location

- **Original, unedited file:** `data/raw/RT_IOT2022.csv` (approximately 52 MB). The `.csv` extension was added to the downloaded file name.
- **Cleaned file:** `data/processed/clean.csv.gz`, produced by the project's code.

The file includes an unnamed first column containing row numbers. It is not a feature, so load the data with `index_col=0`:

```python
import pandas as pd

df = pd.read_csv("data/raw/RT_IOT2022.csv", index_col=0)
print(df.shape)  # (123117, 84)
```

### Traffic Types

Counts checked on 29 November 2026:

| Group | Traffic type | Flows |
| --- | --- | ---: |
| Attack | DOS_SYN_Hping | 94,659 |
| Attack | ARP_poisioning | 7,750 |
| Attack | NMAP_UDP_SCAN | 2,590 |
| Attack | NMAP_XMAS_TREE_SCAN | 2,010 |
| Attack | NMAP_OS_DETECTION | 2,000 |
| Attack | NMAP_TCP_scan | 1,002 |
| Attack | DDOS_Slowloris | 534 |
| Attack | Metasploit_Brute_Force_SSH | 37 |
| Attack | NMAP_FIN_SCAN | 28 |
| Normal | Thing_Speak | 8,108 |
| Normal | MQTT_Publish | 4,146 |
| Normal | Wipro_bulb | 253 |
|  | **Total** | **123,117** |

The dataset contains 110,610 attack flows (approximately 89.8%) and 12,507 normal flows (approximately 10.2%). A baseline that always predicts `attack` would therefore achieve approximately 89.8% accuracy, so the project also reports precision, recall, and F1-score.

Two attack types have fewer than 40 flows and are grouped into `other attacks` for the multi-class analysis.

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
`-- figures/                 # Saved charts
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
4. Run all cells in notebook 01. It checks and cleans the data, creates exploration charts, and saves `data/processed/clean.csv.gz`.
5. Open `notebooks/02_analysis_and_model.ipynb` and run all cells. It performs statistical tests, trains and evaluates the models, and saves results and charts to `figures/`.

All randomness uses `random_state=42`, so a fresh run should produce the same results.

## 6. Methods in Brief

> **Project status:** This section describes the planned analysis and will be updated as the analysis is completed.

### Cleaning

Check the dataset size, column types, missing values, duplicates, and class counts. Recode `Attack_type` into a normal-versus-attack column and group attack types with very few flows for the multi-class analysis. Document every change and its reason in notebook 01.

### Outliers

Identify outliers with box plots and the interquartile range rule on a logarithmic scale. Retain real extreme flows because they can be typical of attack traffic, and explain them. Correct or remove impossible values.

### Statistical Tests

Use a chi-square test of independence between protocol and the normal-versus-attack label, with Cramer's V as the effect size. Use the Mann-Whitney U test to compare flow duration and packet rates. Check assumptions in the notebook.

### Prediction Models

Train the following using a stratified train-test split:

- A baseline that always predicts the most common class
- Logistic regression
- A decision tree
- A random forest, if time permits

Report accuracy, precision, recall, F1-score, and a confusion matrix for the multi-class task.

### Leakage and Overfitting

- Drop the unnamed row-number column.
- Train and evaluate models with and without port columns, because ports may identify an attack tool instead of the attack behavior.
- Fit encoders and scalers on training data only.
- Limit tree depth and use cross-validation.

## 7. Key Findings (Not yet done placeholder only)

> **Pending analysis:** Complete this section after the analysis is finished.

1. [Finding 1 with the main number]
2. [Finding 2 with the main number]
3. [Finding 3 with the main number]

| Model | [Score, for example attack F1-score] |
| --- | ---: |
| Baseline | [value] |
| Logistic regression | [value] |
| Decision tree | [value] |

## 8. Limitations

- The attacks were simulated in a controlled testbed, and the data comes from a single testbed, so the results may not generalize to other networks.
- Published reviews warn that very high accuracy on intrusion datasets can reflect class imbalance, repetitive attack patterns, and dataset-specific artifacts rather than real detection ability ([Reddy & Kumar, 2026](https://doi.org/10.3389/fdata.2026.1878260)).
- The classes are heavily imbalanced (one attack type represents 77% of all rows), and two attack types have fewer than 40 flows.
- Flows from the same session are not fully independent, and no session identifier is available, so the split cannot separate sessions.
- Correlation is not causation. For example, a high packet rate is associated with a flooding attack, but it does not by itself prove that an attack occurred.

## 9. Use of AI Tools and Outside Code

As required by the course, this project documents the use of AI tools and outside code.

**Suggested disclosure:** "We used Claude (Anthropic) to help find candidate datasets, draft the project proposal and this README, and explain Python, Git, and VS Code setup. Our team wrote and checked the analysis code and interpretations, and every member can explain each step."

Replace the suggested text with the group's accurate disclosure before submission.

## 10. References

Reddy, D. S., & Kumar, K. A. (2026). A dataset-centric review of IoT and IIoT intrusion detection: Realism, evaluation biases, and future research directions. *Frontiers in Big Data, 9*, Article 1878260. https://doi.org/10.3389/fdata.2026.1878260

Sharmila, B. S., & Nagapadma, R. (2023a). Quantized autoencoder (QAE) intrusion detection system for anomaly detection in resource-constrained IoT devices using RT-IoT2022 dataset. *Cybersecurity, 6*(1), Article 41. https://doi.org/10.1186/s42400-023-00178-5

Sharmila, B. S., & Nagapadma, R. (2023b). *RT-IoT2022* [Data set]. UCI Machine Learning Repository. https://doi.org/10.24432/C5P338
