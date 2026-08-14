# Applicant Profile Data Schema

## APPLICANT

| Field | Type | Notes |
|---|---|---|
| `applicant_id` | `string` / UUID | Unique identifier for the applicant. Primary key. |
| `fullname` | `string` | Applicant's complete name. |
| `headline` | `string` / nullable | Short professional headline or current professional title. |
| `pcoc_category` | `string` / nullable | Optional Philippine Classification of Occupations (PCOC) category/code when available. |
| `location` | `string` / nullable | Applicant's stated location, such as city/province/country. |
| `about` | `text` / nullable | Primary applicant free-text field. Used as the main input for Sentence-BERT and cross-attention. |
| `email` | `string` / nullable | Applicant email address. Primarily for application/contact purposes; should not be used as a ranking feature. |
| `phone` | `string` / nullable | Applicant phone number. Primarily for contact purposes; should not be used as a ranking feature. |
| `created_at` | `datetime` | Timestamp when the applicant profile was created. |
| `updated_at` | `datetime` | Timestamp when the applicant profile was last updated. |


## EXPERIENCE (repeatable, 1-to-many)

| Field | Type | Notes |
|---|---|---|
| `experience_id` | `string` / UUID | Unique identifier for the experience record. Primary key. |
| `applicant_id` | `string` / UUID | References the associated applicant. Foreign key. |
| `job_title` | `string` | Job title or position held by the applicant. |
| `company` | `string` | Company or organization where the applicant worked. |
| `start_date` | `date` / nullable | Date the applicant started the position. |
| `end_date` | `date` / nullable | Date the applicant ended the position. Null when currently employed or unavailable. |
| `is_current` | `boolean` | Indicates whether the applicant currently holds the position. |
| `description` | `text` / nullable | Description of responsibilities, achievements, and work performed. Can be used as additional semantic information during NLP processing. |

## EDUCATION (repeatable, 1-to-many)

| Field | Type | Notes |
|---|---|---|
| `education_id` | `string` / UUID | Unique identifier for the education record. Primary key. |
| `applicant_id` | `string` / UUID | References the associated applicant. Foreign key. |
| `institution` | `string` | Name of the school, college, university, or educational institution. |
| `degree` | `string` | Degree, program, or educational qualification obtained/pursued. |
| `start_date` | `date` / nullable | Date the applicant started the program. |
| `end_date` | `date` / nullable | Date the applicant completed the program. Null when currently enrolled or unavailable. |

## SKILL (repeatable, 1-to-many)

| Field | Type | Notes |
|---|---|---|
| `skill_id` | `string` / UUID | Unique identifier for the applicant-skill record. Primary key. |
| `applicant_id` | `string` / UUID | References the associated applicant. Foreign key. |
| `skill_name` | `string` | Raw skill name/tag associated with the applicant. Preserves the original skill representation. |
| `standardized_skill_id` | `string` / nullable | Identifier for the normalized skill in the standardized skill taxonomy. Remains empty/null until the Stage C/G NER and skill-standardization pipeline exists. |

## CERTIFICATION (repeatable, 1-to-many)

| Field | Type | Notes |
|---|---|---|
| `certification_id` | `string` / UUID | Unique identifier for the certification/license record. Primary key. |
| `applicant_id` | `string` / UUID | References the associated applicant. Foreign key. |
| `certification` | `string` | Name of the certification, license, credential, or professional qualification. |
| `issuing_organization` | `string` | Organization or authority that issued the credential. |
| `date_earned` | `date` / nullable | Date the certification/license was obtained. |

