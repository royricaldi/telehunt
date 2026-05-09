# Additional Methodological Details

This document provides supplementary design justifications and 
methodological details for TeleHUNT, complementing the paper.

## Threshold Selection Justification

The paper notes that threshold values were chosen based on 
empirical distributional properties of the data. This section 
provides additional rationale.

### 70% Valuable-Community Cutoff

Community message distributions were examined prior to setting 
this threshold. Communities in the labeled seed set showed a 
bimodal distribution: communities were either predominantly 
cybercriminal (>80% of messages) or predominantly non-criminal 
(<30%). A 70% cutoff captures the criminal-dominant mode while 
providing a conservative buffer against misclassification noise, 
tolerating up to 30% non-criminal content (e.g., off-topic 
messages, spam) without excluding genuinely criminal communities.

### 50% Contextual Filter

The context window filter was calibrated to balance precision 
and recall in pointer expansion. A stricter threshold (e.g., 
70%) would discard valid pointers shared in mixed-context 
conversations, which are common in cybercriminal communities 
that interleave criminal advertisements with general discussion. 
A looser threshold (e.g., 30%) would admit substantial noise 
from non-criminal communities that occasionally reference 
criminal ones. 50% represents a majority-vote criterion that 
aligns with the community-level labeling logic.

### 30-Day Scraping Window

Telegram communities exhibit high message velocity. A 30-day 
window was selected to capture sufficient recent activity for 
classification while limiting temporal drift — the risk that 
community content changes character between scraping and 
classification. Shorter windows (e.g., 7 days) risk missing 
low-frequency communities; longer windows (e.g., 90 days) 
increase exposure to historical content that no longer reflects 
current community focus.

### 30-Message Dormancy Cutoff

Manual inspection of communities with fewer than 30 messages 
in the scraping window confirmed these were overwhelmingly 
abandoned (no recent activity, pinned messages only, or 
administrative messages from automated bots). This threshold 
excludes inactive communities without discarding newly formed 
ones, which typically exceed 30 messages within days of creation 
due to the high message velocity of active Telegram communities.

## Snowballing Configuration Design

### Why Three Pointer Types?

Telegram communities reference each other in three structurally 
distinct ways:

- **Handles** (`@username`): public references, resolvable via 
the Telegram API, typically used to advertise publicly searchable 
communities.
- **Invite links** (`t.me/+hash`): private references that grant 
direct access to private or unlisted communities, not indexed by 
Telegram search.
- **Forwards**: when a message is forwarded from another channel, 
Telegram preserves the origin channel metadata, providing an 
implicit reference to the source community.

Each type exposes a structurally different portion of the 
ecosystem. Handles reach public communities; invite links reach 
private ones; forwards reveal organic cross-community content 
sharing. Evaluating them separately and in combination allows 
TeleHUNT to characterize which portions of the ecosystem each 
pointer type can access.

### Why Snowball Sampling?

The Telegram cybercrime ecosystem does not have a publicly 
available directory. Snowball sampling — starting from known 
seed communities and expanding through references — is the 
standard approach for hidden population sampling and is 
well-established in the cybercrime measurement 
literature. TeleHUNT operationalizes this by treating 
each extracted and verified pointer as a new seed for the 
subsequent iteration.

### Extra Shot Configuration

The extra shot configuration allows TeleHUNT to also follow 
pointers found in non-cybercriminal communities discovered 
during expansion. The rationale is that cybercriminal 
communities may advertise in adjacent non-criminal spaces. 
In practice, the Beta regression showed no statistically 
significant effect of extra shot on yield ($\beta = -0.01$, 
$p = 0.925$), suggesting that non-criminal communities do 
not serve as meaningful gateways into the criminal ecosystem 
at the scale studied.

## Seed Selection Rationale

### Dark-Web Seeds

Dark-web seeds were identified from threads on multiple 
dark-web forums in which Telegram communities were explicitly 
advertised or discussed. This sourcing strategy targets 
communities with established dark-web presence and cross-platform 
visibility, likely representing more operationally mature criminal 
communities.

### Open-Web Seeds

Open-web seeds were identified via TGstat, a publicly accessible 
Telegram analytics platform that indexes public communities by 
topic and activity. Cybercrime-relevant communities were 
identified by searching for keywords associated with the six 
market segments. This sourcing strategy targets communities 
with open-web visibility, which may differ structurally from 
dark-web-advertised communities.

### Seed Diversity Rationale

Using both seed types mitigates the thematic bias that arises 
from relying on a single source. Prior work has shown that 
seed choice shapes what portions of the ecosystem become 
reachable, particularly in early iterations before snowballing 
dilutes seed-specific effects. Our results confirm this: open- 
and dark-web seeds show limited overlap, particularly when 
link-based pointers are excluded, underscoring the importance 
of diversified seeding for ecosystem coverage.
