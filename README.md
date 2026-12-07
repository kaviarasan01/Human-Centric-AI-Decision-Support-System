# Market Mind – Human-Centric AI Decision Support System

## Project Title

A Human-Centric AI Decision Support System Using Fast, Slow, and Control Reasoning for Business Strategy

## Abstract

Market Mind is a human-centric Artificial Intelligence decision support system designed to assist business managers in analysing business data and making informed strategic decisions. The system integrates Fast Reasoning, Slow Reasoning and Control Reasoning to identify business trends, evaluate strategic alternatives and validate recommendations.

The proposed framework processes structured business datasets, calculates key performance indicators, identifies potential risks and opportunities, and generates explainable strategic recommendations while preserving human decision-making authority.

## Problem Statement

Traditional business decision-making methods involve extensive manual analysis and are often time-consuming. Conventional AI systems may generate recommendations without sufficient explanations, evidence or validation, leading to unreliable decisions and excessive dependence on automated systems.

Market Mind aims to address these limitations through a structured reasoning framework that combines analytical efficiency, strategic evaluation, recommendation validation and human oversight.

## Objectives

- Analyse structured business datasets efficiently.
- Identify business trends, anomalies, risks and opportunities.
- Evaluate multiple strategic alternatives.
- Validate recommendations using supporting evidence and organisational constraints.
- Provide explainable and transparent strategic recommendations.
- Preserve human authority over final business decisions.

## Proposed System

The proposed system consists of three major reasoning mechanisms:

### 1. Fast Reasoning

- Rapid business data analysis.
- Revenue and sales trend identification.
- Anomaly detection.
- Business opportunity identification.
- Initial strategic signal generation.

### 2. Slow Reasoning

- Detailed strategic evaluation.
- Comparison of business alternatives.
- Financial, operational and market risk assessment.
- Multi-criteria decision analysis.
- What-if scenario analysis.

### 3. Control Reasoning

- Logical consistency verification.
- Evidence-based recommendation validation.
- Budget constraint verification.
- Risk tolerance assessment.
- Identification and rejection of unsupported recommendations.

## Key Features

- CSV and Excel dataset upload.
- Automated data preprocessing.
- Business KPI computation.
- Interactive business analytics dashboard.
- Fast, Slow and Control Reasoning.
- Strategic recommendation generation.
- Strategy comparison.
- What-if scenario simulation.
- Explainable AI recommendations.
- Human-in-the-loop decision-making.
- Feedback and decision history.
- Risk assessment and validation.

## Proposed Technology Stack

| Component | Technology |
|---|---|
| Programming Language | Python |
| Frontend | Streamlit |
| Backend | Python |
| Data Processing | Pandas, NumPy |
| Data Visualisation | Plotly |
| Machine Learning | Scikit-learn |
| Database | SQLite |
| Testing Framework | Pytest |
| Development Environment | Google Antigravity |
| Version Control | Git and GitHub |

## System Architecture

```mermaid
flowchart TD
    A[Business Dataset Upload] --> B[Data Validation]
    B --> C[Data Preprocessing]
    C --> D[KPI Computation]
    D --> E[Fast Reasoning]
    E --> F[Slow Reasoning]
    F --> G[Control Reasoning]
    G --> H{Validation Successful?}
    H -->|Yes| I[Explainable Recommendations]
    H -->|No| F
    I --> J[Human Decision Making]
    J --> K[Feedback and Decision History]
```

## System Modules

### Module 1 – Data Collection and Preprocessing

Collects business datasets in CSV or Excel format and performs schema validation, missing-value handling and duplicate detection.

### Module 2 – Business Analytics

Computes business performance indicators such as total revenue, expenses, net profit, profit margin, revenue growth and sales growth.

### Module 3 – Fast Reasoning

Identifies immediate business trends, anomalies, risks and opportunities using statistical analysis.

### Module 4 – Slow Reasoning

Evaluates strategic alternatives, compares potential outcomes and assesses multidimensional business risks.

### Module 5 – Control Reasoning

Validates strategic recommendations based on logical consistency, empirical evidence, budget limitations and organisational constraints.

### Module 6 – Explainable Recommendations

Presents validated strategic recommendations with supporting evidence, expected benefits, assumptions and associated risks.

### Module 7 – Human Feedback

Allows business managers to accept, reject or request refinement of recommendations while retaining final decision-making authority.

## Proposed Project Structure

