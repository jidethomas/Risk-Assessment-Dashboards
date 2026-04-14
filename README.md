# 📊 Risk Assessment Dashboards

> **Maintained by:** [Jide Thomas](https://github.com/jidethomas) | CISA · CISM · CRISC | Lead Cybersecurity GRC Leader

[![Tableau](https://img.shields.io/badge/Tableau-E97627?style=for-the-badge&logo=tableau&logoColor=white)](https://www.tableau.com)
[![Splunk](https://img.shields.io/badge/Splunk-000000?style=for-the-badge&logo=splunk&logoColor=white)](https://www.splunk.com)
[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)

---

## 📋 Overview

This repository contains **risk assessment dashboard templates, scripts, and configurations** for visualizing cybersecurity risk data across enterprise environments. Built with real-world GRC leadership experience to transform raw risk data into actionable executive insights.

**What this repository provides:**
- Pre-built Tableau and Splunk dashboard templates
- Python scripts for risk data aggregation and transformation
- Risk scoring methodology (5x5 matrix)
- Executive-level and technical reporting templates

---

## 🎯 Dashboard Types

### 1. 🛡️ Enterprise Risk Register Dashboard
Visualizes the organization's risk landscape with heatmaps, trend analysis, and risk ownership tracking.

**Key metrics displayed:**
- Total risks by category (Operational, Compliance, Strategic, Cyber)
- Risk severity distribution (5x5 matrix)
- Risk trend over time (improving/deteriorating)
- Risk owner accountability tracking
- Top 10 critical risks with remediation status

### 2. 📋 Compliance Status Dashboard
Tracks compliance posture across multiple frameworks simultaneously.

**Frameworks supported:**
- PCI DSS control status
- NIST CSF maturity tiers
- ISO 27001 control implementation
- SOC 2 Trust Services Criteria
- SOX ITGC control effectiveness

### 3. 🔍 Vendor Risk Dashboard
Third-party risk monitoring and assessment visualization.

**Key features:**
- Vendor risk tiering (Critical/High/Medium/Low)
- UpGuard score integration
- SOC 2 report expiry tracking
- Vendor assessment due dates
- Concentration risk analysis

### 4. 📈 Audit Findings Tracker
Tracks internal and external audit findings through the remediation lifecycle.

**Metrics tracked:**
- Finding age and SLA compliance
- Remediation velocity by business unit
- Repeat findings rate
- Finding severity distribution
- Management response status

---

## 🔧 Technology Stack

| Tool | Use Case | Dashboard Type |
|---|---|---|
| **Tableau** | Executive & operational dashboards | Risk Register, Compliance |
| **Splunk** | Real-time security monitoring | Threat Detection, SIEM |
| **Power BI** | Enterprise reporting integration | Board-level reporting |
| **Python (pandas)** | Data processing & transformation | All dashboard types |
| **Excel/CSV** | Data input & manual feeds | Risk Register |

---

## 📂 Repository Structure

```
Risk-Assessment-Dashboards/
├── README.md
├── tableau/
│   ├── Enterprise-Risk-Register.twb
│   ├── Compliance-Status-Dashboard.twb
│   ├── Vendor-Risk-Dashboard.twb
│   └── Audit-Findings-Tracker.twb
├── splunk/
│   ├── security-monitoring-queries.spl
│   ├── compliance-monitoring-searches.spl
│   └── dashboard-xmls/
│       ├── threat-monitoring.xml
│       └── compliance-posture.xml
├── python/
│   ├── risk_data_aggregator.py
│   ├── compliance_score_calculator.py
│   └── vendor_risk_processor.py
├── templates/
│   ├── Risk-Register-Template.xlsx
│   ├── Risk-Heatmap-Template.xlsx
│   └── Executive-Risk-Report-Template.pptx
└── docs/
    ├── Risk-Scoring-Methodology.md
    └── Dashboard-User-Guide.md
```

---

## 📊 Risk Scoring Methodology (5x5 Matrix)

```
LIKELIHOOD →
         1          2         3          4          5
        Rare    Unlikely   Possible   Likely    Almost
                                                Certain
    5  ┌──────┬──────┬──────┬──────┬──────┐
 I  C  │  5   │  10  │  15  │  20  │  25  │  CRITICAL
 M  a  ├──────┼──────┼──────┼──────┼──────┤
 P  t  │  4   │   8  │  12  │  16  │  20  │  HIGH
 A  e  ├──────┼──────┼──────┼──────┼──────┤
 C  s  │  3   │   6  │   9  │  12  │  15  │  MEDIUM
 T  t  ├──────┼──────┼──────┼──────┼──────┤
    r  │  2   │   4  │   6  │   8  │  10  │  LOW
 ↓  o  ├──────┼──────┼──────┼──────┼──────┤
    p  │  1   │   2  │   3  │   4  │   5  │  MINIMAL
    h  └──────┴──────┴──────┴──────┴──────┘
        Red (Critical) | Orange (High) | Yellow (Medium) | Green (Low)
```

---

## 🚀 Quick Start

### Tableau Dashboards
1. Download the `.twb` file from the `tableau/` directory
2. Open in Tableau Desktop (version 2022.1 or later)
3. Connect to your data source (CSV, Excel, or database)
4. Publish to Tableau Server or Tableau Public

### Splunk Queries
1. Copy the `.spl` search queries from the `splunk/` directory
2. Paste into Splunk Search & Reporting app
3. Save as reports or add to dashboards

### Python Data Processing
```bash
pip install pandas openpyxl matplotlib seaborn
python python/risk_data_aggregator.py --input data/risk_register.xlsx --output reports/
```

---

## 👤 About the Author

**Jide Thomas, MSc Cybersecurity | CISA · CISM · CRISC**

Lead Cybersecurity GRC Leader with 10+ years of experience in enterprise risk management, IT audit, and compliance. Expert in risk visualization and executive reporting for PCI DSS, NIST CSF, ISO 27001, and SOC 2 environments.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=flat&logo=linkedin)](https://www.linkedin.com/in/jide-thomas-msc-cybersecurity-cisa-cism-crisc-a80b1b1b7/)
[![GitHub](https://img.shields.io/badge/GitHub-jidethomas-181717?style=flat&logo=github)](https://github.com/jidethomas)

---

*Last updated: April 2026 | For enterprise GRC and cybersecurity risk management*
