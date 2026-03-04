# Survivor (Waves Arena)

Third test game. Modeled after survivor.io / Brotato / Vampire Survivors / MegaBonk. A dramatic jump in complexity — continuous waves, many enemies, build choices, and deeply divergent play styles.

---

## Why This (after Pac-Man)

- **Massive entity count**: Dozens to hundreds of enemies on screen simultaneously. Stress-tests entity tracking and event volume.
- **Build divergence**: Players choose upgrades between waves. The build path IS the play style — same game, radically different event streams depending on choices.
- **Clear archetype separation**: Berserker (melee, wade in), Sniper (ranged, keep distance), Run-and-gun (mobile, kite), Tank (absorb hits, outlast). These aren't subtle — they produce fundamentally different event patterns.
- **Wave structure**: Natural episode segmentation. Each wave is a sub-episode with a clear start, escalation, and end. Between-wave choices create branching.
- **Scaling difficulty**: Enemies get stronger, more numerous, faster. The same strategy that works on wave 1 fails on wave 10. Adaptation and stance-shifting are forced by the game.
- **Progression system fit**: This genre already has progression. Our archetype detection maps directly to the existing design pattern — give the berserker melee buffs, give the sniper range buffs.

### What it adds over Pac-Man

| Aspect | Pac-Man | Survivor |
|--------|---------|----------|
| Enemy count | 4 (fixed) | 10-200+ (scaling) |
| Player abilities | Move only | Attack, dodge, abilities, upgrades |
| Build path | None | Upgrade choices between waves |
| Map | Fixed maze | Open arena |
| Difficulty | Static per level | Escalating within and across waves |
| Session length | Minutes | 10-30 minutes |
| Play style divergence | Moderate | Extreme |

---

## Game Specification

### Arena

- Open rectangular area (e.g. 50x50 grid or continuous discretized to grid)
- No walls (or simple border walls)
- Possibly obstacles / terrain (later refinement)
- Enemies spawn from edges

### Entities

**Player:**
- Position, facing direction
- Health (HP), max HP
- Attack type: melee (area around player) or ranged (projectile in direction)
- Stats: speed, damage, attack_rate, attack_range, HP_regen
- Abilities: list of equipped abilities (unlocked between waves)

**Enemies:**
- Position, type, HP, speed, damage
- Behavior: move toward player (simple), or type-specific patterns
- Types (increasing difficulty):
  - **Swarm**: Low HP, fast, melee. Come in groups.
  - **Brute**: High HP, slow, high damage, melee.
  - **Ranged**: Medium HP, keeps distance, shoots projectiles.
  - **Boss**: Very high HP, unique attack patterns. Spawns at wave end.

**Pickups:**
- XP gems (dropped by killed enemies)
- Health packs (rare drops)
- Temporary buffs (speed, damage, shield)

**Projectiles:**
- Player projectiles: position, direction, damage, speed
- Enemy projectiles: same

### Actions

```
{UP, DOWN, LEFT, RIGHT, UP_LEFT, UP_RIGHT, DOWN_LEFT, DOWN_RIGHT, NONE}
```

Movement only — attacks are automatic (on cooldown) or ability-triggered. This is core to the genre: you control positioning, the game controls attacking. Movement IS strategy.

Some variants have active ability triggers:

```
{ABILITY_1, ABILITY_2, ABILITY_3}   # optional, activates equipped ability
```

### Waves

```
WAVE_START [wave_number]
  enemies spawn over time, increasing count and difficulty
  player kills enemies, collects XP
  all enemies dead OR timer expires → wave end
WAVE_END [wave_number]
  XP tallied
  UPGRADE_CHOICE presented: pick 1 of 3 random upgrades
  player selects upgrade
WAVE_START [wave_number + 1]
  ...
```

### Rules

