TRACE Lite

Transaction Risk Analysis & Connection Engine

Follow the money. Reveal the network. Protect the people.

[Project Overview] · [Features] · [Architecture] · [Installation] · [Usage] · [Ethics]

⸻

1. Overview

TRACE Lite is a financial transaction analysis prototype designed to identify potentially suspicious transaction patterns, assess financial risk, and reveal relationships between accounts.

Financial fraud does not always occur through a single suspicious transaction. Funds may move across multiple accounts, creating complex transaction patterns that are difficult to identify through isolated analysis.

TRACE Lite addresses this challenge by combining transaction-level analysis, account risk assessment, and network visualization within one analytical environment.

The system transforms raw transaction records into structured information that supports further investigation and human decision-making.

Project category: Financial Technology / Fraud Detection
Application type: Web-based analytical prototype
Demonstration dataset: 1,000 fictional transactions

2. Key Features

2.1. CSV Data Validation

The system is designed to accept transaction datasets in CSV format.

The validation process checks:

* Required column availability.
* Data type consistency.
* Missing or invalid values.
* Transaction and account identifiers.
* Dataset structure and basic integrity.

After validation, the application provides an overview of the uploaded dataset, including transaction count, unique account count, and total transaction volume.

2.2. Anomaly Detection

TRACE Lite analyses transaction behaviour to identify patterns that may require further investigation.

The proposed detection approach considers several independent indicators:

* Unusually large transfers relative to account activity.
* Unusual transaction timing and rapid sequences of transfers.
* Newly created accounts receiving and forwarding significant funds.
* Multiple incoming transfers from different accounts.
* Additional behavioural indicators identified through dataset exploration.

The detection logic is designed to combine multiple signals rather than rely on a single isolated condition.

2.3. Risk Scoring

Each transaction and account receives a risk score ranging from 0 to 100.

Score	Risk Level
0–39	Low
40–69	Medium
70–100	High

The system is designed to provide up to three human-readable explanations for each risk assessment.

These explanations help analysts understand which behavioural indicators contributed to the assigned score.

A high risk score represents a reason for further investigation, not proof of fraudulent activity.

2.4. Network Analysis

TRACE Lite applies graph-based analysis to explore relationships between financial accounts.

The network model represents:

* Nodes: Individual accounts.
* Directed edges: Transfers between accounts.
* Node attributes: Account-related information and risk levels.
* Connections: Direct and indirect relationships between accounts.

The system is intended to support one-hop and two-hop exploration around a selected account.

This approach helps identify potential intermediary chains and relationships that may not be visible when transactions are examined individually.

2.5. Results Export

The application is designed to generate a results.csv file containing risk scores for all 1,000 demonstration transactions.

The required output format contains exactly two columns:

transaction_id,risk_score

The exported scores must match the values displayed in the application.

Transactions with a risk score of 70 or above are classified as high-risk indicators for further review.

3. System Architecture

TRACE Lite follows a modular analytical workflow.

          CSV DATASET
               |
               v
        DATA VALIDATION
               |
               v
       DATA PROCESSING
               |
               v
       ANOMALY DETECTION
               |
               v
         RISK SCORING
          /         \
         v           v
  ACCOUNT ANALYSIS  TRANSACTION ANALYSIS
         \           /
          v         v
        NETWORK ANALYSIS
               |
               v
        RESULTS EXPORT
               |
               v
          results.csv

Core Components

Component	Responsibility
Data Validation	Checks dataset structure and integrity
Data Processing	Prepares transaction records for analysis
Anomaly Detection	Identifies potentially unusual behaviour
Risk Scoring	Calculates transaction and account risk scores
Network Analysis	Explores account relationships and transfer chains
Results Export	Generates the required CSV output

4. Analytical Approach

The analytical process is based on behavioural indicators extracted from transaction data.

Rather than treating every unusual operation as suspicious, TRACE Lite aims to evaluate several factors together.

The approach prioritizes:

1. Identifying relevant behavioural patterns.
2. Evaluating the significance of individual indicators.
3. Combining independent signals into a risk assessment.
4. Avoiding duplicate contributions from overlapping indicators.
5. Providing understandable explanations.
6. Reviewing high-risk results against the original transaction records.

