# SA SME AI Inaction Scout

Building AI course project

## Summary

An AI system that scans publicly available information about South African SMEs (especially plumbers, electricians and solar installers) to estimate the financial cost of delayed AI and automation adoption, then ranks the most promising outreach opportunities. Building AI course project.

## Background

South African small and medium enterprises in the trades (plumbing, electrical, solar, HVAC) routinely lose tens to hundreds of thousands of rand per year through missed calls, slow quoting, no-shows, inefficient scheduling and manual admin. Many owners know they “should do something with AI” but have no clear picture of the real cost of waiting.

This problem is extremely common: there are tens of thousands of registered trade businesses across KwaZulu-Natal and the Western Cape alone. The cost of inaction is rarely quantified in local currency and in terms the owner cares about (lost jobs this month, overtime, admin hours).

**Personal motivation**  
As the founder of Agentcy (agentcy.co.za), an AI agency focused on helping SA SMEs adopt practical automation, I see the same pattern every week: capable business owners who are drowning in admin while competitors who automate pull ahead. I want a lightweight tool that turns public signals into a clear, rand-denominated “cost of delay” number so conversations start with value instead of features.

This topic matters because the gap between AI-aware and AI-blind SMEs is widening quickly. Helping even a fraction of local trades measure and act on that gap creates real economic impact in communities I care about.

## How is it used?

1. A user (Agentcy team member or partner) supplies a list of business names, websites or Google Business Profile links for local trades.
2. The system gathers publicly available signals: website content, review volume and rating patterns, service pages, contact methods, social activity, and (where available) job-ad or “we’re hiring” signals that often indicate operational strain.
3. An AI model estimates typical time sinks and revenue leakage for that type of trade business and produces a simple “estimated annual cost of inaction” range in ZAR.
4. Results are ranked so the highest-impact outreach opportunities surface first.
5. The output is used internally for prioritised cold outreach and as a conversation starter with the business owner (“Here’s what similar firms in your area are typically losing by waiting”).

**Users**  
- Primary: Agentcy operators and future partners who do prospecting.  
- Secondary (longer term): the SME owners themselves via a simple public calculator.  

Needs that must be respected: keep everything transparent and non-creepy, use only public data, never claim precision that doesn’t exist, and always frame the number as an estimate based on industry patterns.

## Data sources and AI methods

**Data sources**
- Public business websites and service pages
- Google Business Profile / review text and volume (public)
- Open company registries and industry association directories where available
- Anonymised industry benchmarks for call volume, quote conversion, admin hours, etc. (to be compiled from public reports and interviews)

No private customer data or closed APIs are required for the first version.

**AI techniques**
- Large language models for extracting structured signals from unstructured website and review text (service types offered, hiring signals, pain-point language)
- Simple regression or rule-based estimation models that map extracted signals + industry benchmarks → estimated annual leakage in ZAR
- Ranking / prioritisation logic so the highest expected-value prospects appear first
- Optional future: lightweight classifier to flag businesses that already show signs of basic digital maturity

The first prototype can be a notebook or small Python script that takes a CSV of websites and returns ranked estimates.

## Challenges

This project does **not** solve:
- Actual implementation of AI tools inside the SME (that remains a separate delivery engagement)
- Access to private operational data (call logs, booking systems, financials)
- Perfect accuracy of the cost estimates — they are directional, not audited financials
- Language and literacy barriers that still exist for some owners

**Ethical and practical limitations**
- Must avoid surveillance or non-public data scraping
- Estimates must be clearly labelled as approximations so they are not misused in sales pressure
- Risk of reinforcing existing digital divides if the tool is only ever used by agencies and never offered directly to owners
- Cultural and trust factors in South African B2B outreach cannot be ignored

## What next?

- Build a working prototype that ingests a list of websites and outputs ranked cost-of-inaction estimates
- Validate the estimation model with a small set of real trade businesses who are willing to share rough numbers
- Turn the internal ranking tool into a simple public web calculator (“What’s your AI delay costing you?”)
- Expand coverage beyond KZN and the Garden Route to other provinces
- Package the scoring logic so other SA agencies or industry associations can use it under a clear licence

Skills and help needed: better local industry benchmarks, a clean public data pipeline, and partnerships with trade associations or training bodies who already have the trust of owners.

## Acknowledgments

- Building AI course by Reaktor Innovations and the University of Helsinki — for the structure and the push to turn an idea into a public project
- The many South African trade business owners who have shared their operational pain points in conversations
- Open-source LLM tooling and the broader AI community for making lightweight text-analysis prototypes accessible

This is an original idea developed for the Building AI course final project. No third-party code or proprietary data has been included in this repository yet.
