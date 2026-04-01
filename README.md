# BuddyBattle

PvP stat battles for Claude Code `/buddy` pets. Two IDs enter, one buddy wins.

**[Live Demo](https://shipitandpray.github.io/buddy-battle/)**

## How It Works

Enter two user IDs. Each ID deterministically generates a buddy using Mulberry32 PRNG — the same algorithm Claude Code uses for `/buddy`. The buddies then fight in turn-based combat using their 5 stats.

### Battle Stats

| Stat | Role in Battle |
|------|---------------|
| **DEBUGGING** | Accuracy — chance to land hits (50% base + stat/200) |
| **PATIENCE** | HP — health pool (stat x rarity multiplier x 3) |
| **CHAOS** | Critical hit chance (stat/200) and 2x damage |
| **WISDOM** | Defense — damage reduction (up to 33%) |
| **SNARK** | Attack power — base damage per hit |

### Rarity Multipliers

All stats are scaled by rarity. Higher rarity = stronger buddy.

| Rarity | Chance | Multiplier |
|--------|--------|-----------|
| Common | 60% | 1.0x |
| Uncommon | 25% | 1.1x |
| Rare | 10% | 1.2x |
| Epic | 4% | 1.3x |
| Legendary | 1% | 1.5x |

**Shiny** buddies (1% chance) get an additional +10% to all stats.

### Species

All 18 Claude Code buddy species are represented with unique ASCII sprites and attack verbs:

duck, goose, blob, cat, dragon, octopus, owl, penguin, turtle, snail, ghost, axolotl, capybara, cactus, robot, rabbit, mushroom, chonk

## Example Battles

Try these matchups:

- `claude` vs `karpathy` — [Fight!](https://shipitandpray.github.io/buddy-battle/?p1=claude&p2=karpathy)
- `alice` vs `bob` — [Fight!](https://shipitandpray.github.io/buddy-battle/?p1=alice&p2=bob)
- `shipitandpray` vs `anthropic` — [Fight!](https://shipitandpray.github.io/buddy-battle/?p1=shipitandpray&p2=anthropic)

## Deterministic Battles

Same two IDs will always produce the same battle result. The battle RNG is seeded from both user IDs combined (`hash(id1 + ':' + id2)`), making every matchup fully reproducible and shareable via URL.

## Share a Battle

Every battle generates a URL like:
```
https://shipitandpray.github.io/buddy-battle/?p1=username1&p2=username2
```

Send it to a friend. They'll see the exact same battle play out.

## Challenge Your Friends

1. Find your Claude Code user ID
2. Enter it as Player 1
3. Enter your friend's ID as Player 2
4. Hit FIGHT and share the result
5. Swap positions for the rematch — order matters!

## Features

- 18 species with unique ASCII sprites and attack verbs
- Turn-based combat with hit/miss, crits, and defense
- HP bar animations, floating damage numbers, sprite shake effects
- Sound effects (Web Audio API) with mute toggle
- Fully deterministic — same IDs = same fight every time
- URL-encoded battles for sharing
- Mobile responsive
- Single HTML file, zero dependencies

## License

MIT
