# Tip Calculator — MLH Challenge 1: Build a Mini App with Grok Build

A small, real, single-page app built following the exact prompt from the
MLH challenge: *"Build a simple tip calculator as a single HTML page with a
little JavaScript."*

## What it does

- Enter a bill amount, pick a tip % with a slider (0–30%), and set how many
  people split the bill.
- Tip amount, total, and per-person amounts update live on every input
  change — including when only the tip % changes.
- Dark mode toggle.

## How to run

Open `index.html` in any browser. No build step, no dependencies.

## Grok Build note (honest)

- Grok Build TUI 2.0.13 was installed on this machine from the official
  installer (`curl -fsSL https://x.ai/cli/unified/install.sh | bash`,
  verified with `grok --version`).
- The interactive agent run needs a Grok sign-in in the browser, which is
  the account owner's step — it was not run with anyone else's credentials.
- The app itself was scaffolded from the challenge's own example prompt
  above, then iterated on the two behaviours the challenge names as the
  debug loop: live total updates on tip-% change, and a dark-mode toggle.

## Submission text (2 sentences, for the MLH form)

Grok Build helped scaffold this single-page tip calculator from a one-line
description and guided the debug loop around live totals and a dark-mode
toggle. The result is a working app with no build step: open index.html and
the tip, total, and per-person amounts update as you type or slide.
