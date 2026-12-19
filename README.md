# CursorRacing track assets

Public, static delivery for large track models used by the CursorRacing browser game. Source copies and model credits
remain in [`notparthyt/cursorracing`](https://github.com/notparthyt/cursorracing).

GitHub Pages serves the files from the same `notparthyt.github.io` origin as the game, avoiding cross-origin model
requests. The site build checks out the GLBs through Git LFS and deploys only the files in `site/`.

Files:

- `nurburgring_nordschleife.glb` — original CursorRacing scan; credited in the source repository.
- `cota.glb` — Circuit of the Americas 2012 layout by Dave Love (Tyler_Dave), CC BY 4.0; source and attribution are in the CursorRacing repository.
- `nurburgring_gp_2016.glb` — Nürburgring GP 2016 layout by Dave Love (Tyler_Dave), CC BY 4.0; source and attribution are in the CursorRacing repository.
- `shanghai_blckbox_2021.glb` — third-party track conversion; see the source repository's `CREDITS.md`.

Car models:

- `redbull22.glb`, `redbull22-LOD1.glb`, `redbull22-LOD1-textured-optimized.glb` are RB22 player and opponent detail levels; see `CREDITS.md` in the source repository.
- `amg-gt3-evo.glb` is the Mercedes-AMG GT3 Red Bull Racing model by VTX, CC BY-NC-SA 4.0; see `CREDITS.md` in the source repository.
