<p align="center">
  <img src="./assets/readme/hero.svg" width="100%" alt="Moataz Saadeldin, Procurement Engineer and AI tool builder. 14+ years in procurement and project finance, from natural gas to data centers. Career: Procurement Lead at GASCO 2011–2017, Project Finance Manager at GASCO 2018–2025, Procurement Engineer in data center construction since 2026, M.S. Artificial Intelligence at the University of Maryland.">
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/moataz-saadeldin-788485166"><img src="https://img.shields.io/badge/LinkedIn-Moataz_Saadeldin-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://moatazai.com"><img src="https://img.shields.io/badge/Portfolio-moatazai.com-0B1220?style=for-the-badge&logo=googlechrome&logoColor=F5A524" alt="Portfolio website"></a>
  <a href="https://aiops.moatazai.com"><img src="https://img.shields.io/badge/Live_demo-AI_Ops_Agent-2DD4BF?style=for-the-badge&logo=rocket&logoColor=0B1220" alt="Live demo of the AI Operations Agent"></a>
</p>

I buy electrical materials and equipment for a hyperscale data center project. Before that I spent 14 years at GASCO, Egypt's natural gas company: 7 years running procurement, then 7 years in project finance.

When a step in my job was slow or error-prone, I built a tool for it. I built five of them alongside my regular work and shared them with my team. I'm also finishing an M.S. in Artificial Intelligence at the University of Maryland with a 3.91 GPA, while working full-time.

<p align="center">
  <img src="./assets/readme/stats.svg" width="100%" alt="14+ years in procurement and project finance. 5 tools built for my team alongside my day job. 3 open-source AI projects with measured results. 3.91 GPA in the M.S. AI at UMD while working full-time.">
</p>

<br>

<p align="center">
  <img src="./assets/readme/section-work.svg" width="100%" alt="LN 01: Built at work">
</p>

Every tool below started as a real problem on my desk. The code stays private because it runs on company data, but here is what each one does and why I built it.

<p align="center">
  <img src="./assets/readme/workflow.svg" width="100%" alt="One purchase, five checks, each one a tool I built: 1 check stock with Warehouse Smart Search, 2 check the spec with Approved Manufacturer Finder, 3 find past prices with Procurement Intelligence Hub, 4 track price changes with Cost KPI, 5 see all spend with Control Tower.">
</p>

<details>
<summary><b>1 · Warehouse Smart Search</b>: stop buying what we already have</summary>
<br>

**Problem:** Before ordering, buyers need to know if the item is already in the warehouse. The ERP's search needs the exact wording, which makes it easy to miss stock on hand and buy a duplicate.

**What I built:** An offline search app (Python, Streamlit, fuzzy and TF-IDF matching) over the full warehouse item list. It understands abbreviations, part numbers, spelling mistakes and everyday wording: "zip ties" finds "cable ties". I packaged it as a Windows app so anyone can run it.

**Result:** The team now reaches for it before the ERP's search. Backed by an automated test suite.

</details>

<details>
<summary><b>2 · Approved Manufacturer Finder</b>: pull approved manufacturers out of spec PDFs, privately</summary>
<br>

**Problem:** Construction specs list which manufacturers are approved for each product, buried across hundreds of pages. Buying from the wrong one gets the material rejected.

**What I built:** A local Python tool that reads spec PDFs and puts every approved manufacturer and restriction into Excel. A rule-based parser handles most of the text. Only unclear passages go to a local open-weight LLM (Qwen via Ollama). Nothing leaves the machine.

**Built for trust:** The LLM must answer in a fixed format, and any name not found word for word in the spec is thrown out. Unsure rows are flagged for human review with the page number. Rejected manufacturers are marked "Not Approved", never approved. A companion script maps purchased items to spec product groups. The test suite runs entirely on invented data.

</details>

<details>
<summary><b>3 · Procurement Intelligence Hub</b>: "have we bought this before, from whom, at what price?"</summary>
<br>

**Problem:** To find a past price, buyers had to open purchase orders in the ERP one at a time.

**What I built:** One offline HTML file that opens in any browser, with no install, no server and no login inside. Python scripts pull purchase history from the ERP API (read-only) and pack it into the page with one click. Three tabs:
- **Material & Vendor Locator:** who we bought it from, when, and at what price, with a ready-to-paste summary for Teams or email.
- **Price History:** price over time and vendor comparison. It never mixes units.
- **Cost Code Finder:** recommends the right cost code from the newest matching order.

Search understands trade abbreviations, misspellings, part numbers and specs (wire size, thread, volts, amps). Each result shows why it matched. Automated checks back it, including browser tests and deliberately messy inputs.

</details>

<details>
<summary><b>4 · Cost KPI dashboard</b>: catch price increases before they add up</summary>
<br>

**Problem:** Each week's purchases came in a separate spreadsheet, so checking whether we were paying more than before meant tracking prices by hand.

**What I built:** A Power BI dashboard. Power Query reads every weekly sheet from a folder, removes duplicates across weeks, and compares each line against our *entire* purchasing history, not just last week. It flags price increases, items with no price history, and rush orders.

**Result:** No more manual price tracking. Another site can use it by changing one folder path, and that reuse has already happened.

