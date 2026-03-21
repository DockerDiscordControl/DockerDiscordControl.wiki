# The Mech System

The **Mech System** is the heart of DDC's community engagement features. It gamifies community support by visualizing donations and activity through an evolving virtual robot that grows from a rusted wreck to an ultimate transcendent machine.

## Architecture Overview

The mech system uses an **event-sourced architecture** with snapshots for persistence. All accounting is done in **integer cents** internally (no floating-point currency math). The system is built around several key services:

*   **ProgressService** (`services/mech/progress_service.py`) - Core event-sourced state engine
*   **MechServiceAdapter** (`services/mech/mech_service_adapter.py`) - Backward-compatible API wrapper
*   **MechDataStore** (`services/mech/mech_data_store.py`) - Centralized read cache (single source of truth for queries)
*   **AnimationCacheService** (`services/mech/animation_cache_service.py`) - Animation generation and caching
*   **MechStoryService** (`services/mech/mech_story_service.py`) - Multi-language lore content
*   **MechEvolutions** (`services/mech/mech_evolutions.py`) - Evolution level definitions and cost calculations

## Evolution Mechanics

The Mech starts as "The Rustborn Husk" at Level 1 and can evolve through 11 distinct levels to reach the ultimate "OMEGA MECH" at Level 11.

### Evolution Levels

Each level has a name, description, color, base cost threshold, power capacity, and decay rate:

| Level | Name | Base Cost | Power Max | Decay/Day | Color |
|-------|------|-----------|-----------|-----------|-------|
| 1 | The Rustborn Husk | $0 (start) | 20 | $1.00 | #444444 |
| 2 | The Battle-Scarred Survivor | $10 | 10 | $1.00 | #666666 |
| 3 | The Corewalker Standard | $15 | 15 | $1.00 | #888888 |
| 4 | The Titanframe | $20 | 20 | $1.00 | #0099cc |
| 5 | The Pulseforged Guardian | $25 | 25 | $1.00 | #00ccff |
| 6 | The Abyss Engine | $30 | 30 | $1.00 | #ffcc00 |
| 7 | The Rift Strider | $35 | 35 | $1.00 | #ff6600 |
| 8 | The Radiant Bastion | $40 | 40 | $1.00 | #cc00ff |
| 9 | The Overlord Ascendant | $45 | 45 | $1.00 | #00ffff |
| 10 | The Celestial Exarch | $50 | 50 | $1.00 | #ffff00 |
| 11 | OMEGA MECH | $100 | 100 | $0.00 | #ff00ff |

The base cost values above come from the fallback configuration in `mech_evolutions.py`. The actual runtime costs are loaded from `config/mech/evolution.json` if it exists; decay rates are loaded from `config/mech/decay.json` (stored in cents, e.g. 100 = $1.00/day). Level 11 (OMEGA MECH) has zero decay -- once achieved, it is **immortal**.

### Dual-Track Progression

The progress system tracks two independent accumulators per mech, both stored in **cents**:

*   **Evolution Accumulator (`evo_acc`)**: Tracks progress toward the next level. When `evo_acc >= goal_requirement`, a level-up occurs. On level-up, excess cents carry over to the next level.
*   **Power Accumulator (`power_acc`)**: Tracks current power (affects animation speed). On level-up, power resets to the excess amount (same as evolution carry-over). Power decays continuously over time.

Regular donations increase **both** accumulators equally. System donations increase **only** `power_acc` (no evolution progress).

### Hybrid Cost System (Dynamic Difficulty)

Evolution costs are not static -- they are calculated per level-up using a **hybrid formula**:

```
total_cost = base_cost_for_level + dynamic_cost_based_on_community_size
```

**Base costs per level** (minimum cost, even for a 1-person channel):

| Transition | Base Cost |
|------------|-----------|
| Level 1 -> 2 | $10.00 |
| Level 2 -> 3 | $15.00 |
| Level 3 -> 4 | $20.00 |
| Level 4 -> 5 | $25.00 |
| Level 5 -> 6 | $30.00 |
| Level 6 -> 7 | $35.00 |
| Level 7 -> 8 | $40.00 |
| Level 8 -> 9 | $45.00 |
| Level 9 -> 10 | $50.00 |
| Level 10 -> 11 | $100.00 |

**Dynamic cost formula** (precise member-based):
*   First 10 status-channel members are **free**
*   Each additional member adds **$0.10** to the cost
*   Example: 60 members = $0 (first 10) + $5.00 (50 x $0.10) = $5.00 dynamic cost

**Difficulty bins** (21 bins) are used as a fallback when precise member count is unavailable. The system counts only members who can see the status channel, not all server members.

