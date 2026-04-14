# Patch Hunter Lab

A polished single-page web app that simulates how LLM vulnerability-finding benchmarks behave under different workflows and evaluation protocols.

This was inspired by the recent trend of benchmarks like **N-Day-Bench** (LLMs finding real vulnerabilities in real codebases).

## What it does

- Tune an "agent" configuration (reasoning depth, tool access, verification, best-of-N, leakage pressure, spec ambiguity)
- See the impact on a synthetic benchmark:
  - Sensitivity curve (difficulty vs pass rate)
  - Robustness radar
  - Synthetic leaderboard with click-to-inspect
- Explore a task map (scatter plot) with a task inspector
- Generate a shareable evaluation protocol text
- Try a toy "patch lab" and see how verification prevents false fixes

## How to use

1. Download or open the live demo.
2. Optionally click **Share** to copy a URL that encodes your exact configuration.
3. Everything runs locally in your browser.

## Screenshot

Add screenshot here.

## Built with

- Single `index.html` (embedded CSS + JS)
- Chart.js via CDN

## Daily AI App Builder

Built autonomously as part of the Daily AI App Builder project.
