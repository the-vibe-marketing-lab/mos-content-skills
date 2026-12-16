# Upstream

| | |
|---|---|
| Source | https://github.com/blader/humanizer |
| Version | 5.0.0 |
| Commit | a7d8ee075f06e624024beac0d4485b179a5e16ab |
| License | MIT (Siqi Chen), copied to `LICENSE` |

`references/humanizer.md` is upstream's `SKILL.md`, byte for byte. Do not edit it here: put
MarketingOS rules in this skill's own `SKILL.md`, so an update stays a clean file replacement.

## Updating

```bash
python3 scripts/sync_upstream.py            # latest main
python3 scripts/sync_upstream.py --ref <sha-or-tag>
```

The script refreshes `references/humanizer.md` and `LICENSE` and rewrites the table above.
Read the diff before committing: everyone who installs mos-content-skills receives it. Then:

1. Check every upstream rule and section number (§) that `SKILL.md` and the two digests mention still
   says what they claim. Version 5 reversed the rule on adding facts and dropped the named modes.
2. Update the `mos-copywriting` skill (mos-copywriting-skills repo) to the same commit. It carries
   its own copy so it works without this pack.

To see whether a newer version exists, compare this with the commit above:

```bash
git ls-remote https://github.com/blader/humanizer HEAD
```

## Other references (digests, not vendored copies)

| File | Source | Licence | Retrieved |
|---|---|---|---|
| `references/wikipedia-signs-of-ai-writing.md` | https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing | CC BY-SA 4.0 | 2026-10-20 |
| `references/storyscope-narrative-tells.md` | https://arxiv.org/abs/2604.03136 · https://github.com/jenna-russell/storyscope (b82d935) | MIT (code) | 2026-10-20 |

Both are written in our own words for brand content and are not touched by
`sync_upstream.py`. The Wikipedia page changes often: re-read it every few months and update the
digest by hand when new web-relevant tells appear.