**Two evolution modes** (controlled via Web UI):
*   **Dynamic mode** (`use_dynamic=true`, default): Pure community-size scaling. The difficulty multiplier slider is ignored.
*   **Static override mode** (`use_dynamic=false`): Applies a custom difficulty multiplier (0.25x to 2.5x) on top of the base+dynamic cost.

The goal requirement is recalculated at each level-up using the current member count.

### Exact-Hit Bonus

When a donation causes `evo_acc` to land exactly on the goal requirement (no excess), the mech receives a **$1.00 power bonus**. This is tracked as an `ExactHitBonusGranted` event.

### Level-Up Mechanics

When `evo_acc >= goal_requirement`:
1. Level increments (capped at 11)
2. Excess evolution cents carry over to the new level
3. Power resets to the excess amount
4. A new goal is calculated for the next level using current member count
5. If the donation is large enough, **multiple level-ups** can occur in a single donation

### Permanent Progress

Evolution level never decreases. Even if power drops to zero, the mech retains its evolution level. The `cumulative_donations_cents` field tracks total donations ever received and never resets.

## Power & Decay System

Power represents the mech's current energy level and affects animation speed.

### Continuous Decay

Power decays **continuously** based on elapsed time since the goal was set:

```
decay_amount = (elapsed_seconds / 86400) * decay_per_day_cents
current_power = max(0, power_acc - decay_amount)
```

The default decay rate is **$1.00 per day** (100 cents) for levels 1-10. Level 11 has **$0.00 decay** (immortal). Decay rates can be configured per-level via `config/mech/decay.json`.

### Offline State

When power reaches **0**, the mech enters the "rest" animation state (offline). Level 11 never enters rest state since it has zero decay.

### Power Gift System

When power is zero, the system can grant a **power gift** of $1-$3 (deterministic based on mech ID and campaign ID). Each campaign ID can only be used once per mech (idempotent). The gift amount is calculated using a SHA-256 hash: `((hash_int % 3) + 1) * 100` cents.

### System Donations

System donations (community events, milestones, achievements) add power **without** advancing evolution progress. They have a maximum of $1,000 per donation and include overflow protection (power capped at $100,000, cumulative capped at $1,000,000).

## Speed System

Animation speed is calculated from the power ratio within the current evolution level.

### Speed Level Calculation

1. Determine evolution level from total donations
2. Get the next level's cost threshold as `max_power` for scaling (for Level 11, use `power_max` = 100)
3. Calculate power ratio: `current_power / max_power` (capped at 1.0)
4. Map to speed level: `max(1, min(100, int(power_ratio * 100)))` -- never 0 if any power exists
5. Special: Level 11 at `power_ratio >= 1.0` gets speed 100; at `power >= 2x max_power`, gets speed **101** (TRANSCENDENT)

### Speed Levels (0-101)

There are 102 distinct speed levels, each with a unique name and color:

*   **0**: "OFFLINE" (#888888)
*   **1-20**: Sluggish range ("Motionless" through "Slow but continuous")
*   **21-40**: Moderate range ("Leisurely relaxed" through "Quick-paced")
*   **41-60**: Fast range ("Very brisk" through "Almost running")
*   **61-80**: Running range ("Slow jogging" through "Supersonic pace")
*   **81-100**: Extreme range ("Hypersonic burst" through "Beyond-lightspeed")
*   **101**: "REALITY-BENDING OMNISPEED" (#ff00ff) -- Level 11 exclusive at 2x power

### Animation Frame Duration

*   **Base speed**: 8 FPS (125ms per frame)
*   **Speed factor**: `0.8 + (speed_level / 100.0) * 0.4`, clamped to 0.8-1.2
*   **Frame duration**: `max(50, int(125 / speed_factor))`
*   At speed 0 (lowest): factor 0.8, duration ~156ms (~6.4 FPS)
*   At speed 50 (mid): factor 1.0, duration 125ms (8 FPS)
*   At speed 100 (max): factor 1.2, duration ~104ms (~9.6 FPS)
*   **Minimum frame duration**: 50ms (hard floor)

### Speed Translations

Speed descriptions support multiple languages (English, German, French) via `config/mech/speed_translations.json`.

## Animation System

### Architecture (V2.0 Cache-Only)

The animation system uses a **cache-only architecture** in Docker containers:

*   **Source PNG spritesheets** (`assets/mech_evolutions/MechN/`) are used only during development on the host machine for pre-generation
*   **Docker container** ships only pre-generated `.cache` files (obfuscated WebP) -- no PNG sources available at runtime
*   **On-demand generation** falls back gracefully if base cache files are missing

### Cache Layers

1. **LRU RAM Cache** (`cachetools.LRUCache`, maxsize=4): Keeps the 4 most recently used animations in memory (e.g. current level small+big walk+rest)
2. **Disk Speed Cache** (`.webp` files): Speed-adjusted animations saved as clean WebP files (e.g. `mech_L10_walk_small_S55.webp`)
3. **Disk Base Cache** (`.cache` files): XOR-obfuscated WebP at 100% speed (e.g. `mech_10_100speed.cache`, `mech_10_100speed_big.cache`)

### Speed Quantization

To reduce cache variations, speed levels are **quantized to 5% buckets**: 0, 5, 10, 15, ... 95, 100, 101. This reduces possible speed values from 102 to approximately 22. Speed level 50 is treated as "base speed" and served directly from the base cache without re-encoding.

### Visual Modes

| Mode | Description | Resolution |
|------|-------------|------------|
| **Walk (small)** | Standard animated walk for status embeds | 270px wide, level-dependent height (100-270px) |
| **Walk (big)** | Full-resolution for expanded view and Web UI | Handled by `mech_high_res_service` |
| **Rest (small)** | Offline/charging animation (walk height + 60px) | 270px wide, 160-310px height |
| **Rest (big)** | Full-resolution offline animation | Handled by `mech_high_res_service` |
| **Status Overview** | Compact thumbnail for `/ss` command | 270px wide, walk height / 3 |
| **Shadow** | Silhouette for locked evolution levels in history | Pre-rendered by `mech_display_cache_service` |

Level 11 never has a rest animation since it is immortal (zero decay).

### Canvas Sizes (Small Walk)

| Levels | Height |
|--------|--------|
| 1-3 | 100px |
| 4-5 | 150px |
| 6 | 170px |
| 7-8 | 100px |
| 9 | 230px |
| 10 | 250px |
| 11 | 270px |

All canvases are 270px wide.

### Obfuscation

Base cache files are XOR-obfuscated with the key `MechAnimCache2024` to make WebP files unrecognizable when browsing the filesystem. The operation is symmetric (XOR with same key to deobfuscate).

## Story System

The **MechStoryService** provides multi-language narrative content tied to each evolution level. Stories are loaded from text files in `config/mech/stories/` with support for English (`en.txt`), German (`de.txt`), and French (`fr.txt`).

### Chapter Mapping

| Level | Chapter Key | Mech Name |
|-------|-------------|-----------|
| 1 | Prologue I | The Rustborn Husk |
| 2 | Prologue II | The Battle-Scarred Survivor |
| 3 | Chapter I | The Corewalker Standard |
| 4 | Chapter II | The Titanframe |
| 5 | Chapter III | The Pulseforged Guardian |
| 6 | Chapter IV | The Abyss Engine |
| 7 | Chapter V | The Rift Strider |
| 8 | Chapter VI | The Radiant Bastion |
| 9 | Chapter VII | The Overlord Ascendant |
| 10 | Chapter VIII | The Celestial Exarch |
| 11 | Chapter IX | OMEGA MECH (The Prayer) |

An Epilogue chapter is also parsed if present in the story files. Story content is cached in memory and can be cleared with `clear_cache()`.

## Donation Integration

### Regular Donations

Donations flow through the unified donation service (`services/donation/unified/`) and are applied via `MechServiceAdapter.add_donation()`, which delegates to `ProgressService.add_donation()`. Each donation:

1. Is recorded as a `DonationAdded` event in the append-only event log (`config/progress/events.jsonl`)
2. Receives an idempotency key to prevent duplicate processing
3. Increases both `evo_acc` and `power_acc` by the donation amount (in cents)
4. Tracks cumulative total in `cumulative_donations_cents`
5. May trigger one or more level-ups if the amount exceeds the goal requirement

### Donation Deletion

Donations can be deleted via a **toggle-count pattern**: each `DonationDeleted` event toggles the state. Odd count = deleted, even count = restored. State is rebuilt by replaying the event log from the last snapshot.

### System Donations

System donations (`SystemDonationAdded` events) affect **only power**, not evolution progress. Use cases include community milestones, achievements, and bot birthday events.

## State Persistence

### Event Sourcing

The progress system uses **event sourcing** with the following storage layout:

```
config/progress/
  events.jsonl            # Global append-only event log (one JSON object per line)
  last_seq.txt            # Monotonically increasing sequence counter
  config.json             # Service configuration (bins, costs, decay)
  member_count.json       # Cached status-channel member count
  snapshots/
    {mech_id}.json        # Last consolidated snapshot per mech
```

### Snapshot Format

Each snapshot (`Snapshot` dataclass) contains:

| Field | Type | Description |
|-------|------|-------------|
| `mech_id` | string | Mech identifier (default: "main") |
| `level` | int | Current evolution level (1-11) |
| `evo_acc` | int | Evolution accumulator (cents toward next level) |
| `power_acc` | int | Power accumulator (cents, pre-decay) |
| `goal_requirement` | int | Requirement for next level (cents) |
| `difficulty_bin` | int | Current difficulty bin (1-21) |
| `goal_started_at` | string | ISO timestamp when current goal was set |
| `last_decay_day` | string | YYYY-MM-DD local date of last decay |
| `power_decay_per_day` | int | Decay rate in cents |
| `version` | int | Optimistic concurrency version |
| `last_event_seq` | int | Sequence number of last processed event |
| `mech_type` | string | Mech type identifier (default: "default") |
| `last_user_count_sample` | int | Last known status-channel member count |
| `cumulative_donations_cents` | int | Total donations ever (never resets) |

Snapshots are persisted using **atomic writes** (write to temp file, then rename) to prevent corruption on crashes.

### Discord Bot State

A separate lightweight state file (`config/mech_state.json`) managed by `MechStateManager` tracks Discord-specific UI state:

*   `mech_expanded_states`: Per-channel expanded/collapsed toggle
*   `last_glvl_per_channel`: Last displayed evolution level per channel
*   `last_force_recreate`: Rate-limited force-recreate timestamps (30s cooldown)

## Interaction

Users can interact with the Mech via Discord buttons:

*   **Donate**: Opens donation interface to contribute and increase power + evolution progress
*   **History**: View all unlocked mech evolutions with visual gallery (locked levels shown as shadows)
*   **Status**: Check detailed stats including current speed, decay rate, next level progress, and power
*   **Expand/Collapse**: Toggle between compact status view and full-resolution big display
*   **Story**: Read the lore chapter for the current evolution level (multi-language)
*   **Music**: Access mech-themed audio content (if enabled)

## Configuration

### Key Configuration Files

| File | Purpose |
|------|---------|
| `config/mech/evolution.json` | Evolution level definitions (names, costs, power_max, decay) |
| `config/mech/decay.json` | Per-level decay rates in cents (overrides evolution.json) |
| `config/mech/speed_translations.json` | Multi-language speed descriptions |
| `config/mech/stories/{en,de,fr}.txt` | Story chapter content per language |
| `config/progress/config.json` | Progress service config (bins, costs, decay) |
| `config/progress/events.jsonl` | Append-only event log |
| `config/progress/snapshots/*.json` | Mech state snapshots |
| `config/evolution_mode.json` | Dynamic vs static difficulty mode toggle |
| `config/mech_state.json` | Discord bot UI state |

### Difficulty Multiplier

When static override mode is active, the multiplier is clamped to **0.25-2.5** range. This ensures Level 2 costs stay between $5 and $50 (based on $20 base cost).

### Community Size Tiers

Difficulty tier names for display:

| Bin Range | Tier Name |
|-----------|-----------|
| 1 | Tiny Community |
| 2 | Small Community |
| 3 | Medium Community |
| 4-5 | Large Community |
| 6-10 | Huge Community |
| 11+ | Massive Community |

## Troubleshooting

### Mech is Offline (Power = 0)

**Cause**: Continuous decay has depleted all power.
**Solution**: Any donation will restore power and reactivate the mech. The power gift system can also grant $1-$3 if triggered by a campaign.

### Speed Seems Wrong

**Cause**: Speed is based on power ratio within the current level, not absolute power. A Level 10 mech with $5 power may still appear slow even though $5 would be "fast" at Level 2.
**Solution**: Check actual power level with the status button. Speed reflects `current_power / next_level_threshold`, not an absolute value.

### Evolution Not Progressing

**Cause**: The evolution cost increases with community size. Dynamic difficulty may have set a high requirement.
**Solution**: Check the status button for the exact amount needed. Remember that the cost formula includes base cost + $0.10 per member above 10.

### Animation Not Displaying

**Cause**: Base cache file missing or generation in progress.
**Solution**: The system generates animations on-demand if the base cache is missing. First load may take a few seconds. In Docker, ensure the `cached_animations/` directory contains pre-generated `.cache` files.

### Corrupted Snapshot

**Cause**: Filesystem error or interrupted write.
**Solution**: The system detects corrupted snapshots on load and automatically rebuilds from the event log. If both are corrupted, use `MechResetService` to reset to Level 1.