```text
Market-Mind/
│
├── app.py
├── modules/
│   ├── preprocessing.py
│   ├── analytics.py
│   ├── fast_reasoning.py
│   ├── slow_reasoning.py
│   ├── control_reasoning.py
│   ├── recommendations.py
│   └── feedback.py
│
├── pages/
├── data/
│   └── sample_business_data.csv
├── database/
├── tests/
├── screenshots/
├── requirements.txt
├── IMPLEMENTATION_SUMMARY.md
├── README.md
└── .gitignore
```

## Installation and Execution

The following instructions apply once the proposed project files have been created.

### Step 1: Clone the Repository

```bash
git clone <your-github-repository-url>
```

### Step 2: Navigate to the Project Directory

```bash
cd Market-Mind
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Run the Application

```bash
streamlit run app.py
```

### Step 5: Open the Application

```text
http://localhost:8501
```

## Dataset

The system is designed to process structured business datasets containing attributes such as:

- Date
- Product
- Category
- Revenue
- Expenses
- Units Sold
- Customer Count
- Marketing Expenditure
- Inventory

Synthetic business datasets may be used for demonstration and testing purposes.

## Sample Output

### 1. Home Page



### 2. Business Dataset Upload



### 3. Data Preprocessing



### 4. Business KPI Dashboard



### 5. Fast Reasoning Output



### 6. Slow Reasoning Output



### 7. Control Reasoning Validation



### 8. Strategic Recommendations



### 9. Risk Assessment



### 10. Human Feedback Interface



## System Testing

| Test ID | Test Scenario | Expected Result | Status |
|---|---|---|---|
| TC01 | Valid CSV upload | Dataset loaded successfully | Pending |
| TC02 | Valid Excel upload | Dataset loaded successfully | Pending |
| TC03 | Invalid file format | Error message displayed | Pending |
| TC04 | Missing values | Missing values handled | Pending |
| TC05 | KPI computation | Correct KPI values calculated | Pending |
| TC06 | Fast Reasoning | Business trends identified | Pending |
| TC07 | Slow Reasoning | Strategic alternatives evaluated | Pending |
| TC08 | Budget constraint violation | Invalid strategy rejected | Pending |
| TC09 | Unsupported recommendation | Recommendation rejected or flagged | Pending |
| TC10 | Human feedback | Feedback recorded successfully | Pending |

### Run Automated Tests

```bash
pytest tests/
```

## Expected Results

- Efficient business data analysis.
- Identification of business risks and opportunities.
- Transparent strategic recommendations.
- Evidence-based recommendation validation.
- Improved human oversight of AI-assisted decisions.
- Reduced dependence on unsupported automated recommendations.

## Project Innovation

The primary contribution of Market Mind is the integration of three complementary reasoning mechanisms within a unified business decision support framework.

Unlike conventional recommendation systems, the proposed framework introduces an independent Control Reasoning layer to validate strategic recommendations before presenting them to human decision-makers.

## Sustainable Development Goals

The project aligns with the following United Nations Sustainable Development Goals:

- **SDG 8:** Decent Work and Economic Growth.
- **SDG 9:** Industry, Innovation and Infrastructure.
- **SDG 12:** Responsible Consumption and Production.
- **SDG 17:** Partnerships for the Goals.

## Future Enhancements

- Advanced business forecasting models.
- Personalised business memory.
- Real-time business data integration.
- Advanced explainable AI techniques.
- Multilingual strategic recommendations.
- Cloud-based deployment.
- Integration with enterprise resource planning systems.

## Team Members

**Team Number:** TEAMNO389

| Name | Role |
|---|---|
| Naveen Kumar E | Project Team Member |
| Kaviarasan | Project Team Member |
| Rohit | Project Team Member |

## Project Guides

- Dr. Sripriya Ranganathan
- Dr. N. S. Gowri Ganesh

## Institution

Saveetha Engineering College, Thandalam, Chennai, Tamil Nadu, India.

Department of Artificial Intelligence and Data Science.

## References

1. Rastogi et al., “Deciding Fast and Slow: The Role of Cognitive Biases in AI-assisted Decision-making,” 2022. https://doi.org/10.1145/3512930

2. Xu et al., “Towards Human-Centric Autonomous Driving: A Fast-Slow Architecture Integrating Large Language Model Guidance with Reinforcement Learning,” 2025. https://arxiv.org/abs/2505.06875

3. Reis et al., “A Context-Aware Decision Support System for Selecting Explainable Artificial Intelligence Methods in Business Organizations,” 2025. https://doi.org/10.1016/j.compind.2024.104233

## Conclusion

Market Mind proposes a human-centric approach to AI-assisted business decision-making by integrating Fast, Slow and Control Reasoning. The framework aims to provide transparent, evidence-based and validated strategic recommendations while ensuring that final business decisions remain under human controls.

---

**Academic Mini Project | Review 2 | 2026–2027**
