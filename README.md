# Syncoria demos

Free demo versions of the Syncoria web apps sold on Etsy. Demos only: nothing is saved, and the full apps are never in this repository.

Each folder is one Vercel project (Settings > Git > connect this repo, Root Directory = the folder, Framework Preset = Other):

| Folder | Vercel project | Live demo |
|---|---|---|
| `glow-era/` | glow-era-test | https://glow-era-test.vercel.app |
| `second-brain-quest/` | second-brain-quest-vercel-demo-2 | https://second-brain-quest-vercel-demo-2.vercel.app |
| `classly/` | classly-demo-six | https://classly-demo-six.vercel.app |
| `life-money-os/` | life-money-os-demo | https://life-money-os-demo.vercel.app |
| `penny-garden/` | penny-garden-demo | https://penny-garden-demo.vercel.app |
| `pastel-pop-planner/` | pastel-pop-planner-demo (to create) | https://pastel-pop-planner-demo.vercel.app |

A push to `main` redeploys every connected demo whose folder changed.

## Pinterest tracking
Add `?src=pinterest` to a demo link (for example `https://glow-era-test.vercel.app/?src=pinterest`). The demo then shows coupon **SYNCOPIN** instead of **SYNCOTEST** (and Second Brain Quest's buy link pre-fills SYNCOPIN). The choice is kept for the browser tab, so it survives a reload. On Etsy, sales with SYNCOPIN = buyers who came from Pinterest through a demo.

## Pastel Pop Planner demo links
Theme: `?theme=daffodil|candy|skies|pool|night`. Etsy listing for the buy button: `?l=LISTING_ID` (until the default link in `pastel-pop-planner/index.html` is set to the real listing).
