# 🐆 Snow Leopardshark

<p align="center">
  <img src="../../assets/snow-leopardshark.png" height="80" alt="Snow Leopardshark walking animation">
</p>

A hybrid companion: a **snow leopard cub** from the high mountains with an aerodynamic **shark dorsal fin** on its back. It prowls across your editor with moving paws, its long spotted tail swaying behind it.

---

## 🎞️ Animations

| Action | When it plays | Frames (standard / seamless) |
| :--- | :--- | :---: |
| `idle` | Stands still, breathing gently | 6 / 8 |
| `running-right` / `running-left` | Walks from side to side | 8 / 8 |
| `waving` | Greets you | 4 / 6 |
| `jumping` | Short pounce | 5 / 7 |
| `failed` | Reaction when a task fails | 8 / 8 |
| `waiting` | Shown while Codex waits for your input | 6 / 6 |
| `running` | Shown while Codex is working | 6 / 8 |
| `review` | Shown while Codex reviews changes | 6 / 6 |

---

## 📂 Files

| File | Description |
| :--- | :--- |
| `pet.json` | Pet definition used by the Codex Pet extension (standard spritesheet). |
| `spritesheet.png` | Standard spritesheet: 8 × 9 grid of 192 × 208 px cells. |
| `nonstandard-seamless/spritesheet-seamless.webp` | Extended spritesheet with more frames per animation for smoother motion. |
| `nonstandard-seamless/spritesheet-seamless.json` | Frame count, speed (fps) and looping for each animation of the seamless spritesheet. |
| `leopard_shark.jpg` | Reference artwork used to design the pet. |

---

## ⚙️ Installation

Copy this folder into the Codex Pet extension's pets directory and select **Snow Leopard** in the extension. See the [main README](../../README.md#installation) for the full step-by-step setup.
