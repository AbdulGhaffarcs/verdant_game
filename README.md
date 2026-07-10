# Verdant — A Cozy Garden

A single-file browser game built for the Browser Game Challenge.

## How to run
Just open `index.html` in any modern browser. No install, no server, no login required.

## Core loop
- Click a seed in the bottom toolbar to select it, then click an empty plot to plant.
- Watch seeds grow through sprout → bud → bloom in real time.
- Click a bloomed flower to harvest it for Bloom Points (✨).
- Plant matching flowers next to each other — when they bloom together they trigger a
  **Cascade**: connecting light threads, a burst of sparkle particles, and a bonus payout.
- Weeds occasionally appear on empty plots — click to clear them (no penalty for leaving them, just wasted space).

## Seeds (6 total)
| Seed | Cost | Notes |
|---|---|---|
| Sunflower | free | reliable starter |
| Rose | 30 pts | mid-tier |
| Ember Blossom | 55 pts | grows faster at midday |
| Moonflower | 80 pts | grows faster at night |
| Frost Lily | 170 pts | extra-fast growth during rain |
| Crystal Bloom | 280 pts | top-tier, highest value |

## Extra systems
- **Garden Expansion** — spend points to unlock two more rows and grow your garden from 4x6 to a full 6x6.
- **Harvest combos** — harvesting blooms in quick succession (within 3s of each other) builds a streak multiplier up to x2.5.
- **Achievements (trophy icon)** — 17 permanent collectible badges tracked in a panel, separate from the rotating quest.
- **Garden Rank** — a title in the header (Seedling Tender -> Garden Keeper -> Bloom Whisperer -> Verdant Sage -> Legendary Gardener) that rises with lifetime points earned.
- **Rain showers** — a periodic weather event with visible falling rain that speeds up all growth (extra bonus for Frost Lilies) while it lasts.
- **Shooting stars** — a rare night-only event; click the star while it streaks across the sky for a bonus payout.
- **Twilight Biome** — unlocked once you reach the Verdant Sage rank (500 lifetime points). A cosmetic reskin: bioluminescent soil, glowing ambient particles, toggle it anytime from the header.
- **Living sky** — day/night cycle (~55s) with warm dawn and dusk color transitions, not just a flat day/night swap.

## Controls
- **Mouse:** click seed buttons, click plots to plant/harvest/clear weeds, click the trophy icon for achievements, the biome icon to toggle Twilight (once unlocked).
- **Keyboard:** Arrow keys move the cursor, Enter/Space acts on the selected plot,
  number keys 1-6 select seed types, H harvests all ready blooms at once.
- No drag controls anywhere.

## Visual style
Every plant — at every growth stage — and the weeds, locks, and shooting star are custom
hand-tuned SVG illustrations built from asymmetric bezier "petal" shapes (not perfect
symmetry, for an organic, illustrated feel), not emoji or stock art. Each of the 6 flower
species has its own distinct silhouette (radial sunflower with a golden-spiral seed
pattern, layered spiral rose, flame-like ember blossom, glowing star-petaled moonflower,
icy crystalline frost lily, and a faceted gem cluster for the Crystal Bloom).

## Tech
Single self-contained `index.html` — vanilla JS, CSS, inline SVG illustrations, Canvas
(particles/rain/sparkle shapes), and the Web Audio API for procedurally generated sound
effects. No external image assets, no build step, no dependencies beyond a Google Fonts
CDN link (page still loads and plays fully offline if that request fails).
