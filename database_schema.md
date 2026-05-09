# Database Schema and Logging Design

This document describes the SQLite database used for logging all 
TeleHUNT runs, referenced in Section 3 (Execution and Logging) 
of the paper.

## Overview

All experimental runs are logged in a single SQLite database. 
The schema is designed to support full reproducibility of all 
metrics reported in the paper: yield, precision, noise, and 
rediscovery rate.

## Tables

### `Iteration`
Records each expansion iteration for a given run.

| Column | Type | Description |
|--------|------|-------------|
| `run_iteration` | string | Iteration identifier |
| `run_id` | string | Unique run identifier |
| `seed` | string | Seed community for this iteration |
| `snowballing_strategy` | string | Configuration string (e.g. O-L-C-N) |

### `Seed`
Records the seed communities used to initiate each run.

| Column | Type | Description |
|--------|------|-------------|
| `community_element` | string | Seed community identifier |

### `ScrapedCommunities`
Records all communities scraped during a run.

| Column | Type | Description |
|--------|------|-------------|
| `community_id` | integer | Unique community identifier |
| `has_scraped` | — | Relation to iteration |
| `community_id_target` | string | Telegram community ID |
| `community_name` | string | Community name at scrape time |

### `MessageClassification`
Stores per-message classification outputs.

| Column | Type | Description |
|--------|------|-------------|
| `community_id` | integer | FK to ScrapedCommunities |
| `message` | string | Raw message text |
| `predicted_label` | string | Binary or segment label |
| `confidence` | float | Model confidence score |

### `Context`
Stores context windows constructed for each pointer.

| Column | Type | Description |
|--------|------|-------------|
| `community_id` | integer | Community the pointer was found in |
| `message` | string | Pointer message |
| `advertised_element` | string | The extracted pointer |
| `context_classification` | string | Majority label of context window |
| `context_id` | string | Unique context identifier |

### `CommunityFromAdvertisement`
Records communities discovered via pointer resolution.

| Column | Type | Description |
|--------|------|-------------|
| `advertisement` | string | The pointer that led here |
| `type` | string | Handle, link, or forward |

### `ClassifiedCommunities`
Stores community-level classification outputs.

| Column | Type | Description |
|--------|------|-------------|
| `community_id` | integer | FK to ScrapedCommunities |
| `market_segment` | string | Dominant segment label |
| `average_confidence` | float | Avg. model confidence |

### `ReEncounter`
Records rediscovery events.

| Column | Type | Description |
|--------|------|-------------|
| `community_id` | integer | Rediscovered community |
| `encounter_date` | date | Date of rediscovery |

### `PrivateForwards`
Records forward-type pointers from private communities.

| Column | Type | Description |
|--------|------|-------------|
| `community_hash` | integer | Hashed community identifier |
| `run_iteration` | string | Iteration in which found |
| `community_name` | string | Name at discovery time |

## Metric Reproducibility

The logging design maps directly to the metrics in Table 2 of 
the paper:

- **Yield** ($V/a$): computed from `ClassifiedCommunities` 
(valuable flag) joined with pointer counts in `Context`.
- **Noise** ($f/a$): computed from failed pointer resolutions 
logged in `CommunityFromAdvertisement`.
- **Rediscovery** ($\rho$): computed from `ReEncounter` joined 
with `ScrapedCommunities`.
- **Precision** ($V/n$): computed from `ClassifiedCommunities` 
joined with `ScrapedCommunities` new-community flags.
