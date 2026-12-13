![Moataz Saadeldin — Strategic sourcing and applied AI](./assets/readme/hero.svg)

[**Try the AI Operations Agent**](https://aiops.moatazai.com) · [Sourcing tools](#sourcing-tools) · [AI engineering](#ai-engineering) · [LinkedIn](https://www.linkedin.com/in/moataz-saadeldin-788485166/)

I source electrical equipment and materials for hyperscale data center construction. I compare supplier quotes, check technical requirements and work with engineers and vendors to resolve delivery risks. I also build software for the decisions I face as a buyer.

My **14+ years in procurement and project finance** include leading an eight-vendor international tender for a gas network control system at GASCO. I negotiated the price from $5.15 million to $5 million. Later, I built financial models to help leadership evaluate pipeline and compressor station investments.

## AI Operations Agent

> Which suppliers have the worst delays?

[Try this question in the demo](https://aiops.moatazai.com) using synthetic purchasing records. The agent calls a SQL tool to rank suppliers by late orders and show the longest delay for each one. A manager can review a report before approving delivery through Slack.

[**Explore the code and tests**](https://github.com/moatazsaad/ai-operations-automation-agent) · Python · PostgreSQL · MCP · Next.js · AWS

## Sourcing tools

![Five purchasing checks from warehouse stock and specifications to price history, cost changes and spend](./assets/readme/workflow.svg)

I built these tools for my procurement work. The code and purchasing records stay private.

| Buyer’s question | How I answer it |
| --- | --- |
| Do we already have it? | **Warehouse Smart Search** matches part numbers, abbreviations and everyday terms. Searching for “zip ties” also finds “cable ties.” |
| Which manufacturers qualify? | **Approved Manufacturer Finder** extracts names and restrictions from specification PDFs. A local language model reviews ambiguous passages. |
| What did we pay last time? | **Procurement Intelligence Hub** brings past purchase prices by vendor, receipts and cost codes into one offline search. |
| Has the unit price changed? | **Cost KPI Dashboard** combines weekly files in Power Query, removes duplicate entries and flags changes against prior purchases. |
| Where is spending concentrated? | **Procurement Control Tower** connects Power BI to an ERP API and reconciles vendor totals across sites. |

## AI engineering

**[Legal AI Assistant](https://github.com/moatazsaad/legal-ai-assistant)**

Ask a contract question and inspect the supporting clauses. On 20 labeled questions, the retriever found the expected clause type in the top three for 19 questions (Recall@3 of 0.95). This measures retrieval. Generated answers still need separate evaluation.

**[Weather Text Transformer](https://github.com/moatazsaad/weather-text-transformer)**

I built an encoder-decoder Transformer that turns hourly readings into a next-day forecast. Cloud classification reached 48.2% accuracy against a best baseline of 44.2%. The temperature baseline remained stronger.

**Team projects**

I audited training labels and retrained DistilBERT for [TerpLoad](https://github.com/moatazsaad/msml641-project), a course planning tool. I also co-built a [face verification system](https://github.com/moatazsaad/face-verification) with embedding comparisons and threshold calibration.

[More data science projects](https://github.com/moatazsaad/data-science-projects) · [LLM experiments](https://github.com/moatazsaad/llm-engineering-projects)

## Education and credentials

- Graduate studies in artificial intelligence, University of Maryland, College Park · GPA 3.91/4.0
- MBA, Arab Academy for Science & Technology · B.S. in Information Engineering & Technology, German University in Cairo
- PMP · EIT (Maryland) · AWS Certified Machine Learning – Specialty · McKinsey Forward Program
