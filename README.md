# Whiskers the Flying Cat — Drone Explorer

A kid-friendly interactive explorer for the weight–battery tradeoff of a small
quadcopter. Built to play with a 10-year-old who wanted to know "how many
batteries should we strap on?".

## What it does

Drag the sliders and watch flight time, total weight, and feasibility update
in real time. Two charts:

- **Flight time vs. number of batteries** — find the sweet spot.
- **Power vs. weight** — see *why* heavier drones aren't just a bit harder
  to fly.

The mascot, Whiskers, gets nervous as you approach the thrust limit and dizzy
when you go over.

## The model

Three rules:

1. Hover power scales as `P = k · W^1.5`.
2. Battery energy ∝ mass × energy density.
3. Flight time = energy ÷ power.

Anchored to a baseline DJI-class drone: 92 g body + 1 × 45 g battery = 18 min.

The math optimum is `n* = 2 × body_weight / battery_mass` — about 4 batteries
for our drone. But 4 batteries weighs 272 g, just past the 270 g thrust limit,
so the real sweet spot is 3 batteries. Lesson: design optima get clipped by
whichever constraint binds first.

A full writeup of the problem, the modeling assumptions, where the sweet spot
comes from, and what the model ignores is on the page itself, below the
explorer.

## Stack

Single static HTML file. Chart.js loaded from jsdelivr CDN. No build step.
Works on GitHub Pages, Netlify, Cloudflare Pages, or just opened locally.

## License

MIT — have at it.
