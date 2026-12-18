# LLM-based SMS spam and smishing detection: supporting evidence

**Author:** Samun Singh Bista  
**Review:** Large language models for SMS spam and smishing detection: A critical review of evaluation evidence  
**Evidence snapshot:** 18 December 2026

This repository supplies the detailed study comparisons and audit records referenced by the accompanying literature review. It contains 53 primary research sources: 28 SMS/LLM pipelines, 18 comparators/foundations, one human-outcome study and six related-channel sources. Seven inspected versions are preprints. These are not 53 independent LLM SMS experiments. The main manuscript contains the research questions, methodology, taxonomy, numerical comparisons and conclusions.

## Start here

- [Supplementary evidence, PDF](M609_Supplementary_Evidence.pdf): detailed study tables, dataset provenance, appraisal reasons, exact search strategies and coverage limits.
- [Supplementary evidence, readable Markdown](M609_Supplementary_Evidence.md): the same supporting text in browser-readable form.
- [Complete study extraction](M609_Complete_Study_Extraction.csv): 53 rows, with source locations, configurations, metrics, resource/replication evidence and four appraisal domains.
- [Bias-linked comparison sensitivity](M609_Bias_Linked_Sensitivity.csv): connects the numerical comparisons to study-level appraisal.

- [Full reference list](M609_References.md): bibliography matching the accompanying manuscript.
- [Final verification ledger](M609_Final_Verification.csv): ten retrieval, bibliographic and protocol checks on 18 December 2026.

## Search and verification records

| File | Purpose |
|---|---|
| M609_Web_of_Science_Screening.csv | Manual reconciliation of 51 native record identities |
| M609_ACM_Search_Screening.csv | Narrow ACM search decisions; broad search is not exhaustively screened |
| M609_IEEE_Broad_Search_Screening.csv | Screening decisions for all 60 broad IEEE records |
| M609_IEEE_Search_Probe.csv | Earlier query/interface checks |
| M609_IEEE_Native_Export.ris | Initial 11-record citation metadata |
| M609_IEEE_Broad_Native_Export.ris | Broad 60-record citation metadata |
| M609_Captured_Native_Identity_Ledger.csv | Reconciliation of overlapping captured native sets |
| M609_Verification_Changes.csv | Recorded primary-source extraction corrections |
| M609_Metric_Availability_Audit.csv | Source-level outcome availability underlying the summary figure |
| M609_Reference_Metadata_Audit.csv | Separate bibliographic metadata audit and retrieval limits |

## Interpretation and limitations

The review is targeted and access-dependent. Scopus document searching was not completed through the tested account. The broad ACM query returned 2,067 matches and was not exhaustively screened. Five potentially relevant Web of Science full reports remain unavailable or unappraised. There was one AI-assisted screening/extraction workflow, not two independent reviewers; no Cohen's kappa was calculated. Missing fields mean not established in the extraction, not proof of omission in the original article. Experiments were not independently reproduced. Full details are in the supplementary evidence.

Eighteen performance contrasts come from thirteen records, with a separate label-definition contrast. Repeated contrasts within one paper are dependent. Accuracy, F1, balanced accuracy and model agreement are not interchangeable. Dataset lineage is traced; message-level overlap has not been computed. The records support conditional interpretation rather than a universal model ranking.

## Files and rights

This repository contains review records and bibliographic metadata, not copies of third-party research papers, private messages, class recordings, assessment instructions or professor feedback. Publisher abstracts are omitted from the public CSV/RIS copies; original citation-and-abstract exports are retained separately in the review working records. Titles, authors and source links identify the underlying works; rights in those works remain with their respective owners. No blanket licence for third-party content is asserted.

Search and inspection dates are recorded in the review records.
