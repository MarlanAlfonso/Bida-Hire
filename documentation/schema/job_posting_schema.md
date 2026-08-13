# Job Posting Data Schema

**Status:** Locked v1.0
**Owner:** Alfonso
**Populated by:** JobStreet (Apify), Indeed (Apify), Kalibrr (Scrapy), Mynimo (BeautifulSoup)

## Fields

| Field | Type | Notes |
|---|---|---|
| scrape_id | string | Generated at scrape time: `{SOURCE_PREFIX}-{8-char hash of source_url}`. Stable across re-scrapes for dedup. |
| job_id | string | Final ID assigned during Phase B cleaning: `{SOURCE_PREFIX}-{PSOC_CODE}-{8-char hash}`. Unique key for deployment. |
| job_title | text | As scraped, unmodified. |
| description_text | text | Raw scraped job description body. Input to NER (Phase C) and SBERT (Phase E). |
| company_name | text | Kept as scraped — not anonymized. Public info published by the employer. |
| psoc_category | categorical (1 of 6) | Assigned during Phase B4 classification. Null until then. |
| location | text/categorical | As scraped. |
| employment_type | categorical | Full-time, contract, internship. |
| work_setup | categorical | Onsite, remote, hybrid. |
| posting_date | date | As listed on source site. |
| source | categorical | JobStreet / Indeed / Kalibrr / Mynimo. |
| source_url | string | Canonical posting URL. Used to compute scrape_id hash. |
| scrape_date | date | Date this record was pulled by the scraper. |
| extracted_skills | list of ESCO skill IDs | **Placeholder only.** Null/empty at scrape time. Populated later by Stage C (NER) → Stage 2 (ESCO standardization). Do not build extraction logic against this field yet. |

## Explicitly excluded

- **salary** — excluded per revised proposal; not a filtering field.

## Decisions log

| Decision | Resolution | Date |
|---|---|---|
| job_id scheme | Deterministic hash of source_url, two-stage (scrape_id → job_id post-classification) | <fill in> |
| company_name anonymization | Not anonymized — public employer data | <fill in> |
| extracted_skills | Reserved as placeholder, populated in a later task | <fill in> |
| salary | Confirmed excluded | <fill in> |
| description_text | Added — required by Phase C/E, missing from original draft | <fill in> |