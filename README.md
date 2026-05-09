# TeleHUNT: Supplementary Materials

This repository contains supplementary materials for the paper  
**"TeleHUNT: A Framework and Tool for Efficient Cybercriminal 
Community Discovery on Telegram"**, submitted for anonymous review.

An anonymized sample of the collected dataset is included for 
review purposes. The full dataset will be released upon publication.

## Contents

| Folder | File | Description |
|--------|------|-------------|
| `pipeline/` | `handle_analysis.md` | Full handle reliability analysis justifying exclusion of group-derived handles |
| `pipeline/` | `database_schema.md` | SQLite database schema and ER diagram description |
| `supplementary/` | `additional_details.md` | Additional methodological details and design justifications |
| `data/` | `sample_dataset.md` | Description of anonymized dataset sample and access instructions |

## Quick Reference

Items explicitly referenced in the paper as available in this 
repository:

- **Handle reliability analysis** (referenced in Section 3, 
Pointer Extraction and Contextual Filtering)
- **Database schema** (referenced in Section 3, Execution and 
Logging)
- **Supplementary design details** (referenced in Section 3)
- **Anonymized dataset sample** (referenced in the paper footnote)

## Reproducibility

All configurations, threshold values, and pipeline parameters are 
documented in Appendix A of the paper (Table 8). The pipeline 
iterates as follows: extract pointers → apply contextual filtering 
→ remove duplicates → scrape new communities → repeat for up to 
three expansion iterations. Full reproduction requires access to 
the Telegram API with valid credentials.