```
player enters enemy cell (melee enemy)    → PLAYER_HIT, HP -= enemy.damage
player_projectile enters enemy cell       → ENEMY_HIT, enemy.HP -= player.damage
  if enemy.HP <= 0                        → ENEMY_KILL, drop XP/loot
player_melee_range contains enemy         → ENEMY_HIT (same)
enemy_projectile enters player cell       → PLAYER_HIT
player enters XP_gem cell                 → COLLECT_XP, XP += value
player enters health_pack cell            → COLLECT_HP, HP += value
player.HP <= 0                            → GAME_OVER
level_up threshold reached                → LEVEL_UP, upgrade choice

# Upgrades modify stats:
upgrade_damage      → player.damage *= 1.2
upgrade_speed       → player.speed *= 1.1
upgrade_hp          → player.max_hp += 20
upgrade_regen       → player.hp_regen += 1
upgrade_multishot   → projectile_count += 1
upgrade_area        → melee_range *= 1.3
# etc.
```

---

## Event Vocabulary

### Atomic events — high volume

```
# Player movement (every tick)
MOVE_PLAYER (x, y)

# Enemy movement (every tick, per enemy — this is the volume problem)
MOVE_ENEMY [id] (x, y)       # potentially 100+ per tick

# Combat — frequent
PLAYER_ATTACK [type]          # melee swing or projectile fired
ENEMY_HIT [enemy_id] [damage]
ENEMY_KILL [enemy_id] [type] @(x, y)
PLAYER_HIT [source_id] [damage]

# Collection — frequent
COLLECT_XP [value] @(x, y)
COLLECT_HP [value]
COLLECT_BUFF [type]
```

### Atomic events — low volume

```
# Wave structure
WAVE_START [n]
WAVE_END [n]
ENEMY_SPAWN [type] [count] @(edge)

# Progression
LEVEL_UP [level]
UPGRADE_CHOICE [opt_a] [opt_b] [opt_c]
UPGRADE_SELECTED [choice]

# Player state changes
PLAYER_DEATH
GAME_OVER [wave_reached] [score]
HP_CRITICAL                    # HP below threshold — marks danger moments
```

### The volume problem

This is where survivor diverges from Snake and Pac-Man. At peak, a single tick might produce:

```
1 player move + 80 enemy moves + 5 hits + 3 kills + 10 XP collections = ~100 events
```

Per-enemy movement is overwhelming and mostly uninteresting (they all walk toward you). Options:

**Option A: Drop enemy movement entirely.** Only emit enemy positions on spawns, hits, and kills. The model infers "they walk toward the player" from the pattern of where hits occur.

**Option B: Aggregate.** Instead of 80 individual moves, emit enemy density: `ENEMY_DENSITY quadrant_NE:12 quadrant_NW:8 quadrant_SE:15 quadrant_SW:5`. Lossy but compact.

**Option C: Salience filter.** Only emit movement for enemies within threat range of the player (distance < N). Distant enemies are noise.

**Option D: Sample.** Emit movement for a random subset of enemies each tick.

**Recommendation: Option A + C hybrid.** No routine enemy movement. Emit enemy positions only on spawn, when entering threat range, on hit, and on kill. The model sees enemies "appear" near the player (enter threat range), then get hit or hit the player. The approach/retreat dynamic is captured without per-tick tracking of every enemy.

### Snapshot content

```
PLAYER (x, y) HP [current/max] LVL [n]
BUILD [ability_list]
WAVE [n] ENEMIES_ALIVE [count]
ENEMY_DENSITY [NE:n NW:n SE:n SW:n]   # or nearest-enemy distances
SCORE [n] XP [current/threshold]
```

Snapshots are critical here because state is complex. Frequency: every wave start + every N ticks within a wave.

---

## Expected Play Styles / Archetypes

### Berserker
- Moves toward enemies, not away
- Builds melee damage, area, HP, regen
- Event signature: high ENEMY_KILL rate, high PLAYER_HIT rate, low distance to nearest enemy
- Upgrade choices: damage, area, HP