The exact implementation of detection rules and score calculations will be documented according to the final codebase.

5. Investigation Concept

TRACE Case Intelligence

TRACE Case Intelligence is an additional concept focused on grouping related alerts into unified investigation cases.

Instead of presenting disconnected warnings, the proposed functionality organizes related transactions and accounts into a shared analytical context.

A case may include:

* Related transactions and accounts.
* Chronological fund movement.
* A network visualization.
* Identified behavioural indicators.
* An overall risk context.

TRACE Feedback Loop

Another proposed extension is an analyst feedback mechanism with three review statuses:

* Confirmed Suspicious
* False Positive
* Needs Further Review

Collected feedback could support future evaluation of detection rules and analytical performance.

These concepts represent potential extensions and should not be interpreted as implemented features unless confirmed in the final application.

6. Technology Stack

Technology	Purpose
Python	Core application logic
Pandas	Data manipulation and processing
NumPy	Numerical operations
Streamlit	Interactive web application
NetworkX	Graph construction and network analysis
Plotly	Interactive data visualization
GitHub	Version control and collaboration

The final dependencies and versions will be specified in requirements.txt.

7. Repository Structure

The following structure represents the planned organization of the project. It will be updated to match the actual repository after development.

TRACE-Lite/
│
├── README.md
├── app.py
├── requirements.txt
├── results.csv
│
├── data/
│   └── sample_transactions.csv
│
├── modules/
│   ├── validation.py
│   ├── anomaly_detection.py
│   ├── risk_scoring.py
│   └── network_analysis.py
│
└── assets/
    └── project_images/

8. Installation and Setup

The following instructions describe the intended setup for a Python and Streamlit application. Exact filenames and commands must be verified against the final implementation.

Prerequisites

* Python 3.10 or a compatible version.
* Git.
* pip.
* A local copy of the repository.

Clone the Repository

git clone <REPOSITORY_URL>
cd TRACE-Lite

Install Dependencies

pip install -r requirements.txt

Run the Application

streamlit run app.py

The exact entry point and installation requirements will be confirmed after integration and testing.

9. Input and Output

Input

The application is designed to process a CSV dataset containing financial transaction records.

The final documentation will specify the exact required column names, accepted data types, and validation rules.

Output

The primary required output is:

results.csv

Expected format:

transaction_id	risk_score
TXN_001	25
TXN_002	78
TXN_003	46

Illustrative values only.

The final file must contain exactly two columns and one score for each transaction in the demonstration dataset.

10. Ethical Considerations and Limitations

TRACE Lite is an analytical support tool and does not make autonomous financial or legal decisions.

Its development follows these principles:

* Human oversight: All final decisions remain with human analysts.
* Explainability: Risk assessments should include understandable reasons.
* Privacy: Demonstration data is fictional.
* Non-discrimination: Unrelated personal or geographic characteristics must not independently determine risk.
* Transparency: Risk scores indicate potential concerns, not confirmed wrongdoing.

The system may produce false positives or fail to identify sophisticated suspicious patterns.

Its results should therefore be interpreted as indicators for further investigation rather than definitive conclusions.

11. Development Priorities

The project follows a development sequence focused on delivering the mandatory functionality first.

Phase	Development Focus
01	Dataset exploration and validation
02	Anomaly detection and risk scoring
03	Network analysis and intermediary chains
04	Dashboard integration
05	Testing and output verification
06	Documentation and submission

Additional investigation and feedback features may be considered after the core functionality is stable.

12. Team

Mukhayyo — Team Captain

Project coordination, task distribution, team communication, and overall project direction.

Nursaule — Backend Developer

Backend development, data processing, analytical logic, and implementation of core system functionality.

Anelya — Documentation & Project Communications

Technical documentation, README preparation, project description, presentation materials, and communication of the system’s functionality.

⸻

Project Status

TRACE Lite is being developed as a lightweight prototype for financial transaction risk analysis and network exploration.

Implementation details, supported functionality, and execution instructions will be updated as development progresses.

TRACE Lite — Follow the money. Reveal the network. Protect the people.
