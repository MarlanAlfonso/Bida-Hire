# A Hybrid Deep Learning Framework for Explainable Applicant Competitiveness Ranking

> Sentence-BERT–Based Cross-Attention Alignment + FT-Transformer, applied to ICT job descriptions and applicant profiles.

## About the Project

Job applicants routinely submit applications and hear nothing back — no confirmation their profile was reviewed, no explanation for a rejection, and no sense of how they compared to other candidates. At the same time, hiring pipelines have become increasingly automated, making the process feel even more like a black box.

This thesis designs, trains, and evaluates a hybrid deep learning framework that:

- Estimates an ICT job applicant's **competitiveness ranking** relative to other applicants for a specific job posting.
- Explains that ranking in **plain language**, combining SHAP feature attributions with cross-attention phrase weights.
- Jointly models unstructured text (via a trained Sentence-BERT–based cross-attention alignment layer) and structured profile/posting data (via an FT-Transformer).

The dataset is scoped to **six ICT job classifications** under the Philippine Standard Occupational Classification (PSOC):

1. Software & Applications Development
2. Web & Multimedia Development
3. Testing & Quality Assurance
4. Database Development & Administration
5. Networks & Systems Administration
6. Help Desk & IT Support

Job postings are collected from JobStreet PH, Indeed PH, Kalibrr, and Mynimo. Applicant profiles are primarily synthetic (generated at varying skill-overlap levels), supplemented by a small real-user sample. Skills across both sides are standardized against the ESCO taxonomy via a fine-tuned NER model.

## Members

| Name | Role |
| ---- | ---- |
| Marlan R. Alfonso | Researcher |
| Janice V. Hernandez | Researcher |

## Current Phase

**Phase A — Data Collection** *(in progress)*

This phase covers:
- Finalizing job posting and applicant profile schemas
- Setting up scraping environments (Apify, Scrapy, BeautifulSoup)
- Test-scraping and full-scale scraping across all four sources
- Defining and running the synthetic profile generation pipeline (90% / 50% / 20% skill-overlap tiers)
- Tracking collection volume per PSOC category
- QA review and freezing/versioning the final raw job posting and synthetic profile datasets
- Sign-off consultation with the thesis adviser

See the project board for the full task breakdown, assignees, and timelines.

## Project Status

🟡 **Backlog / In Progress** — Phase A tasks are being worked through per the project board. Later phases (NER training, feature preparation, weak-label generation, joint cross-attention + FT-Transformer training, baseline comparison, and explanation generation) will be documented here as the project progresses.

---

*This README is a temporary placeholder and will be expanded with setup instructions, repository structure, and usage details as the project develops.*