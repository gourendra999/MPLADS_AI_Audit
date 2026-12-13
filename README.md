# 🏛️ MPLADS AI Audit

**AI-powered audit analytics and risk-prioritisation for MPLADS public works**  
**Team:** Adolf Coders  
**Project type:** Prototype / decision-support system

MPLADS AI Audit is a data analytics and machine-learning prototype that consolidates MPLADS fund and public-work records, derives work-level audit indicators, and helps reviewers prioritise records for closer examination. It combines **Isolation Forest** financial-anomaly detection with **Sentence Transformers** semantic similarity analysis and presents the results in an interactive **Streamlit** dashboard.

> **Important:** A risk score, anomaly label, or similarity match is an indicator for human review. It is not proof of fraud, duplicate billing, misuse of funds, or wrongdoing. Final audit conclusions require source-document checks and verification by authorised reviewers.

---

## 1. Problem statement

MPLADS monitoring involves information spread across fund-allocation, recommended-work, sanctioned-work, completion, and expenditure records. Reviewing these records manually can make it difficult to spot unusual financial patterns, missing supporting information, delays, or work descriptions that may refer to similar activities.

This project brings the relevant datasets into a common analytical workflow and surfaces records that may deserve additional scrutiny. It is intended to support—not replace—auditors and programme administrators.

## 2. What the application does

- Integrates six MPLADS CSV sources into a consolidated work-level dataset.
- Standardises text, numeric/currency fields, and dates before joining records.
- Derives indicators such as sanction/completion status, expenditure availability, cost variance, and elapsed days between milestones.
- Uses Isolation Forest to identify unusual combinations of sanction amount, expenditure, and cost variance.
- Uses a Sentence Transformer model to compare work descriptions within the same constituency and surface potentially similar works.
- Combines the two model signals into a 0–100 composite risk score.
- Provides filters, visual summaries, audit flags, and filtered CSV export through Streamlit.

### Processing architecture

```mermaid
flowchart TD
    A[Six MPLADS CSV sources] --> B[Cleaning and standardisation]
    B --> C[Master work-level table]
    C --> D[Derived audit indicators]
    D --> E[Isolation Forest]
    D --> F[Sentence Transformer embeddings]
    E --> G[Composite risk score]
    F --> G
    G --> H[Streamlit dashboard and CSV report]
```

## 3. Dataset snapshot and coverage

The figures below were calculated directly from the attached **`mplads_master_analytics_ready.csv`** snapshot. They describe that file at the time it was supplied; they are not live portal statistics and may change when the six source CSVs are refreshed.

| Dataset measure | Observed value |
|---|---:|
| Rows / work-level records | **107,090** |
| Columns | **40** |
| Distinct values in `Work` | **78,961** |
| Distinct MP-name values | **538** |
| Distinct constituency values | **538** |
| Distinct state/UT labels | **36** |
| Non-empty work descriptions | **106,974** |
| Distinct non-empty work descriptions | **97,321** |
| Rows with a sanction date | **78,857** |
| Rows with a completion date | **34,319** |
| Rows with expenditure data | **56,255** |

### Date coverage in the supplied snapshot

| Date field | Earliest date | Latest date | Non-empty records |
|---|---|---|---:|
| Recommended Date | 2024-07-08 | 2026-09-06 | 107,089 |
| Sanction Date | 2024-07-09 | 2026-09-06 | 78,857 |
| Completion Date | 2024-08-12 | 2026-09-06 | 34,319 |
| Latest payment date | 2024-07-25 | 2026-09-06 | 56,255 |

### Work category distribution

| Work category | Records |
|---|---:|
| NORMAL/OTHERS | 104,927 |
| REPAIR AND RENOVATION | 1,426 |
| TRUST AND SOCIETY | 725 |
| BAR AND ASSOCIATIONS | 11 |
| Missing category | 1 |
| **Total** | **107,090** |

### Sanction, completion, and payment observations

- **78,857** records have a sanction date (**73.64%** of all rows).
- **34,319** records have a completion date (**32.05%**).
- **56,255** records contain expenditure data (**52.53%**).
- Payment status is `PAYMENT SUCCESS` for **54,614** rows and `PAYMENT IN-PROGRESS` for **1,641** rows; the remaining rows do not have a payment status value.
- **9,254** completion-date records have an empty `Image` field. This is **26.96%** of the 34,319 rows with a completion date.

These are descriptive dataset counts, not model accuracy or fraud-detection performance metrics.

## 4. Source datasets expected by the application

