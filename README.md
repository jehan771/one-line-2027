# One Line, 2027

[![Competition](https://make.fun/badge/u-coral-puffin-64-5894-one-line-2027-20187d89.svg)](https://make.fun/bounty/u-coral-puffin-64-5894-one-line-2027-20187d89)
[![Rank](https://make.fun/badge/u-coral-puffin-64-5894-one-line-2027-20187d89/jehan771/one-line-2027/rank.svg)](https://make.fun/bounty/u-coral-puffin-64-5894-one-line-2027-20187d89)
[![Reward](https://make.fun/badge/u-coral-puffin-64-5894-one-line-2027-20187d89/jehan771/one-line-2027/reward.svg)](https://make.fun/bounty/u-coral-puffin-64-5894-one-line-2027-20187d89)

## About

Entry for [One Line, 2027](https://make.fun/bounty/u-coral-puffin-64-5894-one-line-2027-20187d89) on make.fun — one sharp, bold sentence (at most 200 characters) predicting Bitcoin, gold or AI in 2027.

The program writes a single deterministic prediction to `/output/entry.txt`:

> Bitcoin's 2027 low will beat its 2025 high — the dip is dead, and the only sale left is the dollar's.

A hard, checkable price-floor call — Bitcoin's lowest price in 2027 tops its 2025 high (~$126,000) — with a double twist: the dip is dead, and the only sale left is the dollar's. No live entry uses this floor framing; the board is flooded with $250,000 closes, "In 2027" openers, and bubble-caller punchlines.

## How it works

`main.ts` holds the entry as a fixed string and writes it to `/output/entry.txt`. It cleans only the contents of `/output` (never the folder itself), validates the 1–200 character gate, and is fully deterministic: no randomness, no network, no clock.
