# Tokenization

The layer that converts an event stream into integer sequences for the transformer. This is where most design decisions live and where most things can go wrong.

---

## The Problem

Events are structured records with types, entities, positions, and payloads. Tokens are integers. The mapping between them determines what the model can learn, how efficiently it learns, and whether the output is interpretable.

---

## Approach Spectrum

### 1. Pure Facts (State Snapshots)

Every tick, emit the full game state as a token sequence.

```
[TICK] [PLAYER 3 4] [ENEMY 7 2] [COIN 1 5] [COIN 4 6] [SCORE 3] [BUFF OFF] [TICK] ...
```

Each bracketed unit is one or more tokens. Positions, scores, entity states — everything, every tick.

**Pros:**

- Complete information at every point in the sequence
- Model never needs to reconstruct state from history
- Simple to implement

**Cons:**

- Massive redundancy — most state doesn't change per tick
- Sequence length explodes with entity count
- Signal (meaningful events) buried in noise (unchanged state)
- Model wastes capacity learning "things stay the same"

**When this makes sense:** Very small state spaces. Fully observable board games (chess positions). Cases where state is already compact.

---

### 2. Pure Deltas (Change Only)

Only emit what changed since the last tick.

```
[MOVE player R] [MOVE enemy.0 L]
[MOVE player R] [COLLECT coin@4,6] [SCORE +1]
[MOVE player R] [COLLIDE enemy.0] [DEATH]
```

**Pros:**

- Compact — sequence length proportional to activity, not state size
- Every token is meaningful
- Natural fit for the premise ("invariance = absence of tokens")

**Cons:**

- Model must implicitly track state across the full sequence to know what's where
- Long-range dependencies become critical (where WAS the enemy?)
- Errors compound — one misunderstood event corrupts the implicit state
- Context window limits become hard constraints on state reconstruction

**When this makes sense:** Games with sparse events relative to state size. Simple state that's easy to track. Short episodes.

---

### 3. Hybrid: Keyframes + Deltas

Periodic full-state snapshots with delta events between them.

```
[SNAPSHOT player@3,4 enemy@7,2 coins:5 buff:off]
  [MOVE player R] [MOVE enemy.0 L]
  [MOVE player R] [COLLECT coin] [SCORE +1]
  [MOVE player R]
[SNAPSHOT player@6,4 enemy@4,2 coins:4 buff:off]
  [MOVE player R] [COLLIDE enemy.0] [DEATH]
```

**Pros:**

- Bounded state reconstruction — model never needs to look back further than the last snapshot
- Natural "working memory refresh" — attention can anchor on snapshots
- Snapshot frequency is a tunable knob

**Cons:**

- Snapshot tokens are "dead" tokens from a prediction standpoint — they're deterministic given the deltas
- Adds complexity to the tokenizer
- Optimal snapshot frequency is game-dependent

**Snapshot frequency as hyperparameter:**

- Every tick → degenerates to pure facts
- Never → degenerates to pure deltas
- Every N ticks → the sweet spot, but what N?
- On phase transitions → snapshots at meaningful boundaries (after death, after buff, after level change)