### Sniper / Kiter
- Maintains maximum distance from enemies
- Builds ranged damage, projectile speed, multishot
- Event signature: kills at high range, low PLAYER_HIT rate, consistent retreat movement
- Upgrade choices: damage, range, projectile count

### Run-and-Gun
- Constantly moving, circling the arena
- Builds speed, attack rate, pickup radius
- Event signature: high movement variance, kills spread across arena, medium distance maintenance
- Upgrade choices: speed, attack rate, XP magnet

### Tank
- Stands ground, absorbs hits, outlasts waves
- Builds HP, regen, armor, thorns
- Event signature: low movement, high PLAYER_HIT count but stable HP, slow kill rate
- Upgrade choices: HP, regen, armor, thorns

### Glass Cannon
- Extreme damage, zero survivability
- Event signature: very high kill rate early, frequent deaths/near-deaths, either dominates or dies fast
- Upgrade choices: all damage, no defensive stats

---

## Build Path as Grammar

The upgrade choices between waves are first-class tokens. The sequence of upgrades IS the build, and the build IS the archetype.

```
[UPGRADE damage] [UPGRADE damage] [UPGRADE area] → berserker build
[UPGRADE range] [UPGRADE multishot] [UPGRADE speed] → sniper build
```

The model should learn that build tokens predict future event patterns:
- After `[UPGRADE area]`, expect more `ENEMY_KILL` events at close range
- After `[UPGRADE speed]`, expect higher movement variance

This is a strong test of conditional learning — the upgrade event changes the distribution of all future events.

---

## Tokenization Challenges

### Entity scale
Hundreds of enemies. Can't track individually. Need aggregation strategies (density, nearest-K, threat-range filtering).

### Continuous damage
Enemies and player take partial damage across multiple hits. Do we emit every damage tick or only kills and HP thresholds? Probably thresholds: `HP_75`, `HP_50`, `HP_25`, `HP_CRITICAL` for both player and significant enemies (bosses).

### Build combinatorics
If there are 15 possible upgrades and you pick 10 per run, that's a huge space. The token vocabulary for upgrades is manageable, but the model must learn interactions between upgrades — `multishot + damage` is multiplicative, not additive.

### Session length
A full 20-minute run at 10 ticks/second = 12,000 ticks. Even with aggressive filtering, sequences will be long. May need hierarchical tokenization: per-wave summaries as macro-tokens, detailed events within each wave.

### Between-wave decisions
The upgrade choice screen is a completely different modality — a menu selection, not spatial gameplay. It's crucial data (defines the build) but structurally unlike everything else. Treat it as a special event type with its own sub-grammar.

---

## Agents for Data Generation

### Random mover
Random movement, random upgrade choices. Dies early. Provides baseline noise.

### Berserker bot
Always moves toward nearest enemy. Prioritizes melee/damage/HP upgrades.

### Kiter bot
Always moves away from nearest enemy (maintaining fixed distance). Prioritizes ranged/speed upgrades.

### Optimal bot
A* pathfinding to maximize kill rate while maintaining safe distance. Picks upgrades by expected value. Produces "ideal" traces.

### Mixed / human-like
Switches between aggression and retreat based on HP threshold. Picks upgrades semi-randomly with bias toward a chosen archetype. Produces realistic variance.

---

## Open Questions

- **Discretization**: If the real game uses continuous positions, what grid resolution? Too fine = huge position vocab. Too coarse = loses spatial precision.
- **Auto-attack modeling**: Attacks happen on cooldown. Is each attack an explicit event, or do we only record hits? If auto-attack, the timing is a function of attack_rate stat, which changes with upgrades.
- **Boss fights**: Boss waves are qualitatively different (single hard enemy vs. swarm). Separate event vocabulary? Or same events, model learns the difference?
- **Run identity**: Each run is a full episode (many waves). Runs are independent. But do we ever model cross-run learning (player improves over sessions)?