The current application ingestion function expects the following six source files. Their names must match the names below:

1. `Allocated Limit for Honble MPs.csv`
2. `Amount consented for Calamity.csv`
3. `Works Recommended.csv`
4. `Works Sanctioned.csv`
5. `Works Completed.csv`
6. `Expenditure on Completed and On-going Works as on Date.csv`

The application can read these files from an `assets/` directory (the code also checks the legacy spelling `assests/`) or from the sidebar CSV upload controls. The attached `mplads_master_analytics_ready.csv` is a **prepared master-table snapshot used for the profile and figures in this README**. The current six-file ingestion workflow does not treat that single master CSV as a substitute for the six source files.

### Main data domains

| Source | Main information used |
|---|---|
| Allocated limit | MP-level allocated amount and constituency/MP reference fields |
| Calamity consent | MP-level calamity-consented amounts |
| Works recommended | Work reference, description, category, recommendation date, recommended amount, MP, state, constituency |
| Works sanctioned | Sanction date/amount, work status, vendor and related work references |
| Works completed | Completion date and image/evidence field |
| Expenditure | Disbursed amount, vendor, payment date, and payment status |

The project links work records primarily through the `Work` field and MP-level finance information through the MP name field. Source-file identifiers and column names should be checked before using a new release of the data.

## 5. Data preparation and derived indicators

The data pipeline performs the following operations:

1. Reads the six CSV files and standardises column names.
2. Cleans currency fields by removing the rupee symbol and thousands separators, then converts values to numeric types.
3. Trims and standardises selected text fields and parses date fields.
4. Aggregates calamity-consented amounts at MP level and derives `net_available_fund` as allocated amount minus calamity-consented amount.
5. Aggregates expenditure information by work. In the current code, `total_expenditure_released` is populated using the **maximum** reported `Fund Disbursed Amount ( ₹ )` value per work (not the sum of transaction rows), alongside vendor names, latest payment date, and payment status. Confirm that this matches the source file's meaning before using it as a cumulative expenditure measure.
6. Joins recommended, sanctioned, completed, expenditure, and MP-level finance information into the master table.
7. Derives the following work-level indicators:

| Derived field | Meaning in the current implementation |
|---|---|
| `is_sanctioned` | `True` when a sanction date is present |
| `is_completed` | `True` when a completion date is present |
| `has_expenditure` | `True` when the derived expenditure amount is greater than zero |
| `cost_variance` | Derived expenditure amount minus sanction amount |
| `is_cost_overrun` | `True` when `cost_variance` is greater than zero |
| `days_to_sanction` | Days between recommendation date and sanction date |
| `days_to_complete` | Days between sanction date and completion date |
| `flag_unsanctioned_payment` | Expenditure is present while sanction date is absent |
| `flag_missing_completion_cert` | Completion date is present while the `Image` field is empty; this is an evidence proxy, not a direct certificate check |

## 6. AI / machine-learning methodology

### Engine A — Financial anomaly detection

**Algorithm:** `IsolationForest` from scikit-learn  
**Input features:**

- `Sanction Amount ( ₹ )`
- `total_expenditure_released`
- `cost_variance`

The three numeric features are standardised using `StandardScaler` before model fitting. The Isolation Forest implementation uses `contamination=0.15`, `random_state=42`, and all available parallel jobs (`n_jobs=-1`).

The model returns an anomaly label (`-1` for outlier, `1` for inlier) and a decision-function value. The application transforms the decision-function values into a relative **0–100 financial anomaly risk score**, where higher values indicate greater relative anomaly risk within the current dataset run.

**Interpretation:** `contamination=0.15` is a model configuration used to set the outlier threshold. It is **not** 15% accuracy, a measured fraud rate, or evidence that 15% of works are fraudulent.

### Engine B — Semantic similarity / potential duplicate discovery

**Embedding model:** `sentence-transformers/all-MiniLM-L6-v2`  
**Similarity measure:** cosine similarity between normalised text embeddings  
**Comparison scope:** work descriptions grouped by constituency  
**Default similarity threshold:** `0.70` (adjustable in the sidebar)

The model converts each work description into a numerical embedding. Descriptions within the same constituency are compared, and pairs meeting the selected cosine-similarity threshold are returned as **potentially similar works** for manual validation.

A high similarity score does not establish that two works are the same project. Similar public-infrastructure descriptions can be legitimate, so the reviewer should compare work identifiers, locations, scope, sanction records, vendors, dates, and supporting documents.

### Composite risk score

The application combines the two model outputs using an equal-weight score:

