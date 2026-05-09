# Handle Reliability Analysis

This document provides the full handle reliability analysis 
referenced in Section 3 (Pointer Extraction and Contextual 
Filtering) of the paper.

## Motivation

Telegram handles (`@username`) can refer to both communities 
(channels or groups) and individual user accounts. Since user 
accounts cannot serve as expansion nodes in the TeleHUNT pipeline, 
we conducted a manual verification study to assess the reliability 
of handles as expansion targets before deciding whether to include 
them and under what conditions.

## Method

We manually verified all unique handles extracted from:
- 17 channel-based Dark Web seed communities
- 9 group-based Dark Web seed communities

A handle was considered **valid** if it resolved to an existing 
Telegram entity via the API. Valid handles were further classified 
as resolving to either:
- A **community** (channel or group) — usable as an expansion node
- An **individual user account** — not usable as an expansion node

## Results

| Source | Total Handles | Resolved | Resolution Rate |
|--------|--------------|----------|-----------------|
| Channel-derived | 36 | 27 | 75% |
| Group-derived | 655 | 500 | 76% |

Resolution rates were similar across origins. However, the 
proportion resolving to **individual user accounts** differed 
substantially:

- **Channel-derived handles**: the majority resolved to 
communities, making them viable expansion targets.
- **Group-derived handles**: a large fraction resolved to 
individual user accounts rather than communities. Because user 
accounts cannot serve as expansion nodes, including group-derived 
handles would introduce substantial noise into the pipeline with 
minimal discovery benefit.

## Design Decision

Based on this analysis, handles originating from **groups** were 
excluded from seed construction and pointer extraction in TeleHUNT. 
Handles originating from **channels** were retained as a valid 
pointer type (H in the configuration notation).

This decision reduces noise in the expansion process while 
preserving the discovery potential of channel-based handle 
references, which more reliably point to other communities.

## Limitations

This analysis was conducted on Dark Web seed communities only, 
as these were available at the time of the preliminary study. 
It is possible that open-web communities exhibit different 
handle-to-user ratios, though the operational decision to exclude 
group handles is conservative and errs toward precision.
