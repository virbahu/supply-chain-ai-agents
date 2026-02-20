# 🤖 supply-chain-ai-agents

[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)
[![CrewAI](https://img.shields.io/badge/CrewAI-latest-red.svg)](https://crewai.com/)
[![LangChain](https://img.shields.io/badge/LangChain-0.2+-green.svg)](https://langchain.com/)
[![OpenAI](https://img.shields.io/badge/OpenAI-GPT--4o-black.svg)](https://openai.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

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
> ║  SPECIALIST AGENTS:      │    │    │    │                          ║
> ║  ┌───────────────┐  ┌────▼──┐ │ ┌──▼──┐ │ ┌──────────────────┐  ║
> ║  │ Procurement   │  │Supplier│ │ │Risk │ │ │  Carbon Analyst  │  ║
> ║  │ Agent         │  │Intel.  │ │ │Agent│ │ │  Agent (Scope 3) │  ║
> ║  │ • RFQ gen     │  │• ESG   │ │ │• SC │ │ │  • EF matching   │  ║
> ║  │ • Negotiation │  │• Tier  │ │ │• Geo│ │ │  • Reduction     │  ║
> ║  │ • Bid scoring │  │  Score │ │ │• FX │ │ │    pathways      │  ║
> ║  └───────────────┘  └───────┘ │ └─────┘ │ └──────────────────┘  ║
> ║                                │         │                        ║
> ║                      ┌─────────▼─────────▼──┐                    ║
> ║                      │   Market Research    │                     ║
> ║                      │   Agent              │                     ║
> ║                      │   • Commodity prices │                     ║
> ║                      │   • Alt. sourcing    │                     ║
> ║                      └──────────────────────┘                    ║
> ║                                   │                               ║
> ║                      ┌────────────▼───────────┐                  ║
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
> > # Add your API keys to .env:
> > # OPENAI_API_KEY=sk-...
> > # ANTHROPIC_API_KEY=sk-ant-...
> > # SERPER_API_KEY=...
> > ```
> >
> > ### Quick Start
> >
> > ```python
> > from agents.procurement_crew import ProcurementCrew
> > from agents.carbon_analyst import CarbonAnalystAgent
> > from tools.supplier_tools import SupplierIntelligenceTool
> >
> > # Define procurement requirement
> > requirement = {
> >     "category": "Electronic Components - PCBs",
> >     "annual_volume_usd": 2_500_000,
> >     "target_unit_price": 45.0,
> >     "quality_tier": "automotive_grade",
> >     "max_scope3_intensity": 12.5,  # kgCO2e per unit
> >     "preferred_regions": ["EU", "APAC"],
> >     "lead_time_days": 45
> > }
> >
> > # Initialize and run the multi-agent crew
> > crew = ProcurementCrew(
> >     model="gpt-4o",
> >     verbose=True,
> >     memory=True
> > )
> >
> > result = crew.kickoff(inputs=requirement)
> >
> > print(result.recommendations)
> > # Output: Ranked supplier list with cost, carbon, risk scores
> > ```
> >
> > ### Sample Agent Interaction
> >
> > ```
> > [ORCHESTRATOR] Received procurement task: PCBs, $2.5M annual, max 12.5 kgCO2e/unit
> > [ORCHESTRATOR] Delegating to: SupplierIntel, CarbonAnalyst, MarketResearch, Risk
> >
> > [SUPPLIER_INTEL] Identified 23 qualified suppliers matching specs
> > [SUPPLIER_INTEL] ESG screening: 18 pass (5 excluded: poor ESG score)
> > [SUPPLIER_INTEL] Financial health check: 15 pass (3 at-risk financials)
> >
> > [CARBON_ANALYST] Mapped all 15 suppliers to EXIOBASE emission factors
> > [CARBON_ANALYST] Range: 8.2 – 19.7 kgCO2e/unit (6 meet threshold)
> > [CARBON_ANALYST] Top low-carbon option: Supplier_DE_042 (8.2 kgCO2e, -34% vs avg)
> >
> > [MARKET_RESEARCH] PCB copper index +7.2% QoQ — recommend forward contracts
> > [MARKET_RESEARCH] Vietnam emerging as cost-competitive alternative to Taiwan
> >
> > [RISK_AGENT] Taiwan concentration risk: HIGH (geopolitical exposure)
> > [RISK_AGENT] Recommends: 60% EU / 40% APAC split for resilience
> >
> > [ORCHESTRATOR] Synthesizing... Final recommendation: TOP 5 SUPPLIERS
> >    1. Supplier_DE_042  | Score: 94/100 | $43.20/unit | 8.2 kgCO2e | LOW risk
> >    2. Supplier_PL_011  | Score: 89/100 | $41.80/unit | 9.1 kgCO2e | LOW risk
> >    3. Supplier_TW_007  | Score: 82/100 | $38.50/unit | 14.3 kgCO2e | MED risk
> >    ...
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
> >
> > [tool.poetry.dev-dependencies]
> > pytest = "^8.0"
> > pytest-asyncio = "^0.23"
> > black = "^24.0"
> > ruff = "^0.4"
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
> >
> > ## 👤 Author
> >
> > **Virbahu Jain** — Founder & CEO, [Quantisage](https://quantisage.com)
> >
> > > *Building the AI Operating System for Scope 3 emissions management and supply chain decarbonization.*
> > >
> > > | | |
> > > |---|---|
> > > | 🎓 **Education** | MBA, Kellogg School of Management, Northwestern University |
> > > | 🏭 **Experience** | 20+ years across manufacturing, life sciences, energy & public sector |
> > > | 🌍 **Scope** | Supply chain operations on five continents |
> > > | 📝 **Research** | Peer-reviewed publications on AI in sustainable supply chains |
> > > | 🔬 **Patents** | IoT and AI solutions for manufacturing and logistics |
> > >
> > > [![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?logo=linkedin)](https://linkedin.com/in/virbahu)
> > > [![GitHub](https://img.shields.io/badge/GitHub-virbahu-181717?logo=github)](https://github.com/virbahu)
> > >
> > > ---
> > >
> > > ## 📄 License
> > >
> > > MIT License — see [LICENSE](LICENSE) for details.
> > >
> > > ---
> > >
> > > <div align="center">
<sub>Part of the <strong>Quantisage Open Source Initiative</strong> | AI × Supply Chain × Climate</sub>
</div>
