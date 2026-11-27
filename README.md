# Software Requirements Corpus

A curated, multilingual corpus of software requirements collected from academic software engineering projects, supporting research on AI-assisted Common Weakness Enumeration (CWE) identification and application context.

## Research Question

**To what extent does application context improve the precision of AI-assisted CWE identification, particularly by reducing false positives?**

This research investigates whether information about an application's domain and system type helps AI models identify relevant CWEs from software requirements more accurately.

The objective is to support early identification of potential security weaknesses during requirements engineering, rather than to establish whether vulnerabilities exist in implemented software.

## Dataset Overview

The final consolidated corpus contains:

| Characteristic | Description |
|---|---|
| Requirements | 5,065 |
| Features | 19 |
| Source CSV datasets | 37 |
| Universities | 6 |
| Languages | English, Portuguese, Spanish |
| Representation formats | Natural Language, Structured Natural Language, Formal Specification |

### Participating Universities

- Universidade da Madeira
- Universidad del Norte
- Innopolis University
- EAFIT
- Carnegie Mellon University
- ISMAT

### Requirements Representations

The corpus includes requirements originating from:

- Natural-language requirement statements
- User Stories and their acceptance criteria
- Structured Use Cases
- Formal specifications, including Z and OCL
- Other source documents containing software requirements

The original language of each requirement is preserved wherever possible. Requirements derived from structured or formal representations are expressed as independently understandable statements while retaining their source meaning.

## Repository Contents

| File | Description |
|---|---|
| `master_requirements_37.csv` | Consolidated software requirements corpus |
| `requirements_profiling_report.html` | Automated data profiling report generated using `ydata-profiling` |
| `README.md` | Project overview and dataset documentation |

> **Dataset version note:** The profiling report describes an intermediate corpus of 5,058 records. The final frozen corpus contains 5,065 records. These versions should not be treated as identical.

## Dataset Schema

Each record contains 19 fields.

| Field | Description |
|---|---|
| `req_id` | Unique requirement identifier |
| `requirement_text` | Extracted requirement text |
| `source_req_id` | Identifier in the original source |
| `type` | Requirement classification |
| `source_artifact_type` | Original artifact type |
| `format_type` | Requirement representation format |
| `formal_type` | Invariant, Precondition, Postcondition, or Not Applicable |
| `role` | Associated actor or stakeholder |
| `source_quality_attribute` | Quality attribute identified in the source |
| `primary_quality_attribute` | Primary normalized quality attribute |
| `secondary_quality_attribute` | Secondary quality attribute, when applicable |
| `acceptance_criterion` | Explicit acceptance or verification criterion |
| `language` | Requirement language |
| `path` | Original source-directory reference |
| `source` | Original source filename |
| `year` | Year associated with the source |
| `university` | Source university |
| `country` | Source country |
| `data_quality_notes` | Identified data-quality issues or limitations |

## Data Collection and Preprocessing

The corpus was prepared through a multi-stage process:

1. **Collection:** Gather requirements from heterogeneous academic source documents.
2. **Extraction:** Extract explicit software requirements using AI-assisted processing and source-specific instructions.
3. **Standardization:** Normalize metadata and categorical values while preserving original requirement languages.
4. **Cleaning:** Perform iterative cleaning and correction of identified issues.
5. **Profiling:** Analyze distributions, missing values, repeated texts, and consistency using `ydata-profiling`.
6. **Review:** Examine identified quality issues and retain traceability to the original source documents.

Repeated requirement texts were not automatically removed because identical wording can originate from independent academic submissions.

## Data Quality and Profiling

The automated profiling report is available here:

[View Requirements Profiling Report](requirements_profiling_report.html)

At the profiled stage, the dataset contained:

- **5,058** requirement records
- **4,219** distinct requirement texts
- **839** repeated-text occurrences beyond the first occurrence of each distinct text

These figures refer to the profiled version, not the final frozen corpus.

## Research Workflow

The dataset is intended to support the following research stages:

- Data collection, extraction, and preprocessing — completed
- Stratified sampling — completed
- Application-context preparation
- Selection of relevant CWE categories
- Manual CWE annotation
- AI-assisted CWE identification with and without application context
- Comparative evaluation of precision, recall, F1-score, and false positives

A reproducible stratified sample of 250 requirements has been selected for subsequent experimental work.

**The repository does not currently present completed CWE annotation or AI evaluation results.**

## Reuse and Limitations

This corpus contains requirements originating from academic projects and heterogeneous source materials.

Users should consider that:

- Source documents may differ in structure, completeness, and terminology.
- AI-assisted extraction can introduce omissions or interpretation errors.
- Requirement classifications and source metadata may require additional validation.
- Repeated requirement wording does not necessarily indicate duplicate source submissions.
- Identifying a potentially relevant CWE does not establish the existence of a software vulnerability.

## License

No reuse license has been assigned at this stage. Redistribution and reuse permissions for the underlying academic source material must be confirmed before an open-data license is applied.

## Citation

Citation information will be provided when a citable dataset release is published.
