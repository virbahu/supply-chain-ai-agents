# 🤖 supply-chain-ai-agents

[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)
[![CrewAI](https://img.shields.io/badge/CrewAI-latest-red.svg)](https://crewai.com/)
[![LangChain](https://img.shields.io/badge/LangChain-0.2+-green.svg)](https://langchain.com/)
[![OpenAI](https://img.shields.io/badge/OpenAI-GPT--4o-black.svg)](https://openai.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Google Scholar](https://img.shields.io/badge/Google%20Scholar-Virbahu%20Jain-4285F4?logo=googlescholar&logoColor=white)](https://scholar.google.com/citations?user=4SN8o-QAAAAJ&hl=en)

> **Multi-agent AI systems for autonomous supply chain procurement optimization, emissions reduction, and intelligent supplier negotiation.**
>
> ---
>
> ## 📋 Overview
>
> **supply-chain-ai-agents** is a production-ready multi-agent AI framework built on CrewAI and LangChain that transforms supply chain operations from reactive to proactive. The system deploys specialized AI agents — each with domain expertise — that collaborate autonomously to optimize procurement decisions, reduce Scope 3 emissions, and surface intelligence that would take human analysts weeks to compile.
>
> Traditional supply chain management is bottlenecked by the speed of human analysis: RFQ cycles take weeks, supplier risk assessments are manual, and emissions data is reviewed annually. This framework changes that by:
>
> - Deploying **specialized AI agents** for procurement, supplier intelligence, carbon accounting, and risk analysis
> - - Enabling **autonomous multi-agent workflows** where agents collaborate, delegate, and iterate toward optimal decisions
>   - - Integrating with **ERP, procurement, and sustainability platforms** for real-time data ingestion
>     - - Delivering **explainable recommendations** with full audit trails for enterprise governance
>      
>       - ---
>
> ## 🖼️ Multi-Agent System Overview
>
> ![Multi-Agent Supply Chain](https://img.shields.io/badge/Multi--Agent-Procurement%20%7C%20Carbon%20%7C%20Risk%20%7C%20Market-blueviolet?style=for-the-badge&logo=robot)
>
> ```
>  ORCHESTRATOR (CrewAI Manager)
>       │
>       ├──► 🛒 Procurement Agent     → RFQ generation, bid scoring, negotiation
>       ├──► 🌿 Carbon Analyst Agent  → Scope 3 mapping, emission factor matching
>       ├──► ⚠️  Risk Assessment Agent → Geo/financial/climate disruption modeling
>       ├──► 📊 Market Research Agent  → Commodity prices, alternative sourcing
>       └──► 🏭 Supplier Intel Agent   → ESG scoring, financial health, tier mapping
> ```
>
> ---
>
> ## 🏗️ Architecture Diagram
>
> ```
> ╔═══════════════════════════════════════════════════════════════════╗
> ║           SUPPLY CHAIN AI AGENTS — MULTI-AGENT ARCHITECTURE      ║
> ╠═══════════════════════════════════════════════════════════════════╣
> ║                                                                   ║
> ║  DATA LAYER                                                       ║
> ║  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────────────┐ ║
> ║  │ ERP/SAP  │  │ Supplier │  │  Carbon  │  │  Market Price    │ ║
> ║  │   APIs   │  │ Database │  │   DBs    │  │  Feeds (APIs)    │ ║
> ║  └────┬─────┘  └────┬─────┘  └────┬─────┘  └────────┬─────────┘ ║
> ║       └─────────────┴─────────────┴─────────────────┘           ║
> ║                                   │                               ║
> ║                      ┌────────────▼───────────┐                  ║
> ║                      │   Orchestration Layer   │                  ║
> ║                      │   CrewAI Manager Agent  │                  ║
> ║                      │   (Task Routing + QA)   │                  ║
> ║                      └───┬────┬────┬────┬──────┘                  ║
> ║                          │    │    │    │                          ║
> ║  ┌───────────────┐  ┌────▼──┐    ┌──▼──┐   ┌──────────────────┐  ║
> ║  │ Procurement   │  │Supplier│   │Risk │   │  Carbon Analyst  │  ║
> ║  │ Agent         │  │Intel.  │   │Agent│   │  Agent (Scope 3) │  ║
> ║  │ • RFQ gen     │  │• ESG   │   │• SC │   │  • EF matching   │  ║
> ║  │ • Negotiation │  │• Tier  │   │• Geo│   │  • Reduction     │  ║
> ║  │ • Bid scoring │  │  Score │   │• FX │   │    pathways      │  ║
> ║  └───────────────┘  └───────┘   └─────┘   └──────────────────┘  ║
> ║                                                                   ║
> ║                      ┌────────────────────────┐                   ║
> ║                      │   Output & Integration  │                  ║
> ║                      │   • Procurement Recs    │                  ║
> ║                      │   • Supplier Scorecards │                  ║
> ║                      │   • Scope 3 Reports     │                  ║
> ║                      │   • Risk Alerts         │                  ║
> ║                      └────────────────────────┘                  ║
> ╚═══════════════════════════════════════════════════════════════════╝
> ```
>
> ---
>
> ## ❗ Problem Statement
>
> ### The Supply Chain Intelligence Gap
>
> Modern enterprise supply chains are drowning in data but starving for intelligence. Procurement teams face exponentially growing complexity while operating with fundamentally human-speed analytical capacity.
>
> | Pain Point | Scale of Impact | Traditional Solution Limitation |
> |---|---|---|
> | **RFQ Cycle Time** | 3–12 weeks per category | Manual, sequential process |
> | **Supplier Risk Blindspots** | 73% of disruptions from Tier 2+ | Limited to Tier 1 monitoring |
> | **Emissions Attribution** | 12+ months for Scope 3 inventory | Annual surveys, massive lag |
> | **Procurement Savings** | 8–15% untapped on average | Analyst bandwidth constraints |
> | **Sustainability Tradeoffs** | Cost vs. carbon rarely optimized | Siloed sustainability teams |
> | **Market Intelligence** | Commodity shifts detected late | Weekly/monthly review cycles |
>
> > *"The bottleneck in supply chain optimization is not data — it's the capacity to reason over it continuously, across dimensions, faster than markets move."*
> >
> > ---
> >
> > ## ✅ Solution Overview
> >
> > ### The 5-Agent Collaboration Framework
> >
> > **Agent 1: Procurement Orchestrator**
> > Receives procurement objectives (category, volume, target price, sustainability requirements) and decomposes them into sub-tasks distributed across specialist agents. Aggregates outputs into ranked recommendations with full decision rationale.
> >
> > **Agent 2: Supplier Intelligence Agent**
> > Continuously monitors supplier ESG scores, financial health indicators, production capacity signals, and geopolitical risk factors. Maintains a live supplier scorecard with automated alert generation for threshold breaches.
> >
> > **Agent 3: Carbon Analyst Agent**
> > Matches commodity and supplier characteristics to emission factor databases (EXIOBASE, ecoinvent), computes Scope 3 Category 1 emissions for each sourcing option, and identifies low-carbon alternatives with comparable cost/quality profiles.
> >
> > **Agent 4: Market Research Agent**
> > Tracks commodity price indices, alternative sourcing markets, and supply-demand signals. Provides real-time context for negotiation positioning and identifies arbitrage opportunities across geographies.
> >
> > **Agent 5: Risk Assessment Agent**
> > Models supply chain disruption probability across geographic, financial, regulatory, and climate dimensions. Quantifies financial exposure and recommends diversification strategies.
> >
> > ---
> >
> > ## 💻 Code, Installation & Analysis
> >
> > ### Prerequisites
> >
> > | Requirement | Version |
> > |---|---|
> > | Python | 3.10+ |
> > | OpenAI API Key | GPT-4o access |
> > | Memory | 8 GB RAM |
> > | Optional | Anthropic Claude API |
> >
> > ### Installation
> >
> > ```bash
> > # Clone the repository
> > git clone https://github.com/virbahu/supply-chain-ai-agents.git
> > cd supply-chain-ai-agents
> >
> > # Create virtual environment
> > python -m venv .venv
> > source .venv/bin/activate
> >
> > # Install dependencies
> > pip install -r requirements.txt
> >
> > # Configure environment
> > cp .env.example .env
> > # Add your API keys to .env
> > ```
> >
> > ### Quick Start
> >
> > ```python
> > from agents.procurement_crew import ProcurementCrew
> >
> > requirement = {
> >     "category": "Electronic Components - PCBs",
> >     "annual_volume_usd": 2_500_000,
> >     "target_unit_price": 45.0,
> >     "quality_tier": "automotive_grade",
> >     "max_scope3_intensity": 12.5,
> >     "preferred_regions": ["EU", "APAC"],
> >     "lead_time_days": 45
> > }
> >
> > crew = ProcurementCrew(model="gpt-4o", verbose=True, memory=True)
> > result = crew.kickoff(inputs=requirement)
> > print(result.recommendations)
> > ```
> >
> > ### Sample Agent Output
> >
> > ```
> > [ORCHESTRATOR] Task: PCBs, $2.5M annual, max 12.5 kgCO2e/unit
> > [SUPPLIER_INTEL] 23 qualified suppliers found → 15 pass ESG + financial screen
> > [CARBON_ANALYST] Range: 8.2–19.7 kgCO2e/unit → 6 meet threshold
> > [CARBON_ANALYST] Best: Supplier_DE_042 (8.2 kgCO2e, -34% vs avg)
> > [MARKET_RESEARCH] PCB copper index +7.2% QoQ — forward contracts recommended
> > [RISK_AGENT] Taiwan concentration: HIGH → 60% EU / 40% APAC split recommended
> >
> > TOP RECOMMENDATIONS:
> >   1. Supplier_DE_042  | Score: 94/100 | $43.20/unit | 8.2 kgCO2e | LOW risk
> >   2. Supplier_PL_011  | Score: 89/100 | $41.80/unit | 9.1 kgCO2e | LOW risk
> >   3. Supplier_TW_007  | Score: 82/100 | $38.50/unit | 14.3 kgCO2e | MED risk
> > ```
> >
> > ---
> >
> > ## 📦 Dependencies
> >
> > ```toml
> > [tool.poetry.dependencies]
> > python = "^3.10"
> > crewai = "^0.30"
> > langchain = "^0.2"
> > langchain-openai = "^0.1"
> > langchain-anthropic = "^0.1"
> > openai = "^1.30"
> > pydantic = "^2.0"
> > fastapi = "^0.110"
> > pandas = "^2.0"
> > httpx = "^0.27"
> > python-dotenv = "^1.0"
> > streamlit = "^1.35"
> > ```
> >
> > ### Supported LLM Providers
> >
> > | Provider | Models | Use Case |
> > |---|---|---|
> > | OpenAI | GPT-4o, GPT-4 Turbo | Primary reasoning |
> > | Anthropic | Claude 3.5 Sonnet | Complex analysis |
> > | Mistral | Mistral Large | Cost-efficient tasks |
> > | Ollama | Llama 3.1, Mixtral | On-premise deployment |
> >
> > ---


## 🏢 About Quantisage

> **"Where Growth Meets Compliance"**
>
> **Quantisage** is building an AI-powered platform to provide customers with the world's leading technology and sustainable compliance Supply Chain solutions — while promoting the well-being and development of our associates and partners.
>
> Quantisage is focused on delivering **enterprise-grade technology and compliance solutions** to regulated and performance-driven Sustainable Supply Chain industries who care about **ESG and Clean Tech**.
>
> ### Why Choose Quantisage?
>
> Quantisage is built on experience — our consultants average over **20 years of hands-on expertise** across mission-critical functions. We act as a true extension of your team, committed to helping you extract the maximum value from your software investments.
>
> With deep-domain knowledge in **Healthcare, Life Sciences, Financial Services, Manufacturing, Energy, Private Equity, Robotics, Semiconductor, Chemicals, Food & Beverages, and the Public Sector**, we bring insight, agility, and execution discipline to every engagement.
>
> - ✅ AI-powered Supply Chain Solutions — guaranteed **15–30% operational efficiency gains** in 12–16 weeks
> - - ✅ AI-powered Compliance Solutions for Manufacturing & Supply Chain industries
>   - - ✅ **Award-winning** consulting company — even competitors and Big 4's use our expertise
>     - - ✅ Serving commercial, schools, and government markets throughout the United States
>      
>       - **Empower your teams. Maximize ROI.**
>      
>       - 📧 **[info@quantisage.com](mailto:info@quantisage.com)** | 🌐 [quantisage.com](https://quantisage.com)
>      
>       - ---
>
> ## 👤 Author
>
> <img src="https://avatars.githubusercontent.com/u/virbahu" width="80" align="left" style="margin-right:15px; border-radius:50%"/>

**Virbahu (Vir) Jain** — Founder & CEO, [Quantisage](https://quantisage.com)

*My Name is Vir — I architect supply chain revolutions, compliance breakthroughs, and ERP evolutions for global titans ($300M–$100B+).*

<br clear="left"/>

| | |
|---|---|
| 🎓 **Education** | MBA, Kellogg School of Management, Northwestern University |
| 🏢 **Previous Roles** | ex-Accenture, GE, IBM, Oracle, Hitachi Consulting |
| 🏭 **Experience** | 25+ years IT in key management, technology & consulting positions |
| 🌍 **Industries** | Manufacturing, Logistics, Private Equity, Financial Services, Media, Telecom, Healthcare, Life Sciences, Public Sector |
| 🔬 **Focus** | SaaS, IT Strategy, Compliance, Digital Transformation |
| 🤝 **Advisor** | Technology assessments, digital roadmaps, software selection, business process & system design |

### About Vir

Vir is a dynamic Business Transformation Leader with over **20 years of global experience** in Supply Chain Management, Growth, and Technology Strategy. He has led large-scale digital transformations and automation initiatives for organizations with revenues ranging from **$300 million to over $100 billion** across the U.S. and international markets.

At Quantisage, Vir pioneers AI solutions that turn operational chaos into competitive advantage — delivering **40–60% efficiency gains** and **85%+ decision accuracy** for clients worldwide. His expertise spans **AI-powered applications, IoT, blockchain, and Cloud platforms**, making him a trusted advisor in technology-led innovation.

As an entrepreneur and investor, Vir is passionate about pioneering disruptive solutions. He blends strong analytical thinking with hands-on leadership to align diverse teams and deliver measurable outcomes. He has shaped multiple innovative ideas into commercial digital products and launched/scaled multiple customer-centric businesses — with a **digital-first mindset** to transform business models and deliver exceptional value.

📧 **[vir@quantisage.com](mailto:vir@quantisage.com)**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?logo=linkedin)](https://linkedin.com/in/virbahu)
[![GitHub](https://img.shields.io/badge/GitHub-virbahu-181717?logo=github)](https://github.com/virbahu)
[![Google Scholar](https://img.shields.io/badge/Google%20Scholar-Publications-4285F4?logo=googlescholar&logoColor=white)](https://scholar.google.com/citations?user=4SN8o-QAAAAJ&hl=en)
[![Quantisage](https://img.shields.io/badge/Company-Quantisage-00C853)](https://quantisage.com)

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.

---

<div align="center">

[![Quantisage](https://img.shields.io/badge/Quantisage-Open%20Source%20Initiative-00C853?style=for-the-badge)](https://quantisage.com)
[![Supply Chain](https://img.shields.io/badge/AI-Supply%20Chain-blue?style=for-the-badge)](#)
[![Climate](https://img.shields.io/badge/Climate-Tech-green?style=for-the-badge)](#)

*Part of the Quantisage Open Source Initiative | AI × Supply Chain × Climate*

</div>
