# Tamil Open Dictionary

A freely-licensed, modern Tamil word dictionary built by Tamil speakers playing a word game.

## Structure

```
/dictionary
  tier-a.txt     — ~5k curated common words (hand-reviewed, CC0)
  tier-b.txt     — ~30k Wikipedia-derived words (CC-BY-SA 4.0)
  tier-c.txt     — crowdsourced, game-validated words (CC0)
/pending
  queue.json     — words awaiting human review (5+ unique player flags)
/metadata
  frequencies.json  — how often each word was submitted by players
  LAST_UPDATED      — date of last sync from game data
```

## Tiers

| Tier | Source | License | Size |
|------|--------|---------|------|
| A | Hand-curated from Tamil Wikipedia top words | CC0 | ~5k words |
| B | Tamil Wikipedia word list | CC-BY-SA 4.0 | ~30k words |
| C | Crowdsourced via gameplay, community-reviewed | CC0 | Growing |

## License

- **Tier A + C**: [CC0 1.0 Universal](LICENSE-CC0) — public domain, use freely in any project
- **Tier B**: CC-BY-SA 4.0 — derived from Tamil Wikipedia. Attribution: "Derived from Tamil Wikipedia, CC-BY-SA 4.0"

## How words get added

Players of the Tamil Jumbo word game at [secretword.in/tamil-jumbo](https://secretword.in/tamil-jumbo) submit Tamil words during gameplay. When a word is not in the dictionary, the player is asked: *"Was it a real Tamil word?"*

- Player confirms → word enters the pending queue
- 5+ unique players flag the same word → flagged for human review
- Tamil-speaking reviewers approve/reject → approved words land in Tier C

Updated weekly from game data.

## Attribution

Tier B word list derived from [tshrinivasan/tamil-wikipedia-word-list](https://github.com/tshrinivasan/tamil-wikipedia-word-list).

Tamil Unicode range: U+0B80–U+0BFF