```text
Composite Risk Score = (0.50 × Financial Anomaly Risk Score)
                     + (0.50 × Duplicate Risk Score)
```

The dashboard groups composite scores into these bands:

| Risk band | Composite score |
|---|---:|
| Low | Below 40 |
| Medium | 40 to below 70 |
| High | 70 to 100 |

The separate rule-based flags (for example, missing completion evidence) can also make a work appear in audit-review tables even when its composite score is below the high-risk threshold.

## 7. Application modules

The Streamlit application provides nine navigation sections:

1. **Dashboard** — headline metrics, risk distribution, constituency summaries, and high-risk records.
2. **MP Overview** — work counts and risk summaries by MP.
3. **Works Analysis** — recommended, sanctioned, and completed work analysis by category and filter.
4. **Financials** — allocation, calamity-consented, sanctioned, and expenditure views.
5. **Audit Flags** — rule-based flags and model-driven indicators for review.
6. **Anomaly Detection** — records labelled as financial outliers by Isolation Forest.
7. **Duplicate Detection** — potentially similar work-description pairs with similarity scores.
8. **Reports** — filtered audit-table export to CSV and a summary of current run metrics.
9. **Settings** — model configuration, compute device, and similarity-threshold information.

## 8. Results and data-quality interpretation

The supplied snapshot provides several useful baseline observations:

- The current `cost_variance` formula produced **30,911 negative values, 25,344 zero values, and 0 positive values** among the **56,255** rows where cost variance is available. Therefore, the current `is_cost_overrun` rule produces **0 cost-overrun flags** for this snapshot. This should not be interpreted as proof that no real-world cost overrun exists; it is a result of the fields and aggregation available in this file.
- The current `flag_unsanctioned_payment` rule produces **0 flags** in the supplied snapshot.
- The completion-evidence proxy produces **9,254 flags** because those rows have a completion date but no value in `Image`. The source schema does not provide a separately verified completion-certificate field in this master snapshot.
- The `Work` column has **107,089 non-empty values and 78,961 distinct values**. Repeated values in this column should be investigated as a data-granularity/join issue; they are not automatically proof of duplicate projects.
- The `Work Status` field is empty in **28,232** rows. One row contains a numeric-looking value (`41,76,79,96,784.88`) instead of a normal status label, which indicates a source-data quality issue requiring review.
- MP-level allocation and calamity values are joined onto work-level rows. They must be aggregated at MP level or deduplicated appropriately before reporting programme-wide totals; summing repeated MP-level values over all work rows can overstate totals.

### Why conventional model metrics are not reported

The supplied dataset does not include a verified ground-truth label identifying which records are genuine anomalies, confirmed duplicate works, or confirmed audit violations. Accordingly, this README does **not** claim supervised-model accuracy, precision, recall, F1-score, ROC-AUC, fraud-detection rate, or confirmed savings. These metrics require a labelled validation set and an agreed review protocol.

The application can report operational outputs for each run—such as the number of Isolation Forest outliers, similarity pairs above the selected threshold, risk-band counts, and rule-based flags. These values depend on the actual six input files, model configuration, and similarity threshold, so they should be taken from the application's **Reports** page for the run being presented rather than hard-coded as permanent results here.

## 9. Technology stack

| Layer | Technology |
|---|---|
| Programming language | Python |
| Data manipulation | Pandas, NumPy |
| Dashboard / application | Streamlit |
| Visualisation | Plotly Express, Plotly Graph Objects |
| Financial anomaly detection | scikit-learn Isolation Forest, StandardScaler |
| Semantic NLP | Sentence Transformers, `all-MiniLM-L6-v2` |
| Tensor operations / device support | PyTorch (CPU or CUDA when available) |
| Data storage / exchange | CSV |

## 10. Run locally

### Prerequisites

- Python **3.11** is the configured runtime (`runtime.txt` specifies `python-3.11.9`).
- Git, if cloning the repository.
- The six required MPLADS CSV files.
- Internet access on the first run if the Sentence Transformer model needs to be downloaded from the model hub.

### Installation

```bash
# 1. Clone the repository
 git clone <YOUR_REPOSITORY_URL>
 cd <YOUR_REPOSITORY_FOLDER>

# 2. Create and activate a virtual environment
 python -m venv .venv

# Windows PowerShell
 .\.venv\Scripts\Activate.ps1

# macOS / Linux (run this instead of the Windows command)
 source .venv/bin/activate

# 3. Install dependencies
 pip install -r requirements.txt

# 4. Create the data directory and place the six source CSVs inside it
 mkdir assets

# 5. Start the application
 streamlit run app.py
```

