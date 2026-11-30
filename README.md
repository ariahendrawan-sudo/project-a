# project-a: Bounty Scout

Weekly agent that searches for paid open-source bounties (≥ US$10) on GitHub matching AI/ML, Computer Vision, GIS, IoT, and Python expertise, publishing a ranked report as an issue every Monday morning.

## How it works

1. `.github/workflows/weekly-bounty-scout.yml` runs every Monday at 07:47 WIB (or manually via *Actions → Run workflow*).
2. `bounty_scout/scout.py` searches open unassigned issues labeled with `💎 Bounty` (Algora), `bounty`, and `issuehunt`.
3. Issues are dropped if: they lack an amount, fall below `--min-amount`, are out of domain (no matching AI/ML/CV/GIS/IoT/Python keywords), are not owned by an organization, have fewer than `--min-stars` (default 500), or have "bounty" in the repository name (indicating a bounty farm).
4. Remaining issues are scored: domain fit, payout amount, Algora label bonus (escrowed funds), competition level, and freshness.
5. Top 20 along with a summary of filtered-out reasons are published as an issue labeled `bounty-scout`.

## Running locally

```bash
export GITHUB_TOKEN=ghp_...        # optional, raises rate limit
python -m bounty_scout.scout --min-amount 25 --top 10
python -m unittest discover -s tests -v
```

Customize `KEYWORDS` and `PENALTIES` in `bounty_scout/scout.py` to match your expertise.

## Limitations

This agent **searches and ranks** opportunities. Claiming bounties, submitting PRs, and receiving funds are done through your own account after reviewing the code.
