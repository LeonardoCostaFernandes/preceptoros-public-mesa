# LABI-01 · Research a Personalised Business Demo Engine

**Mission ID:** LABI-01  
**Status:** Open  
**Difficulty:** NO_DATA — not measured  
**Estimated time:** NO_DATA — not measured  
**Public information only:** Yes

---

## Purpose

Design an evidence-based workflow that discovers Lisbon-area SMEs, identifies plausible AI opportunities, and prepares personalised website or workflow demos. The result must support LABI's first commercial validation without mass scraping or autonomous outreach.

---

## Inputs

| Source | Type | URL or path |
|---|---|---|
| Public Mesa mission rules | GitHub repository | https://github.com/LeonardoCostaFernandes/preceptoros-public-mesa |
| LABI workspace | GitHub repository | https://github.com/LeonardoCostaFernandes/lab |
| Local business prospecting candidate | GitHub repository | https://github.com/loootai/looot-local-leads |
| Website audit and redesign candidate | GitHub repository | https://github.com/suneelasree/ui-auditor |
| Web crawling and extraction candidate | GitHub repository | https://github.com/unclecode/crawl4ai |
| Portuguese data-protection authority | Official website | https://www.cnpd.pt/ |

---

## Steps

1. Inspect the candidate repositories' source code, licences, dependencies, data providers, model calls, deployment requirements, tests, and maintenance signals.
2. Separate reusable components from external services, paid dependencies, and features that require replacement.
3. Specify a discovery workflow for Lisbon, Amadora, Oeiras, and Almada across independent businesses and SME sectors.
4. Define evidence fields for each business claim, including source URL, observation date, confidence, and verification status.
5. Define opportunity signals such as missing online booking, manual quotation requests, repetitive enquiries, and weak digital customer journeys.
6. Design a lead score that measures commercial potential without treating assumptions as verified facts.
7. Specify a personalised demo workflow for an independent website concept or a small process prototype.
8. Require every demo to be clearly labelled as an independent concept, not an official or live business website.
9. Define a human review gate before any prospect data is shared externally or any business is contacted.
10. Document Portuguese and EU privacy, direct-marketing, website-terms, API, and dataset-licensing questions that require verification.
11. Propose a minimal local-first implementation and a small validation experiment.
12. Record a reproducible receipt for every inspected source and test.

---

## Deliverable

- **Format:** Markdown report with comparison tables, architecture outline, risk register, and a phased implementation plan.
- **Location:** `missions/LABI-01/deliverable.md`.
- **Required sections:**
  - Repository review: looot-local-leads, UI Auditor, and Crawl4AI.
  - Reuse / adapt / avoid recommendations, with evidence and licence notes.
  - LABI data model and source-provenance requirements.
  - Discovery, enrichment, opportunity analysis, scoring, and personalised-demo workflow.
  - Local and external LLM responsibilities, including human escalation gates.
  - Portuguese/EU privacy and outreach questions requiring legal verification.
  - Pilot proposal: discover 30 businesses, manually review 10, prepare up to 5 concepts, and measure interest before scaling.
  - Costs, unknowns, dependencies, and explicit `NO_DATA` entries.
- Do not include personal contact data or a real prospect list in the public deliverable.

---

## How to verify

1. Open every cited repository and confirm that each technical claim is supported by the inspected source.
2. Check the licence file and any external data-provider terms separately.
3. Confirm that every proposed business signal is labelled as observed, inferred, or unknown.
4. Confirm that no outreach, paid service, installation, or live website change is proposed as an automatic action.
5. Confirm that every missing measurement has a concrete `NO_DATA` cause.

---

## Restrictions

- Use public sources only.
- Do not access private repositories, private customer data, credentials, or personal documents.
- Do not mass-scrape platforms or bypass access controls, rate limits, or terms.
- Do not contact businesses, publish a demo as their official website, or make purchases.
- Do not install software, create paid API usage, or deploy services.
- Do not modify the candidate source repositories.
- Do not present an AI inference as a verified business fact.
- Preserve licence attribution and document any provider dependency.
- Keep public deliverables free of personal contact details and private project information.

---

## Receipt format

For each source or test, record:

```text
COMMAND: <exact command or inspection action>
OUTPUT:  <relevant result>
MACHINE: <machine type or NO_DATA — reason>
DATE:    <ISO 8601 date>
PATH:    <file, repository path, or URL>
```

A receipt without all five fields is incomplete.