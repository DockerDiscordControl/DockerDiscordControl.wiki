# The Mech System

The **Mech System** is the heart of DDC's community engagement features. It gamifies community support by visualizing donations and activity through an evolving virtual robot that grows from a rusted wreck to an ultimate transcendent machine.

## Evolution Mechanics

The Mech starts as "The Rustborn Husk" at Level 1 and can evolve through 11 distinct levels to reach the ultimate "OMEGA MECH" at Level 11.

### Evolution Levels

Each level represents a major transformation with unique visual appearance and lore:

1. **The Rustborn Husk** - A corroded ruin barely able to move
2. **The Battle-Scarred Survivor** - Patched-up wreck with mismatched armor
3. **The Corewalker Standard** - Dependable baseline military mech
4. **The Titanframe** - Bulked plating and intimidating power
5. **The Pulseforged Guardian** - Energy channels and plasma reactor
6. **The Abyss Engine** - Dark void-tech corruption
7. **The Rift Strider** - Dimensional phasing capabilities
8. **The Radiant Bastion** - Glowing fortress with shield systems
9. **The Overlord Ascendant** - Warlord deity of steel
10. **The Celestial Exarch** - Cosmic energy transcendence
11. **OMEGA MECH** - Ultimate form, indestructible and reality-bending

### Progression System

*   **Total Donations**: Evolution is based on the cumulative total of all donations ever received
*   **Evolution Costs**: Each level requires reaching a specific donation threshold (configurable, typically $10-$100)
*   **Dynamic Difficulty**: Costs automatically adjust based on community size (small communities pay less, large communities pay more)
*   **Permanent Progress**: Evolution level never decreases, even if power drops to zero

### Power & Decay System

The Mech has a separate "Power" system that affects animation speed and activity:

*   **Power Capacity**: Each evolution level has a maximum power capacity (Level 1: 20, Level 2: 10, Level 3: 15, etc.)
*   **Daily Decay**: Power decreases by **1.0 per day** automatically, requiring ongoing community support
*   **Power vs Evolution**: Power can drop while maintaining evolution level (e.g., Level 10 mech with low power runs slowly)
*   **Offline State**: When power reaches **0.0**, the mech enters "Rest" animation (offline state)
*   **Immortal OMEGA**: Level 11 has **0.0 decay per day** - once achieved, it never goes offline

## Animation Dynamics

The Mech's visual representation is dynamic and reacts to its Power Level in real-time.

### Speed System

Animation speed fluctuates based on the current Power Level relative to the evolution level's capacity:

*   **Base Speed**: 8 FPS (125ms per frame) - the standard animation speed
*   **Speed Range**: 80% to 120% of base speed
    *   **Low Power** (0-50% capacity): 80-100% speed - sluggish, struggling movement
    *   **High Power** (50-100% capacity): 100-120% speed - fast, energetic movement
*   **Speed Levels**: Power is translated into 101 speed levels (0-100 for normal mechs, 101 for transcendent OMEGA)
*   **Visual Feedback**: Fast-moving mech = well-supported server; slow mech = needs community support

#### OMEGA MECH Special Ability

Level 11 can reach **Speed Level 101 "REALITY-BENDING OMNISPEED"** when power exceeds double the requirement - the ultimate achievement visualizing maximum community support.

### Visual Modes

The mech appears in different display formats depending on context:

*   **Status Overview**: Compact, optimized animation in server status embeds (smaller file size)
*   **Big Display**: Full-resolution, high-detail animation when expanding the mech view or in Web UI
*   **Shadow**: Silhouette shown for locked evolution levels in the history view
*   **Walk Animation**: Standard animated state when mech is powered on
*   **Rest Animation**: Static or slow breathing animation when power reaches 0.0 (offline)

## Interaction

Users can interact with the Mech via Discord buttons:

*   **Donate**: Opens donation interface to contribute and increase Power level
*   **History**: View all unlocked Mech evolutions with visual gallery
*   **Status**: Check detailed stats including current speed, decay rate, next level progress, and power capacity
*   **Expand/Collapse**: Toggle between compact status view and full-resolution big display
*   **Story**: Read the lore and description for the current evolution level
*   **Music**: Access mech-themed audio content (if enabled)

## Technical Implementation

### Animation Caching

The mech system uses sophisticated caching to optimize performance:

*   **Memory-Optimized**: Only 2 animation entries cached at once (current small + current big)
*   **Speed Quantization**: Speed buckets reduce cache variations from 102 to ~20 for efficiency
*   **WebP Format**: Animations compressed as WebP for smaller file sizes
*   **Pre-generated Cache**: Frequently-used animations can be pre-cached on disk

### Speed Calculation

The system calculates speed based on power ratio within the current evolution level:

1. Determines evolution level from total donations
2. Calculates power ratio: `current_power / max_power_for_level`
3. Maps power ratio to speed level (1-100, or 101 for OMEGA)
4. Adjusts animation frame duration: `base_duration / speed_factor`
5. Minimum frame duration: 50ms to maintain readability

### Configuration Options

Server administrators can customize mech behavior:

*   **Difficulty Multiplier**: Adjust evolution costs (0.25x to 2.5x)
*   **Community Size Tiers**: Automatic cost scaling based on member count
*   **Decay Rate**: Configurable per evolution level (default 1.0/day, Level 11 = 0.0)
*   **Power Capacity**: Customizable maximum power per level
*   **Manual Override**: Disable automatic difficulty adjustment

## Best Practices

### For Server Owners

*   **Monitor Power**: Check mech status regularly to see when community support is needed
*   **Set Realistic Goals**: Evolution costs scale with community size automatically
*   **Celebrate Milestones**: Announce when new evolution levels are unlocked
*   **Use History View**: Show members the progression and what's possible

### For Community Members

*   **Regular Support**: Small, consistent donations maintain power better than large one-time gifts
*   **Track Progress**: Use status button to see how close the mech is to next evolution
*   **Share Achievements**: Celebrate when the community reaches new evolution levels

## Troubleshooting

### Mech is Offline (Power = 0)

**Cause**: Daily decay has depleted all power
**Solution**: Any donation will restore power and reactivate the mech

### Speed Seems Wrong

**Cause**: Power may be lower than expected, or animation cache needs refresh
**Solution**: Check actual power level with status button; speed reflects current power, not evolution level

### Evolution Not Progressing

**Cause**: May not have reached next threshold yet
**Solution**: Check total donations needed with status button; evolution requires cumulative total, not just current power

### Animation Not Displaying

**Cause**: Cache regeneration in progress or file access issue
**Solution**: Animations are generated on-demand; first view may take a few seconds to generate
