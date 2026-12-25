# 🔐 AI Kill Chain Monitor
### Human-Guided AI Cybersecurity Assessment System

AI Kill Chain Monitor is a modular cybersecurity assessment framework designed to automate network reconnaissance, identify potential security risks, and support informed security decisions through human-guided analysis.

The project combines traditional security scanning techniques with rule-based risk classification. Its planned LLM integration using **Ollama** will introduce contextual security analysis, natural-language explanations, and AI-assisted remediation recommendations.

## 🚀 Features

### Current Implementation
- **Network Scanning:** Uses Nmap to discover open ports and running services on authorized targets.
- **Service Detection:** Collects information about discovered network services.
- **Risk Classification:** Applies rule-based logic to categorize potential risks.
- **Severity Assessment:** Assigns High, Medium, and Low severity levels.
- **Input Validation:** Validates scan inputs and processes discovered findings.
- **Structured Reporting:** Generates JSON-based scan results.
- **Modular Architecture:** Separates scanning, validation, API handling, and data models.

### Planned LLM Integration
- **AI-Powered Security Analysis:** Integrate a locally hosted LLM through Ollama to analyze scan findings.
- **Context-Aware Risk Explanations:** Generate understandable explanations of potential security concerns.
- **AI-Assisted Recommendations:** Suggest remediation and further investigation steps.
- **Structured LLM Outputs:** Generate consistent, machine-readable security assessments.
- **Human-in-the-Loop Validation:** Allow security analysts to review and validate AI-generated findings.
- **LLM Evaluation:** Evaluate response quality, consistency, and factual grounding using predefined test cases.

## 🏗️ System Architecture

The proposed workflow consists of the following stages:

1. **Target Configuration:** Specify an authorized target for security assessment.
2. **Network Reconnaissance:** Perform Nmap-based scanning to discover open ports and services.
3. **Finding Validation:** Process scan results, remove duplicates, and validate discovered information.
4. **Rule-Based Risk Assessment:** Apply predefined rules to classify potential security risks.
5. **LLM-Based Analysis (Planned):** Use Ollama to interpret findings and generate contextual explanations.
6. **Human Review (Planned):** Allow analysts to review and validate AI-generated assessments.
7. **Security Reporting:** Produce structured results and security recommendations.

## ⚙️ Tech Stack

| Component | Technology |
|---|---|
| Programming Language | Python |
| Backend Framework | FastAPI |
| Network Scanner | Nmap |
| LLM Runtime (Planned) | Ollama |
| API Documentation | Swagger UI |
| Data Format | JSON |
| Testing | Pytest (Planned) |

## 📁 Project Structure

```text
ai-kill-chain/
│
├── main.py                  # FastAPI application
├── scanner.py               # Network scanning logic
├── validator.py             # Finding validation and risk classification
├── models.py                # Input and data models
│
├── data/
│   └── scan_results.json    # Structured scan results
│
├── requirements.txt
└── README.md
```

Additional modules for LLM analysis, prompt engineering, and evaluation will be introduced as development progresses.

## 🧠 Key Concepts

- Network Reconnaissance
- Vulnerability Assessment
- Rule-Based Risk Classification
- Large Language Model (LLM) Integration
- Prompt Engineering and Context Engineering
- Human-in-the-Loop AI Systems
- Structured AI Outputs
- Explainable Security Analysis

## 🛡️ Security Considerations

- Scanning is intended only for systems for which explicit authorization has been obtained.
- AI-generated findings are advisory and should not be treated as confirmed vulnerabilities.
- Human validation remains an essential part of the assessment process.
- The LLM is intended for analysis and recommendations, not autonomous execution of security operations.

## 🔮 Future Scope

- Complete Ollama-based LLM integration.
- Context-aware security analysis and risk explanations.
- AI-assisted remediation recommendations.
- Human approval and feedback mechanisms.
- Evaluation of LLM-generated security assessments.
- Interactive security monitoring dashboard.
- Automated PDF security reports.

## ⚠️ Disclaimer

This project is developed for educational and authorized cybersecurity assessment purposes only. Users are responsible for ensuring that all scanning activities comply with applicable laws and permissions.