</details>

<details>
<summary><b>5 · Procurement Control Tower</b>: one view of spend across every site</summary>
<br>

**Problem:** Purchase orders, requisitions and vendors for every site had to be pulled from the ERP report by report.

**What I built:** A Power BI report connected to the ERP REST API (paged API calls in Power Query). A star-schema model with DAX measures shows POs sent this week, month-to-date spend, top vendors, spend by cost code, PO trend, and a site map. One refresh updates everything. I validated vendor spend against the ERP and added checks for duplicate and missing POs.

</details>

<br>

<p align="center">
  <img src="./assets/readme/section-career.svg" width="100%" alt="LN 02: Career, 2011 to today">
</p>

**Procurement Engineer** · *May 2026 – present* · data center construction, Virginia
- Buy electrical materials and equipment for a hyperscale data center build: RFQs, quote evaluation (price, lead time, technical compliance), POs, change orders, delivery follow-up and returns.
- Work with site, engineering and vendors on shortages, substitutions and delivery risks. Reconcile vendor invoices against what was actually delivered.
- Built the five tools above on my own initiative, tested and documented them, and shared them with the team.

**Project Finance & Investments Manager · GASCO** · *2018 – 2025* · Egypt
- Built NPV/IRR models for go/no-go decisions on pipeline and compression-station investments.
- Built the transport-tariff model that showed EGP 552M in losses (2015–16) and set a fair fee about 4× the 2016 average. Management approved it.

**Procurement Lead · GASCO** · *2011 – 2017* · Egypt
- Ran the international tender for a SCADA control system: 2 control centers, a ~7,000 km gas grid, 8 bidders. Negotiated the award down to $5.0M, saving about $150K.
- Handled 50+ purchase orders at a time for energy-infrastructure packages: RFQs, RFPs, formal tenders, contracts. Managed 2 team members.

**Education & credentials:** M.S. Artificial Intelligence, University of Maryland (GPA 3.91, Dec 2026) · MBA, Arab Academy for Science & Technology · B.S. Information Engineering & Technology, German University in Cairo · PMP · AWS Certified Machine Learning – Specialty · EIT (Maryland) · McKinsey Forward Program

<br>

<p align="center">
  <img src="./assets/readme/section-projects.svg" width="100%" alt="LN 03: Open-source AI projects">
</p>

| Project | What it does | Proof |
|---|---|---|
| **[AI Operations Agent](https://github.com/moatazsaad/ai-operations-automation-agent)** | Ask procurement questions in plain English (supplier spend, late POs, low stock) and get answers from PostgreSQL. Slack bot and web app. Reports run only after a person approves. | [Live demo](https://aiops.moatazai.com) · FastAPI · AWS · approval gate |
| **[Legal AI Assistant](https://github.com/moatazsaad/legal-ai-assistant)** | Answers questions about contract clauses using retrieval (RAG). | Recall@3 **0.95**, MRR@5 **0.925** · Docker · AWS EC2 + GKE |
| **[Weather Text Transformer](https://github.com/moatazsaad/weather-text-transformer)** | Keras Transformer encoder-decoder that writes the next-day forecast from 24 hours of weather data. | Beats naive baselines on cloud category (48% vs 44%) · honest about where it doesn't |
| **[TerpLoad](https://github.com/moatazsaad/msml641-project)** | Team project (3 people). I owned product: user research, data requirements, test plan. | Audited AI-generated labels, fixed **493**, retrained DistilBERT |
| **[Market Intelligence AI](https://github.com/moatazsaad/autonomous-market-competitive-intelligence-ai-system)** | Multi-agent system (CrewAI) that researches a market and its competitors and writes the report. | RAG + SQL memory |
| **[NYC 311 Rodent Analysis](https://github.com/moatazsaad/nyc-311-rodent-analysis)** | Team analysis and prediction of NYC rodent complaints, 2021–2025, from NYC Open Data. | Python · pandas · scikit-learn |

<br>

<p align="center">
  <img src="./assets/readme/section-toolbox.svg" width="100%" alt="LN 04: Toolbox">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white" alt="SQL">
  <img src="https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logo=powerbi&logoColor=black" alt="Power BI">
  <img src="https://img.shields.io/badge/DAX_·_Power_Query-0B1220?style=flat-square" alt="DAX and Power Query">
  <img src="https://img.shields.io/badge/Excel-217346?style=flat-square&logo=microsoftexcel&logoColor=white" alt="Excel">
  <img src="https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white" alt="pandas">
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" alt="scikit-learn">
  <img src="https://img.shields.io/badge/TensorFlow_·_Keras-FF6F00?style=flat-square&logo=tensorflow&logoColor=white" alt="TensorFlow and Keras">
  <br>
  <img src="https://img.shields.io/badge/LLMs_·_RAG_·_Agents-2DD4BF?style=flat-square&logoColor=0B1220" alt="LLMs, RAG and agents">
  <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white" alt="LangChain">
  <img src="https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white" alt="Ollama">
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" alt="Streamlit">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" alt="AWS">
  <img src="https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=anthropic&logoColor=white" alt="Claude Code">
</p>
