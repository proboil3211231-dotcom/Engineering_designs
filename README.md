# Wall Breakers: Titan Serum

A 3D open-world action RPG that runs in the browser. Hunt giant Titans outside a walled town using grapple-based vertical-maneuver gear, complete missions, repel raids, and earn **titan serum** to transform into a giant yourself.

Built with [three.js](https://threejs.org/) in a single `index.html` file. No build step.

## Features

- Open world: walled town, forests, hills, and a 50 m wall you can climb and swing from
- Dual grapple hooks with rope-swing physics, aim assist, and a reticle that lights up when you can hook
- Combat: slash the glowing nape from behind for a one-hit kill; body hits only chip health
- Missions: Titan hunt, supply run, wall-breach raid, and a colossal boss. They loop with scaling difficulty
- Titan serum: earned from missions, raids, and kill milestones. Press `T` to transform for 45 seconds
- RPG progression: levels, XP, more HP, gas, and damage
- Fluffy swaying trees, falling and wind-blown leaves, flying birds, and fully animated hands, fingers and limbs
- Minimap, mission tracker, and touch controls for phones

## Controls

| Action | Desktop | Mobile |
| --- | --- | --- |
| Move | `W A S D` | Left joystick |
| Look | Mouse | Drag right side |
| Jump / reel in | `Space` | Jump button |
| Sprint / air boost | `Shift` | Boost button |
| Left / right hook | `Q` / `E` or right-click | Hook button |
| Slash | Left-click or `F` | Slash button |
| Titan serum | `T` | Serum button |

## Run locally

Open `index.html` in a modern browser. An internet connection is needed to load three.js from a CDN.

Or serve it:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Deploy on GitHub Pages

1. Push this repo to GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. The game goes live at `https://<your-username>.github.io/<repo-name>/`.

## Disclaimer

This is an unofficial, fan-inspired project. It uses original names, characters, and assets and is not affiliated with or endorsed by the creators or publishers of any anime or manga series.

## License

MIT. See [LICENSE](LICENSE).
