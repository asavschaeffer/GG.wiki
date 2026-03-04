# Transformer

The model that learns the game's grammar by predicting what event comes next.

---

## Starting Point: microgpt.py

Karpathy's microgpt is the reference implementation — a complete GPT in pure Python with autograd. Current config:

```
n_layer    = 1       # single transformer block
n_embd     = 16      # embedding dimension
block_size = 16      # context window
n_head     = 4       # attention heads
head_dim   = 4       # derived (n_embd / n_head)
```

Differences from GPT-2: RMSNorm instead of LayerNorm, no biases, ReLU instead of GeLU.

This trains on character-level name prediction. We're replacing the data pipeline, not the architecture (initially).

---

## What Changes

### Vocabulary

microgpt uses character tokens (~27 chars + BOS). Game event tokens will be larger — likely 50-200 depending on the game and tokenization approach. This affects:

- `wte` embedding table size (vocab_size x n_embd)
- `lm_head` output projection size
- Total parameter count

### Sequence structure

Names are short (~5-15 chars), independent sequences. Game traces are:

- Longer (hundreds to thousands of events per episode)
- Structured (tick boundaries, snapshots, causal chains)
- Hierarchical (ticks contain events, episodes contain ticks)

This may require:

- Larger context window (block_size >> 16)
- More layers to capture hierarchical structure
- Positional encoding that respects tick boundaries

### Scale

Pure Python autograd is fine for proof of concept. For real training:

- PyTorch / JAX for GPU acceleration
- Larger models (more layers, wider embeddings)
- Batch training instead of single-document SGD

**Phase 1**: Stay in microgpt. Prove the concept works at toy scale.
**Phase 2**: Port to PyTorch. Scale up.

---

## Architecture Decisions

### Positional encoding

microgpt uses learned absolute position embeddings. Options:

- **Absolute learned** (current): Simple, but position 0 in episode 1 and position 0 in episode 2 share the same embedding. Fine if all episodes start the same way.
- **Rotary (RoPE)**: Relative positions. Better for variable-length sequences. More complex to implement from scratch.
- **Tick-aware**: Separate embeddings for tick number and position-within-tick. Encodes the temporal hierarchy.

Start with absolute learned. Revisit if the model struggles with long sequences.

### Attention pattern

Standard causal (left-to-right) attention. Each token attends to all previous tokens in the context window.

Potential refinements:

- **Snapshot attention**: Tokens always attend to the most recent snapshot, even if it's outside the normal window. (Requires architectural modification.)
- **Tick-local attention**: Within a tick, tokens attend to each other bidirectionally (simultaneous events). Between ticks, causal only.
- **Sliding window + global**: Local attention for recent events, global attention for snapshots.

Start with standard causal. These are optimizations for when it works but not well enough.

### Loss function

Cross-entropy on next-token prediction, same as microgpt. All tokens weighted equally.

Possible refinements:

- **Weighted loss**: Higher weight on high-salience events (collisions, deaths) vs. movement tokens. Forces the model to prioritize rule learning over trajectory prediction.
- **Masked loss**: Don't compute loss on snapshot tokens (they're deterministic). Only predict deltas and events.
- **Auxiliary losses**: Predict game-over probability, current score, buff state as side objectives.

Start with uniform cross-entropy. Add weighting if the model learns movement but not rules.

---

## Training

### Data

- Episodes from game agents (random, heuristic, mixed)
- Each episode tokenized into a sequence
- Short episodes can be packed into a single training sequence: `[BOS] episode1 [EOS] [BOS] episode2 [EOS] ...`

### Curriculum

Possible progression:

1. Train on random agent data (learn physics — movement, walls, collisions)
2. Add heuristic agent data (learn strategies — food-seeking, enemy-avoidance)
3. Add mixed data (learn to distinguish play styles)

Or just train on everything at once and let the model sort it out.

### Hyperparameters

| Parameter     | microgpt | Snake PoC (Actual) | Notes                             |
| ------------- | -------- | ------------------ | --------------------------------- |
| vocab_size    | ~27      | 74                 | Game events vs characters         |
| n_layer       | 1        | 2                  | Need hierarchy for tick structure |
| n_embd        | 16       | 32                 | Larger vocab needs more capacity  |
| block_size    | 16       | 64                 | Game episodes are longer          |
| n_head        | 4        | 4                  | Attention heads                   |
| head_dim      | 4        | 8                  | n_embd / n_head                   |
| parameters    | ~1.2K    | ~31K               | Total trainable params            |
| learning_rate | 0.01     | 0.001              | Adam optimizer                    |
| num_steps     | 1000     | 5000               | Training iterations               |

**Training Data:** 200 episodes from mixed agents (40% Random, 40% Greedy, 20% WallFollower)

**Results:**

- Loss: 4.47 → 0.25 (random baseline: ln(74) ≈ 4.3)
- Physical validity: 95%
- Rule validity: 100%
- Structural validity: 45%\* — low due to 64-token context limit causing mid-sequence truncation

---

## Inference / Sampling

### Generating game traces

Same as microgpt inference: sample from the predicted distribution, feed back as next input.

```
[BOS] → sample → [INPUT_R] → sample → [MOVE] → sample → [PLAYER] → ...
```

Temperature controls diversity:

- Low temp → most likely continuation (stereotyped play)
- High temp → diverse but potentially invalid sequences

### Validity checking

A sampled trace is "valid" if:

- Structural tokens appear in correct order ([TICK] separates events, [SNAP] contains state)
- Movement respects grid boundaries
- Collision events match entity positions
- Rule effects follow from their triggers (collect → score, collide enemy → death)

Validity rate at temperature T is a key metric.

### Conditional generation

Seed the model with a partial trace and let it continue:

- Seed with aggressive play → does it continue aggressively?
- Seed with a snapshot near an enemy → does it predict danger?
- Seed with buff activation → does it predict enemy hunting?

This tests whether the model has learned conditional rules and behavioral patterns.

---

## Open Questions

- **Multi-game models**: Can one transformer learn grammars for multiple games simultaneously? Would it discover shared structure (all games have movement, all games have death)?
- **Attention analysis**: Which heads learn which aspects of the grammar? (Movement patterns, rule triggers, temporal dependencies)
- **Scaling laws**: How does loss scale with model size, vocab size, and episode length? Is there a phase transition where rules "click"?
- **Comparison to microgpt baseline**: Train microgpt on raw game state strings (not structured tokens). How much does structured tokenization help vs. letting the model figure it out from characters?