**Proposed starting point:** Snapshot every N ticks AND on every rule-effect event. N = 16 (one context window's worth of deltas).

---

### 4. Emergent / Learned Tokenization

Don't hand-design the vocabulary. Let it emerge.

**BPE on event strings:** Represent events as character strings, run byte-pair encoding. Frequent event combinations merge into single tokens automatically.

```
Raw:    [MOVE R] [MOVE R] [MOVE R] [COLLECT]
BPE:    [MOVE_R_x3_COLLECT]    ← learned compound token
```

**VQ-VAE on state:** Encode game state frames with a vector quantizer. The codebook entries become tokens. Fully learned, no hand-engineering.

**Pros:**

- No assumptions about what's meaningful
- Compression adapts to the actual data distribution
- Could discover structure humans wouldn't think to encode

**Cons:**

- Loses interpretability — tokens become opaque
- Harder to evaluate ("does this sequence obey the rules?" requires decoding)
- Requires a pre-training phase to build the vocabulary
- Conflicts with the Wittgensteinian premise — language-games need readable language

**Assessment:** Interesting for comparison, but interpretability is a core goal. Use as a benchmark, not the primary approach.

---

### 5. Co-occurrence Compression

A middle ground: start with hand-designed atomic tokens, then merge frequently co-occurring sequences post-hoc.

```
Phase 1: Atomic tokens
  [INPUT R] [PLAYER MOVE 4 4] [COIN REMOVE 4 4] [SCORE +1]

Phase 2: Identify co-occurrences
  "PLAYER MOVE to coin position" + "COIN REMOVE" + "SCORE +1" always co-occur

Phase 3: Compound token
  [COLLECT@4,4]   ← replaces the 4-token sequence
```

**Pros:**

- Starts interpretable, stays interpretable
- Compression is grounded in game semantics (co-occurring events ARE the same event)
- Vocabulary grows organically from data
- Directly implements the premise's "frequently co-occurring transitions may be merged"

**Cons:**

- Requires enough data to identify stable co-occurrences
- Compound tokens may mask internal structure the model could learn from
- Need a threshold for "frequent enough to merge"

**This is probably the right starting approach.**

---

## Token Vocabulary Design

### Structural tokens

```
[BOS]       Beginning of sequence (episode start)
[EOS]       End of sequence (episode end / game over)
[TICK]      Tick boundary (separates simultaneous events)
[SNAP]      Snapshot boundary
```

### Entity tokens

```
[PLAYER]    [ENEMY.0]   [COIN.3]    [WALL]    [BERRY.0]
```

### Action tokens

```
[INPUT_L]  [INPUT_R]  [INPUT_U]  [INPUT_D]  [INPUT_NONE]
```

### Position tokens

Two strategies:

**Absolute**: `[X3] [Y4]` — one token per coordinate value. Vocab grows with grid size.

**Relative**: `[DX+1] [DY0]` — relative to previous position. Bounded vocab, but requires tracking.

Start with **absolute** for simplicity. Relative is a refinement.

### Event tokens

```
[MOVE]      [COLLECT]    [COLLIDE]    [SPAWN]
[DIE]       [SCORE]      [BUFF_ON]    [BUFF_OFF]
[GROW]      [BLOCKED]    [REMOVE]
```

### Value tokens

```
[+1] [+5] [+10]    # score deltas
[V0] [V1] [V2]     # generic small values
```

---

## Snake PoC: Actual 74-Token Vocabulary

The Snake proof-of-concept uses exactly 74 tokens:

| Category        | Tokens                                                               | Count  |
| --------------- | -------------------------------------------------------------------- | ------ |
| **Structural**  | `BOS`, `EOS`, `TICK`, `SNAP`                                         | 4      |
| **Entity**      | `PLAYER`, `FOOD`, `WALL`                                             | 3      |
| **Direction**   | `DIR_U`, `DIR_D`, `DIR_L`, `DIR_R`                                   | 4      |
| **Input**       | `INPUT_U`, `INPUT_D`, `INPUT_L`, `INPUT_R`                           | 4      |
| **Position X**  | `X0`–`X9`                                                            | 10     |
| **Position Y**  | `Y0`–`Y9`                                                            | 10     |
| **Event Types** | `MOVE`, `EAT`, `GROW`, `DIE_WALL`, `DIE_SELF`, `FOOD_SPAWN`, `SCORE` | 7      |
| **Values**      | `V0`–`V10`                                                           | 11     |
| **Length**      | `LEN1`–`LEN20`, `LEN_LONG`                                           | 21     |
| **Total**       |                                                                      | **74** |

### Sample Token Sequence

```
BOS SNAP PLAYER X5 Y5 DIR_R LEN1 FOOD X8 Y6 SCORE V0
  TICK INPUT_L MOVE X4 Y5
  TICK INPUT_D MOVE X4 Y6
  TICK INPUT_D MOVE X4 Y7
  TICK INPUT_R MOVE X5 Y7
  TICK INPUT_R MOVE X6 Y7
  ...
```

The vocabulary covers structural markers, entities, positions, directions, event types, and values — everything needed to encode Snake gameplay as a discrete sequence.

---

## Encoding Examples

### Snake: "move right, eat food, grow"

**Pure facts:**

```
[SNAP] [PLAYER] [X5] [Y3] [LEN 4] [FOOD] [X6] [Y3] [SCORE 10]
[SNAP] [PLAYER] [X6] [Y3] [LEN 5] [FOOD] [X2] [Y7] [SCORE 11]
```

**Pure deltas:**

```
[INPUT_R] [MOVE] [PLAYER] [X6] [Y3] [COLLECT] [FOOD] [GROW] [+1] [SPAWN] [FOOD] [X2] [Y7]
```

**Hybrid:**

```
[SNAP] [PLAYER] [X5] [Y3] [LEN 4] [FOOD] [X6] [Y3] [SCORE 10]
[INPUT_R] [MOVE] [COLLECT] [GROW] [SPAWN] [FOOD] [X2] [Y7]
```

**Co-occurrence compressed:**

```
[SNAP] ...
[INPUT_R] [EAT_AND_GROW] [FOOD_RESPAWN] [X2] [Y7]
```

---

## Hyperparameters

| Parameter                     | Range     | Effect                             |
| ----------------------------- | --------- | ---------------------------------- |
| Salience threshold            | 0-4       | Filters which events become tokens |
| Snapshot frequency            | 1-∞ ticks | Facts vs. deltas balance           |
| Co-occurrence merge threshold | count     | When to create compound tokens     |
| Position encoding             | abs/rel   | Vocab size vs. tracking burden     |
| Max entity count              | int       | Bounds entity token vocab          |

---

## Open Questions

- **Ordering within a tick**: Fixed order (by entity type, then id)? Causal order? Random (to force the model to learn order-invariance)?
- **Variable-length episodes**: Pad? Pack multiple episodes? Truncate?
- **Vocab size ceiling**: At what point does the vocabulary become too large for the small transformer to learn? What's the scaling relationship?
- **Position encoding**: For games with large or continuous spaces, absolute position tokens blow up the vocab. Bucketing? Learned spatial embeddings separate from the token embedding?
- **Cross-game vocabulary**: Should different games share structural tokens ([TICK], [MOVE], [COLLIDE]) while having game-specific entity tokens? Or fully separate vocabs?

---

## Evaluation

A tokenization scheme is good if:

1. **Reconstructability**: The token sequence can reconstruct the game state at any point
2. **Compression**: Sequence length is proportional to meaningful activity, not time
3. **Learnability**: The transformer achieves low loss on next-token prediction
4. **Interpretability**: A human can read a token sequence and understand what happened
5. **Generativity**: Sampled token sequences describe plausible gameplay
