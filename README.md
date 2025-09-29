
# COSMOS Game Starter — PLUS

A teaching-first Phaser + Vite starter for Codespaces. Tutorial additions in code are marked with `// NEW`.

## Run in Codespaces
```bash
npm install
npm run dev -- --host --port 5173
```
Open the forwarded **5173** port → **Open in Browser**.

## What was added vs the basic starter?
1. **Scenes:** `Boot`, `Play`, and `UI` (overlay HUD) — see `src/scenes`.
2. **Physics movement:** Arrow/WASD controls, collisions with 4 corner blocks.
3. **Particles:** A lightweight starfield background.
4. **HUD:** Shows FPS and player position (toggle with `U`).
5. **Pause:** Press `P` to pause/resume the `Play` scene.
6. **Responsive scaling:** `Phaser.Scale.FIT` with auto-centering.

## Learning Recipes
### 1) Add a new obstacle
- Open `src/scenes/Play.js`
- Find the **walls** static group
- Add a new line like:
```js
this.walls.create(400, 200, "block"); // NEW: extra obstacle
```
- Save → the dev server hot-reloads.

### 2) Change player speed
- In `update()` of `Play.js` edit:
```js
const speed = 220; // NEW: try 300
```

### 3) Add a collectible
- In `create()`:
```js
this.gems = this.physics.add.group();
const gem = this.gems.create(480, 270, "playerDot"); // reuse dot texture
gem.setScale(0.6);
this.physics.add.overlap(this.player, this.gems, (player, g) => {
  g.destroy(); // collected!
});
```
- Mark lines with `// NEW` so you remember changes.

### 4) Create another Scene (e.g., MainMenu)
- Make `src/scenes/MainMenu.js`:
```js
import Phaser from "phaser";
export default class MainMenu extends Phaser.Scene {
  constructor(){ super("MainMenu"); }
  create(){
    this.add.text(260, 220, "Press ENTER to Play", { fontSize: "20px", color:"#fff" });
    this.input.keyboard.once("keydown-ENTER", () => this.scene.start("Play"));
  }
}
```
- Import & add to `scene: [...]` array in `src/main.js`.

### 5) Deploy to GitHub Pages
- In `vite.config.js`, set `base: "/<repo>/"`.
- Commit + push to `main` (workflow deploys automatically).

## Git tips (quick)
```bash
git checkout -b feature/hud-timer
# make edits
git add -A && git commit -m "feat: HUD timer"
git push -u origin feature/hud-timer
# open Pull Request on GitHub; merge to main when ready
```

Happy building! Press **U** to peek at runtime data while you experiment.
