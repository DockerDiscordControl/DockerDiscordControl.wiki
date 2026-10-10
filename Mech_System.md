# The Mech System

The **Mech System** is the heart of DDC's community engagement features. It gamifies community support by visualizing donations through an evolving virtual robot that grows from a rusted wreck to the ultimate OMEGA MECH.

> **New in v3.0:** the mech's energy is a **battery**. It survives a level-up, holds at most the current level's goal, and every new DDC release refuels an empty mech with three days of energy. The $1 exact-hit bonus is gone. See [Power & Battery](#power--battery).

## Architecture Overview

The mech system uses an **event-sourced architecture** with snapshots for persistence. All accounting is done in **integer cents** internally (no floating-point currency math). The system is built around several key services:

*   **ProgressService** (`services/mech/progress_service.py`) - Core event-sourced state engine
*   **Gifts** (`services/mech/gifts.py`) - Welcome gift and per-release gift
*   **MechServiceAdapter** (`services/mech/mech_service_adapter.py`) - Backward-compatible API wrapper
*   **MechDataStore** (`services/mech/mech_data_store.py`) - Centralized read cache
*   **AnimationCacheService** (`services/mech/animation_cache_service.py`) - Animation generation and caching
*   **MechStoryService** (`services/mech/mech_story_service.py`) - Multi-language lore content
*   **MechEvolutions** (`services/mech/mech_evolutions.py`) - Level names, colours and legacy cost helpers
*   **Shipped defaults** (`services/mech/defaults/`) - `decay.json`, `speed_translations.json` and `stories/`, used when the operator has no own copy in `config/mech/`

## Evolution Mechanics

The Mech starts as "The Rustborn Husk" at Level 1 and can evolve through 11 levels up to "OMEGA MECH" at Level 11.

### Evolution Levels

| Level | Name | Base cost to reach it | Decay/Day (shipped default) | Color |
|-------|------|-----------|-----------|-------|
| 1 | The Rustborn Husk | $0 (start) | $1.00 | #444444 |
| 2 | The Battle-Scarred Survivor | $10 | $1.00 | #666666 |
| 3 | The Corewalker Standard | $15 | $1.00 | #888888 |
| 4 | The Titanframe | $20 | $1.20 | #0099cc |
| 5 | The Pulseforged Guardian | $25 | $1.20 | #00ccff |
| 6 | The Abyss Engine | $30 | $1.50 | #ffcc00 |
| 7 | The Rift Strider | $35 | $1.50 | #ff6600 |
| 8 | The Radiant Bastion | $40 | $1.80 | #cc00ff |
| 9 | The Overlord Ascendant | $45 | $1.80 | #00ffff |
| 10 | The Celestial Exarch | $50 | $2.00 | #ffff00 |
| 11 | OMEGA MECH | $100 | $0.00 | #ff00ff |

Names and colours come from `config/mech/evolution.json` if it exists, otherwise from the fallback in `mech_evolutions.py`. Decay rates come from `config/mech/decay.json` if it exists, otherwise from the shipped `services/mech/defaults/decay.json` (in cents per day, e.g. 120 = $1.20). A level missing from the table decays at the file's `default` (100 cents). Level 11 has zero decay: once reached, it is **immortal**.

The **price actually charged** for the next level is set by the progress service (see [Hybrid Cost System](#hybrid-cost-system-dynamic-difficulty)), not by `evolution.json`. Its base costs live in `config/progress/config.json`, which is seeded with the defaults above on first start.

### Dual-Track Progression

The progress system tracks two accounts per mech, both in **cents**:

*   **Evolution account (`evo_acc`)**: progress toward the next level. When `evo_acc >= goal_requirement`, a level-up occurs; the surplus carries over to the next level.
*   **Energy account (`power_acc`)**: the battery. It drives the animation speed, decays over time, and **is not reset on a level-up**.

A regular donation adds its full amount to evolution. It adds to energy only as much as fits into the battery (see below). A system donation or a gift adds to energy only, never to evolution.

### Hybrid Cost System (Dynamic Difficulty)

The goal for the next level is calculated when a level starts:

```
goal = base_cost_for_level + dynamic_cost_based_on_community_size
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

**Dynamic cost** (member-based):
*   The first 10 members are **free**
*   Each additional member adds **$0.10**
*   Example: 60 members = $0 (first 10) + $5.00 (50 x $0.10) = $5.00 dynamic cost

**Who counts:** the unique human members across all configured status channels. Bots and system users are skipped. Without a usable count, DDC falls back to the guild's member count, then to the last recorded sample, then to 50.

**Difficulty bins** (21 bins) are used only as a fallback when no member count is known.

**Two evolution modes** (Web UI, stored in `config/evolution_mode.json`):
*   **Dynamic mode** (`use_dynamic=true`, default): base + dynamic cost. The multiplier is ignored.
*   **Static override mode** (`use_dynamic=false`): (base + dynamic) x multiplier. The panel slider allows **0.5x to 2.4x**. A stored value outside 0.1-10.0 is ignored and read as 1.0.

The goal is fixed when a level starts, using the member count at that moment. A donation that levels up passes its own member count, so two donations at the same time cannot price the next level with a stale count.

### Level-Up Mechanics

When `evo_acc >= goal_requirement`:
1. Level increments (capped at 11)
2. The surplus evolution cents carry over to the new level
3. **Energy is kept.** It is then capped at the new level's battery capacity (never below what the mech had before the donation)
4. A new goal is calculated for the next level
5. A large donation can cause **multiple level-ups** at once

There is **no exact-hit bonus any more**. The $1 used to make up for the energy a level-up wiped out, and energy now survives the climb. `ExactHitBonusGranted` events in an older log still count when the state is rebuilt.

### Permanent Progress

The evolution level never decreases through decay. Even at zero energy the mech keeps its level. `cumulative_donations_cents` tracks the total ever donated.

## Power & Battery

Power (energy) is the mech's fuel, and the decay is what it burns per day.

### Battery Capacity

*   **Levels 1-10:** the battery holds at most the current level's goal. What does not fit is lost to energy; the donation still counts in full toward evolution.
*   The goal can be re-priced when the member count changes, so energy may stand above the capacity. It is never cut down to the new capacity; only the surplus of a new event is dropped.
*   **Level 11:** no goal, so no limit.

### Continuous Decay

Energy decays continuously from the moment of the last power change (the decay anchor, `goal_started_at`):

```
decay_amount = (elapsed_seconds / 86400) * power_decay_per_day   # rate stored with the span
current_power = max(0, power_acc - decay_amount)
```

Before every power change (donation, system donation, gift), the decay so far is settled into `power_acc` and the clock restarts. A donation therefore adds to the power you see, not to a hidden debt. The rate is stored with the span, so **editing `decay.json` does not rewrite the past**; a new rate applies from the next power change. A rate of 0 means no decay.

### Offline State

When power reaches **0**, the mech shows the "rest" animation (offline). Level 11 never rests, since it has zero decay.

### Gifts

Gifts only ever go to the energy account, only when current power is **0**, and only as much as fits into the battery. Each campaign is granted once per mech; the event log remembers it, and a deleted gift frees its campaign again.

*   **Welcome gift** (`startup_gift_v1`): $1-$3, deterministic from mech ID and campaign ID (`((sha256 % 3) + 1) * 100` cents), checked at every bot start.
*   **Release gift** (`release_<version>`): when DDC starts on a new version (from `DDC_VERSION`, build metadata after `+` ignored) and the mech has run dry, it gets **three days of the energy its level consumes** (`3 x decay_per_day`, e.g. $3.00 at level 1). A restart of the same version gives nothing; an update gives once. At level 11 this is $0, so nothing is granted.

### System Donations

System donations (`SystemDonationAdded`) add energy **without** evolution progress. The built-in user is the scheduled donation-message task: when the mech's power is 0, it books $1.00 as "Monthly Motor Maintenance". Limits: $1,000 per system donation; power is capped at $100,000 and the cumulative total at $1,000,000.

## Speed System

Animation speed is the power ratio within the current level.

### Speed Level Calculation

1. Take the mech's real level and current (decayed) power
2. Scale: for levels 1-10, the power bar maximum (the battery capacity, i.e. the goal). For level 11, the level's `power_max` from the evolution config ($100)
3. Power ratio = `current_power / scale` (capped at 1.0)
4. Speed level = `max(1, min(100, int(power_ratio * 100)))`, and 0 only when power is 0
5. Level 11: ratio >= 1.0 gives 100; power >= 2x scale gives **101** (TRANSCENDENT)

### Speed Levels (0-101)

There are 102 speed levels, each with a name and color:

*   **0**: "OFFLINE" (#888888)
*   **1-20**: "Motionless" through "Slow but continuous"
*   **21-40**: "Leisurely relaxed" through "Quick-paced"
*   **41-60**: "Very brisk" through "Almost running"
*   **61-80**: "Slow jogging" through "Supersonic pace"
*   **81-100**: "Hypersonic burst" through "Beyond-lightspeed"
*   **101**: "REALITY-BENDING OMNISPEED" (#ff00ff), level 11 only at 2x power

### Animation Frame Duration

*   **Base speed**: 8 FPS (125ms per frame)
*   **Speed factor**: `0.8 + (speed_level / 100.0) * 0.4`
*   **Frame duration**: `max(50, int(125 / speed_factor))`
*   At speed 0: factor 0.8, ~156ms (~6.4 FPS)
*   At speed 50: factor 1.0, 125ms (8 FPS)
*   At speed 100: factor 1.2, ~104ms (~9.6 FPS)

### Speed Translations

Speed descriptions exist in English, German and French (`speed_translations.json`: `config/mech/` if present, otherwise the shipped default). Other bot languages fall back to English.

## Animation System

### Architecture (Cache-Only)

*   **Source PNG spritesheets** (`assets/mech_evolutions/`) are not copied into the image; they are only for pre-generation
*   **The Docker image** ships the pre-generated `cached_animations/` (`.cache` files, obfuscated WebP) and `cached_displays/`
*   **On-demand generation** falls back gracefully if a base cache file is missing

### Cache Layers

1. **LRU RAM cache** (`cachetools.LRUCache`, maxsize=4): the 4 most recently used animations
2. **Disk speed cache** (`.webp`): speed-adjusted animations, e.g. `mech_L10_walk_small_S55.webp`. Capped by `DDC_ANIM_DISK_LIMIT_MB` (default 200 MB, 0 disables), least recently used files are evicted
3. **Disk base cache** (`.cache`): XOR-obfuscated WebP at base speed, e.g. `mech_10_100speed.cache`, `mech_10_100speed_big.cache`

### Speed Quantization

Speed levels are **quantized to 5% buckets**: 0, 5, 10, ... 95, 100, 101 (22 values). Speed 50 is served straight from the base cache without re-encoding, and so is every level-11 animation.

### Visual Modes

| Mode | Description | Resolution |
|------|-------------|------------|
| **Walk (small)** | Animated walk for status embeds | 270px wide, level-dependent height (100-270px) |
| **Walk (big)** | Full resolution for the private Mech view and Web UI | Handled by `mech_high_res_service` |
| **Rest (small)** | Offline/charging animation (walk height + 60px) | 270px wide, 160-310px height |
| **Rest (big)** | Full-resolution offline animation | Handled by `mech_high_res_service` |
| **Status Overview** | Compact thumbnail for `/ss` command | 270px wide, walk height / 3 |
| **Shadow** | Silhouette for locked levels in the history | Pre-rendered by `mech_display_cache_service` |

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

Base cache files are XOR-obfuscated with the key `MechAnimCache2024`, so the WebP files are not recognizable when browsing the filesystem. The operation is symmetric.

## Story System

**MechStoryService** provides the lore per level in English (`en.txt`), German (`de.txt`) and French (`fr.txt`). Files in `config/mech/stories/` win; otherwise the stories shipped in `services/mech/defaults/stories/` are used.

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

An Epilogue chapter is parsed if present. Story content is cached in memory (`clear_cache()`).

## Donation Integration

### How a donation gets in

DDC **does not process or verify payments**. `/donate` and the **Power/Donate** button show links to Buy Me a Coffee and PayPal, plus a **Broadcast Donation** button. Its form asks for a name, an optional amount and whether to share publicly. An amount entered there is booked on the mech. Admins can also book a donation in the Web UI.

Both paths go through the unified donation service (`services/donation/unified/`). It validates the request (donor name of 1-100 characters, amount > 0 and at most $10,000.00) and then calls the mech service: `add_donation_async` from Discord, `add_donation` from the Web UI. Each donation:

1. Is recorded as a `DonationAdded` event in the append-only log (`config/progress/events.jsonl`)
2. Carries an idempotency key, so a retry is not booked twice
3. Settles the decay so far, then adds the full amount to evolution and what fits to energy
4. Adds to `cumulative_donations_cents`
5. May trigger one or more level-ups

A donation above $10,000.00 is refused, never trimmed.

### Event Types

| Event | Meaning |
|-------|---------|
| `DonationAdded` | A donation (evolution + energy) |
| `SystemDonationAdded` | Energy only |
| `PowerGiftGranted` | Welcome or release gift (energy only) |
| `LevelUpCommitted` | Records a level-up and the goals before and after |
| `MemberCountUpdated` | A new member count sample (written only when it changes) |
| `DonationDeleted` | Toggles an earlier event deleted/restored |
| `ExactHitBonusGranted` | Legacy (before v3.0); still replayed |

### Donation Deletion

Donations (and gifts, system donations, legacy bonuses) can be deleted in the Web UI through a **toggle-count pattern**: each `DonationDeleted` event toggles the state. An odd count means deleted, an even count means restored. The snapshot is then rebuilt by replaying the log in time order, reusing the goals recorded when each level started.

**After updating to v3.0:** a log written by an older version is replayed under the new rules (energy surviving each level-up) whenever a rebuild happens. The shown power can therefore jump once, usually upwards. The ledger and the totals do not change.

## State Persistence

### Event Sourcing

```
config/progress/
  events.jsonl            # Global append-only event log (one JSON object per line)
  last_seq.txt            # Monotonically increasing sequence counter (atomic write)
  config.json             # Progress config: timezone, bins, level_base_costs, bin costs
  member_count.json       # Cached status-channel member count
  snapshots/
    {mech_id}.json        # Last consolidated snapshot per mech
```

The directory can be moved with `DDC_PROGRESS_DATA_DIR`. Decay rates are read from `decay.json` only; the `mech_power_decay_per_day` key in `config.json` is not read.

### Snapshot Format

| Field | Type | Description |
|-------|------|-------------|
| `mech_id` | string | Mech identifier (default: "main") |
| `level` | int | Current evolution level (1-11) |
| `evo_acc` | int | Evolution account (cents toward next level) |
| `power_acc` | int | Energy (cents) as of `goal_started_at`, before decay since then |
| `goal_requirement` | int | Goal of the current level = battery capacity (cents; 0 at level 11) |
| `difficulty_bin` | int | Difficulty bin (1-21) |
| `goal_started_at` | string | Decay anchor: UTC time of the last power change |
| `last_decay_day` | string | Legacy, only backfilled |
| `power_decay_per_day` | int | Decay rate of the current span, in cents |
| `version` | int | Snapshot version counter |
| `last_event_seq` | int | Sequence number of the last processed event |
| `mech_type` | string | Mech type identifier (default: "default") |
| `last_user_count_sample` | int | Last known status-channel member count |
| `cumulative_donations_cents` | int | Total donations ever |

The field set is kept identical to v2.3.1, and unknown keys are ignored on load. Snapshots are written **atomically** (temp file, fsync, rename).

### Self-Healing

*   A **corrupt snapshot** is moved aside (`*.corrupt-<time>`) and rebuilt from the event log. Damaged log lines are skipped in this case only.
*   If the snapshot **lags behind the log** (an earlier snapshot write failed), it is rebuilt before the next write. If that is impossible (for example a damaged log line), the new booking is refused with an error instead of burying the earlier one.
*   A truncated last log line does not break the next append.

### Discord Bot State

`config/mech_state.json` (managed by `MechStateManager`) holds Discord UI state: the last displayed level per channel (`last_glvl_per_channel`) and rate-limited force-recreate timestamps (`last_force_recreate`, 30 s cooldown).

## Interaction

In the status overview, the mech appears as an animation with a **Mech** button (hidden when donations are disabled by a premium key):

*   **Mech**: a private message with level, speed, power bar, energy consumption per day and evolution progress, plus two buttons:
    *   **Power/Donate**: donation links and **Broadcast Donation**
    *   **Mech History**: one button per unlocked level, a **Next** shadow preview (below level 10) or an **Epilogue** button (from level 10)
*   Each unlocked level offers **Read Story** (its chapter) and 🎵 (a YouTube link to the level's track)

Mech buttons are subject to spam protection (per-user cooldowns) when it is enabled.

## Switching Donations Off (Donation Key)

A donation key removes every donation element. Web panel -> **System** tab -> **Advanced Settings** -> card **Donation System Control**:

1. Enter the key under **Disable Donation System Key**. **Buy License** leads to Buy Me a Coffee.
2. **Validate Key** checks it. *(v3.1.1)* The check is made by the server, against the same list the save uses; until v3.1.0 the browser checked its own copy, which lacked one of the keys. A check that cannot reach the server says so instead of "invalid".
3. Save. A key the server does not accept is not stored, and the save message says so. *(v3.1.1)* The page reloads by itself when the key switched the donations on or off.

With a valid key: the card shows **PREMIUM ACTIVE**; the status overview shows no mech and no **Mech** button; `/donate` answers *"🔐 Premium Features Active"*; the monthly donation message is inactive; the mech difficulty settings are hidden. Discord follows at once, without a restart. An empty field switches the donations on again.

The keys are case-insensitive. They are part of the open source code, so they are a way to support DDC, not copy protection.

## Configuration

### Key Configuration Files

| File | Purpose |
|------|---------|
| `config/mech/evolution.json` (optional) | Level names, descriptions, colours, legacy costs, `power_max` |
| `config/mech/decay.json` (optional; shipped default otherwise) | Per-level decay rates in cents |
| `config/mech/speed_translations.json` (optional; shipped default otherwise) | Speed descriptions (en/de/fr) |
| `config/mech/stories/{en,de,fr}.txt` (optional; shipped default otherwise) | Story chapters |
| `config/progress/config.json` | Bins, level base costs, bin costs, timezone |
| `config/progress/events.jsonl` | Append-only event log |
| `config/progress/snapshots/*.json` | Mech state snapshots |
| `config/evolution_mode.json` | Dynamic vs static mode and multiplier |
| `config/mech_state.json` | Discord bot UI state |

### Community Size Tiers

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

**Cause**: decay has used up the energy.
**Solution**: any donation restores energy. After a DDC update, an empty mech also gets three days of energy once. *(v3.1)* The log says once that the mech ran dry and once that it has power again, instead of every 30 seconds.

### Speed Seems Wrong

**Cause**: speed is power relative to the current level's battery (its goal), not absolute power. A level-10 mech with $5 moves slowly, even though $5 is a lot at level 2.
**Solution**: check the Mech status message: speed follows `current_power / goal`.

### Energy Did Not Rise by the Full Donation

**Cause**: the battery was full. Energy holds at most the current level's goal; the rest of the donation went into evolution only.

### Evolution Not Progressing

**Cause**: the goal grows with community size (base + $0.10 per member above 10), and optionally the static multiplier.
**Solution**: the Mech status message shows the exact amount needed.

### Animation Not Displaying

**Cause**: base cache file missing or generation in progress.
**Solution**: animations are generated on demand if the base cache is missing; the first load may take a few seconds. The image ships `cached_animations/`.

### Corrupted Snapshot

**Cause**: filesystem error or interrupted write.
**Solution**: DDC keeps the corrupt file as `*.corrupt-<time>` and rebuilds from the event log automatically. If the log shows `SNAPSHOT_HEALING_FAILED` (the snapshot lags behind a damaged event log), new bookings are refused; repair or restore `events.jsonl` first.
