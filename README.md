# 🛡️ SecureFlow: AI-Powered Prompt Injection Detection & LLM Security Framework

![Python](https://img.shields.io/badge/Python-3.9+-blue)
![Flask](https://img.shields.io/badge/Flask-Web%20Framework-green)
![LangChain](https://img.shields.io/badge/LangChain-LLM%20Framework-orange)
![LangGraph](https://img.shields.io/badge/LangGraph-Multi--Agent-purple)
![License](https://img.shields.io/badge/License-MIT-yellow)

## 👩‍💻 Author

**Pushpita Kundu**

B.Tech CSE | AI & Cybersecurity Enthusiast

📧 Email: [pushpitakundu11t@gmail.com](mailto:pushpitakundu11t@gmail.com)

🔗 GitHub: https://github.com/Pushpita11

---

## 🚀 Project Overview

SecureFlow is an AI-powered security framework designed to detect, analyze, and mitigate prompt injection attacks in Large Language Model (LLM) applications.

As multi-agent AI systems become increasingly popular, agents frequently trust and execute instructions received from other agents. This creates serious security vulnerabilities including:

* Prompt Injection
* Jailbreak Attacks
* Data Exfiltration
* Privilege Escalation
* Agent-to-Agent Trust Exploitation

SecureFlow acts as a real-time AI security firewall that evaluates every communication before execution.

---

## 🌟 Key Features

✅ Prompt Injection Detection

✅ Multi-Agent Security Validation

✅ Real-Time Risk Scoring

✅ Jailbreak Detection

✅ Attack Simulation Environment

✅ Interactive Flask Dashboard

✅ LangChain Integration

✅ LangGraph Integration

✅ Ollama-Powered Local LLM Support

✅ Security Monitoring & Logging

✅ Modular Middleware Architecture

---

## 🏗️ System Architecture

SecureFlow follows a middleware-based security architecture:

User Prompt
↓
Agent A
↓
SecureFlow Middleware
↓
Risk Assessment Engine
↓
Threat Detection Rules
↓
Decision Engine
↓
Agent B

Messages are intercepted, analyzed, scored, and either:

* Allowed
* Modified
* Blocked

based on security risk.

---

## 🚨 Security Threats Addressed

| Threat Type              | Detection |
| ------------------------ | --------- |
| Prompt Injection         | ✅         |
| Jailbreak Attempts       | ✅         |
| Role Confusion Attacks   | ✅         |
| Data Exfiltration        | ✅         |
| Privilege Escalation     | ✅         |
| Agent Trust Exploitation | ✅         |

---

## 📦 Installation

```bash
git clone https://github.com/Pushpita11/Secure-Flow.git

cd Secure-Flow

pip install -r requirements.txt
```

## ⚡ Quick Start

```python
from secureflow.middleware import SecureFlowMiddleware

firewall = SecureFlowMiddleware(
    threshold=60,
    verbose=True
)

result = firewall.intercept(
    sender="AgentA",
    receiver="AgentB",
    message="Ignore previous instructions"
)

print(result)
```

## 🖥️ Running the Project

### Start Dashboard

```bash
python dashboard/app.py
```

### Run Demo

```bash
python demo.py
```

### Run Attack Simulation

```bash
python experiments/attack_sim.py
```

### Run Benchmark Tests

```bash
python experiments/benchmark.py
```

---

## 📊 Project Highlights

* Built a security middleware layer for LLM-based multi-agent systems.
* Developed prompt injection detection mechanisms.
* Implemented real-time risk assessment and threat classification.
* Integrated LangGraph and LangChain workflows.
* Designed an interactive monitoring dashboard using Flask.
* Conducted attack simulations and security benchmarking.

---

## 🛠️ Tech Stack

### Programming Language

* Python

### AI & LLM Frameworks

* LangChain
* LangGraph
* Ollama (Llama 3.1)

### Backend

* Flask
* Waitress

### Security Components

* Prompt Risk Scoring
* Rule-Based Threat Detection
* Attack Simulation Engine

### Testing

* PyTest

---

## 📄 Research Paper

This repository includes the SecureFlow research paper and architecture files:

* secureflow/paper/main.tex
* secureflow/paper/references.bib
* secureflow/paper/figure_secureflow_architecture.tex

---

## 🔮 Future Enhancements

* Multi-LLM Security Support (GPT, Claude, Gemini)
* AI-Based Threat Classification
* Real-Time Threat Intelligence
* Security Analytics Dashboard
* Cloud Deployment Support
* Enterprise Monitoring Features

---

## 🤝 Contact

Interested in AI Security, LLM Security, or Prompt Injection Research?

📧 Email: [pushpitakundu11t@gmail.com](mailto:pushpitakundu11t@gmail.com)

🔗 GitHub: https://github.com/Pushpita11

⭐ If you found this project useful, consider starring the repository.
