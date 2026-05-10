# Whiskers the Flying Cat — Drone Explorer

A kid-friendly interactive explorer for the weight–battery tradeoff of a small
quadcopter. Built to play with a 10-year-old who wanted to know "how many
batteries should we strap on?".

**[Try it live](#)** — replace this link after enabling GitHub Pages.

## What it does

Drag the sliders and watch flight time, total weight, and feasibility update
in real time. Two charts show:

- **Flight time vs. number of batteries** — find the sweet spot.
- **Power vs. weight** — see why heavier drones aren't just *a bit* harder
  to fly. The mascot, Whiskers, gets nervous as you approach the thrust limit
  and dizzy when you go over.

## The model

Power required scales as `P = k · W^1.5`. Energy stored is proportional to
battery mass × energy density. Flight time = energy ÷ power.

Anchored to a baseline DJI-class drone: 92 g body + 1 × 45 g battery = 18 min.

## Stack

Single static HTML file. Chart.js loaded from jsdelivr CDN. No build step.
Works on GitHub Pages, Netlify, Cloudflare Pages, or just opened locally.

## License

MIT — have at it.
