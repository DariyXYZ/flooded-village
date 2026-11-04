<div align="center">

# 浸水村 · Flooded Village

**A one-bit boat game about a drowned Japanese village.**
Collect drifting logs, keep your little boat afloat, rebuild the broken dam.

### [▶ Play in the browser](https://dariyxyz.github.io/flooded-village/)

![Flooded Village — halftone view of the village, logs and the marsh shore](docs/preview.png)

</div>

---

## The game

The dam has burst. A village of long-roofed houses stands half under water, and the lake is full of timber.

- **Collect logs.** Drive over a log to pull it on deck. Every log makes the boat slower and wobblier.
- **Don't overload.** Five logs is the limit. The sixth one tips the boat over and spills the whole cargo back into the water.
- **Rebuild the dam.** Bring the logs to the breach in the west. The current near the dam pushes hard, so you have to fight your way in. Each log you unload joins the stack.
- **Earn coins.** Every log you unload pays 100–150 coins. The counter over the dam shows how many logs are in.
- **Upgrade the boat.** Sail to the little shop with the pennant and press `S`. Three ticket-shaped upgrades: cargo chains (1200), bigger deck (1500), stronger engine (2400). Buying one tears the stub off the ticket.
- **Goal:** 100 logs on the dam.
- **After the water is gone** — wait a little. The boat has a secret, and the dry lakebed is yours to walk (`W` `A` `S` `D`).
- **Final fight.** Walk back to the shop and press `S`: it calls the houses. They stand up on dozens of tiny legs, crawl after you and shove you around. Get to the dam and press `S` again to break it. A wave runs across the lake, scatters the logs and carries the houses back home — and the game starts over in the same village. Coins and upgrades stay.

## Controls

| Key | Action |
|---|---|
| `W` | throttle |
| `A` / `D` | steer |
| `S` | brake · near the shop: open the shop · on legs: call the houses at the shop, break the dam |
| `E` | show your coins over the boat |
| in the shop: `A` / `D`, `W`, `S` | choose ticket, buy, close |
| mouse wheel | zoom |
| `F` | toggle camera follow |
| `R` | new village |
| `T` | halftone ↔ bayer |
| `[` `]` | halftone cell size |

Keys work in any keyboard layout. On a slow computer the game lowers its internal resolution by itself; `?q=0.5` in the URL forces it.

## How it's made

One `index.html`, [three.js](https://threejs.org) r160 from a CDN, no build step.

- **One-bit look.** The scene is rendered to an off-screen target, then a post shader cuts every object to three tones: white, a 45° halftone screen, and pure black. Objects also get black edge lines from a luminance check. Water and grass stay soft so thin lines don't flicker.
- **Hard black shadows.** A basic (unfiltered) shadow map that steps in whole texels as the camera moves, so shadow edges never crawl.
- **Generative village.** Houses spawn one by one in star, cross, branch and knot figures. Each new house pushes the others away like a magnet, crossing beams lock into rigid bodies, then the whole village freezes in place.
- **Water from signed distance fields.** Shoreline, puddles, the channel and rings around every house all come from SDFs inside one water shader. In the channel, streamlines of potential flow bend around the rocks.
- **Marsh shore.** About 20k instanced grass tufts in 10×10 chunks culled to the view, plus noisy boulders with patterns baked into vertex colours, sticks and pebbles.

## Run locally

```bash
git clone https://github.com/DariyXYZ/flooded-village.git
cd flooded-village
npx serve .        # or just open index.html
```

## For developers & AI agents

See [ARCHITECTURE.md](ARCHITECTURE.md) for how the game is built and the rules that keep it from breaking.