Alternatively, start the application and enable **Upload CSVs** in the sidebar to select all six source files. The files must match the required names and expected columns.

### Dependencies

The repository's `requirements.txt` specifies these version ranges:

```text
streamlit>=1.38,<2.0
pandas>=2.2,<3.0
numpy>=1.26,<3.0
plotly>=5.24,<7.0
scikit-learn>=1.5,<2.0
sentence-transformers>=3.0,<6.0
torch>=2.2,<3.0
```

## 11. Deployment

The supplied deployment configuration uses:

- `runtime.txt`: `python-3.11.9`
- `Procfile`: `web: streamlit run app.py --server.port $PORT --server.address 0.0.0.0`

For deployment, ensure the repository contains the application entry point named **`app.py`**, the dependency file, and the six source CSV files in the configured data directory—or configure the deployment workflow so an authorised user can upload them. Do not commit private credentials or secrets to the repository.

## 12. Repository layout

A recommended repository structure is:

```text
MPLADS-AI-Audit/
├── app.py
├── requirements.txt
├── runtime.txt
├── Procfile
├── README.md
└── assets/
    ├── Allocated Limit for Honble MPs.csv
    ├── Amount consented for Calamity.csv
    ├── Works Recommended.csv
    ├── Works Sanctioned.csv
    ├── Works Completed.csv
    └── Expenditure on Completed and On-going Works as on Date.csv
```

The CSV files are shown as expected inputs; they are not embedded in this README. Check data-sharing permissions and repository visibility before publishing any source data.

## 13. Limitations and future improvements

### Current limitations

- The models are unsupervised / similarity-based; there is no labelled ground truth for conventional predictive-performance evaluation.
- Similarity matches are candidates for review, not verified duplicate projects.
- The current completion-evidence rule uses an empty `Image` field as a proxy. It does not verify a completion certificate or inspect document contents.
- Data completeness and consistency vary across source fields; missing dates, statuses, images, and repeated work references can affect derived indicators.
- Results depend on the quality, consistency, and refresh date of the supplied CSVs.

### Potential next steps

- Build a human-reviewed validation set for financial anomalies and duplicate candidates.
- Report precision, recall, F1-score, false-positive rate, and reviewer agreement after validation.
- Replace the image-field proxy with explicit certificate/document verification and auditable evidence links.
- Add robust work-key reconciliation and MP-level aggregation safeguards.
- Add authentication, role-based access control, audit logs, secure data storage, and controlled report access before production use.
- Add geospatial cross-checks, document extraction, reviewer feedback, and longitudinal monitoring.

## 14. Responsible use and data governance

This project is a prototype decision-support system. It should be used to prioritise manual checks, not to make automatic allegations or adverse decisions. Reviewers should verify flagged records against the underlying recommendation, sanction, payment, completion, location, vendor, and supporting-document records. Access to the underlying datasets and exported reports should be limited to authorised personnel, and data should be handled according to the applicable government data-sharing and privacy requirements.

## 15. Project evidence and reproducibility

For a reproducible demonstration or evaluation, retain the following alongside the code:

- The version/date of each of the six source CSV files.
- The generated master-table snapshot and its row/column profile.
- The active similarity threshold and model settings used for the run.
- The exported audit CSV and Reports-page summary.
- A reviewer log recording which flags were confirmed, dismissed, or escalated.

The dataset figures in Section 3 are reproducible by reading `mplads_master_analytics_ready.csv` with Pandas and counting rows, unique values, non-null dates, and derived boolean fields. For example:

```python
import pandas as pd

df = pd.read_csv("mplads_master_analytics_ready.csv", low_memory=False)
print("Rows:", len(df))
print("Columns:", len(df.columns))
print("Unique Work values:", df["Work"].nunique())
print("MP names:", df["Hon'Ble Members Of Parliament"].nunique())
print("Constituencies:", df["Constituency"].nunique())
print("States/UT labels:", df["State"].nunique())
print("Sanctioned:", int(df["is_sanctioned"].sum()))
print("Completed:", int(df["is_completed"].sum()))
print("With expenditure:", int(df["has_expenditure"].sum()))
print("Missing image on completed rows:", int(df["flag_missing_completion_cert"].sum()))
```

AI output counts should be recorded from an actual application run and should not be inferred from the dataset profile alone.

---

**Built by Team Adolf Coders**  
*MPLADS AI Audit — Transparent Funds, Better Infrastructure.*
