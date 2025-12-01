[![Kaggle](https://img.shields.io/badge/Kaggle-Notebook-blue?style=for-the-badge&logo=kaggle)](https://www.kaggle.com/code/sergiikavun/ai-enterprise-agents)

# Enterprise Agents Capstone Project  

**Track**: Enterprise Agents  
**Kaggle Competition**: [Agents Intensive Capstone](https://www.kaggle.com/competitions/agents-intensive-capstone-project)

## 🎯 Objective
Dynamic pricing & logistics optimization via **multi-agent system** balancing **profit, market share, and compliance**.

## 🧠 Architecture
| Agent | Role |
|-------|------|
| **Demand Forecasting Agent** | Predicts demand using external signals |
| **Inventory Management Agent** | Optimizes stock levels & reorder points |
| **Pricing Optimization Agent** | Multi-objective price recommendation |
| **Risk Management Agent** | Enforces sanctions & compliance guardrails |
| **Enterprise Orchestrator** | Coordinates all agents & shared memory |

## 🔒 Key Features
- ✅ **Sanctions compliance** — instant price freeze during political events  
- ✅ **Predatory pricing prevention** — automatic risk alerts  
- ✅ **Real-time external data** — weather, competitors, news simulation  
- ✅ **Human-in-the-loop** — high-risk decisions flagged for review  
- ✅ **Performance dashboard** — profit metrics & risk distribution

## 📊 Results (30-Day Simulation)
| Metric | Value |
|--------|-------|
| **Total Decisions** | 1,500 |
| **Approval Rate** | **86.8 %** |
| **Total Expected Profit** | **$124.4 M** |
| **Sanctions Triggers** | 138 |

## 🚀 Quick Start
```bash
pip install -r requirements.txt
jupyter notebook enterprise_agents_capstone.ipynb
```

## 🛠️ Tech Stack
Python 3.11
Google Gemini API (mock-compatible)
Pandas / NumPy / Scikit-learn
Asyncio for real-time agent coordination

## Files
| File                               | Description                   |
| ---------------------------------- | ----------------------------- |
|   `ai-enterprise-agents.ipynb`     | Full runnable Kaggle notebook |
| `enterprise_agents_results.csv`    | Simulation results dataset    |
| `requirements.txt`                 | Python dependencies           |

[![Kaggle](https://kaggle.com/static/images/open-in-kaggle.svg)](https://www.kaggle.com/code/sergiikavun/ai-enterprise-agents)
