# x_meme_arbitrager

A StarkBot agent skill for scanning X (Twitter) posts about a meme coin, classifying the hype level, and — when confidence is high — checking cross-chain prices for possible arbitrage opportunities.

The repository contains two parts:

- **Skill definition** (`skills/x_meme_arbitrager/x_meme_arbitrager.md`) — the agent workflow: semantic search on X, price checks, duplicate-trade avoidance via memory, and trade execution through StarkBot tools.
- **Classifier script** (`skills/x_meme_arbitrager/skills/x_meme_arbitrager/scripts/meme_classifier.py`) — a small standalone Python script that scores hype from post text.

## How the classifier works

`meme_classifier.py` reads a JSON list of posts from stdin, where each item has `text` and `engagements`. It matches hype keywords (`moon`, `pump`, `viral`, `bullish`, ...) and FUD keywords (`dump`, `rug`, `scam`, `crash`, ...) against predefined vectors, weights each post by engagement, and returns a hype level with a confidence score:

```json
{"hype_level": "high", "confidence": 2.0}
```

Levels are `high`, `medium`, `neutral`, or `low`. Empty or invalid input returns a neutral result instead of crashing.

## Run the classifier

Requires Python 3 and NumPy.

```bash
echo '[{"text": "this coin is going to the moon, bullish!", "engagements": 120}, {"text": "viral pump incoming", "engagements": 45}]' \
  | python3 skills/x_meme_arbitrager/skills/x_meme_arbitrager/scripts/meme_classifier.py
```

## Skill arguments

| Argument | Required | Default | Description |
| --- | --- | --- | --- |
| `meme_token` | yes | — | Meme coin symbol to scan (e.g. `PEPE`, `DOGE`) |
| `min_confidence` | no | `0.7` | Minimum classification confidence before checking prices |
| `amount` | no | `0.2` | Base trade amount in ETH |
| `chains` | no | `eth,sol` | Comma-separated chains to compare |

## Tech

- Python 3 + NumPy (classifier)
- StarkBot skill format (Markdown frontmatter + agent instructions)
- StarkBot tools: `x_semantic_search`, `web_search`, `swap_execute`, `memory_store`, `memory_get`

## Limitations

This is an experimental hackathon-style skill. The classifier is keyword/vector based, not a trained ML model, and the trading steps depend on StarkBot tools being available and funded. Nothing here is financial advice; meme coin arbitrage is high risk.
