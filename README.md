[![make.fun · u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)
[![rank](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/shincanx/undervisited-radar-entry2/rank.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)
[![reward](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/shincanx/undervisited-radar-entry2/reward.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)

# Undervisited Radar: Rank the Next Roblox Breakout

Entry for the make.fun bounty
`u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4` ($500).
Second entry for this bounty — an ensemble forecaster that improves
on the first entry's logistic-only model
("Steady-Growth Breakout Radar", LOO mean 0.71).

## What it does

`main.py` (Python 3.13, standard library only, no network) reads one
JSON snapshot of Roblox game records and writes a ranked shortlist of
at most 10 eligible game ids (total visits under 25,000) that it
expects to pass 100,000 visits within the following 30 days.

The graded run mounts the snapshot as the single file in `/input`
(`<id>.in`) and expects the answer at `/output/<id>.out`. The program
also accepts the snapshot on stdin and writes the answer to stdout,
which is how it can be tried locally.

## Method

An ensemble of two breakout-probability models, both fitted on the 12
public practice snapshots (2,325 eligible games, 68 breakouts):

* **Logistic regression** on spike-resistant features: a Theil-Sen
  trend (one spike day cannot move it) shrunk towards zero when a game
  has few nonzero days, recent level (last-3 and last-7 day means),
  launch level for young games, favorites share, session length,
  days-to-100k at the current level, spike share, and interactions
  (level x trend, trend x week drift, launch x drift).
* **Gradient-boosted trees** (depth 3, 200 rounds, 5 seeds averaged)
  on the same 39 features, which learn the nonlinear structure the
  linear model misses — e.g. that one-day spikes never break out,
  and that a high favorites share matters much more for new launches
  (young games with favorites share 0.08–0.11 broke out 16% of the
  time in practice, vs 3% below 0.05).

The two models are combined by rank (1 part logistic, 3 parts
boosted trees). The number of picks is chosen to maximise the
expected nDCG score under the averaged breakout probabilities, so
quiet weeks get few picks (each wrong pick dilutes the score) and
viral weeks get the full 10. In the weakest weeks — platform drift
below -0.015, where nothing ever broke out in practice — the answer
is the empty list, the only answer that scores when nothing breaks
out.

## Local verification

Leave-one-snapshot-out on the 12 practice snapshots (each snapshot
scored by a model that never saw it):

* mean score **0.79** (first entry: 0.71), 10/12 pass at the 0.4 bar,
  10/12 pass at 0.6 (first entry: 8/12), all three no-breakout weeks
  answered with the empty list.
* With the final model fitted on all 12 snapshots, all 13 public
  examples pass the kit's official checker (dev total 100/100).
* Runs in ~0.2 s per snapshot (cap: 2 s), deterministic
  byte-for-byte across runs.

## Files

* `main.py` — the program (fitted weights and trees included).
* `prompt.txt` — the build instructions this entry was built from.
* `LICENSE` — MIT.
