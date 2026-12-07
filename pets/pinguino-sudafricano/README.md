# 🐧 African Penguin (Pingüino sudafricano)

<p align="center">
  <img src="../../assets/african-penguin.png" height="120" alt="African Penguin walking animation">
</p>

A realistic **African penguin** (*Spheniscus demersus*), the species found on the coasts of South Africa and Namibia. It waddles across your editor, flaps its flippers and, every now and then, slips and slides on its belly.

---

## 🎞️ Animations

| Action | What it does | Frames (standard / seamless) |
| :--- | :--- | :---: |
| `idle` | Stands still, breathing gently | 6 / 6 |
| `running-right` / `running-left` | Waddles from side to side | 8 / 8 |
| `waving` | Raises a flipper to greet you | 4 / 6 |
| `jumping` | Gets startled, slips and belly-slides before standing up again | 5 / 26 |
| `failed` | Reaction when a task fails | 8 / 6 |
| `waiting` | Shown while Codex waits for your input | 6 / 6 |
| `running` | Flaps its flippers while Codex is working | 6 / 6 |
| `review` | Shown while Codex reviews changes | 6 / 6 |

---

## 📂 Files

| File | Description |
| :--- | :--- |
| `pet.json` | Pet definition used by the Codex Pet extension (standard spritesheet). |
| `spritesheet.png` | Standard spritesheet: 8 × 9 grid of 192 × 208 px cells. |
| `nonstandard-seamless/spritesheet-seamless.webp` | Extended spritesheet with more frames per animation (up to 26 for the belly slide) for smoother motion. |
| `nonstandard-seamless/spritesheet-seamless.json` | Frame count, speed (fps) and looping for each animation of the seamless spritesheet. |

---

## ⚙️ Installation

Copy this folder into the Codex Pet extension's pets directory and select **Pinguino sudafricano** in the extension. See the [main README](../../README.md#installation) for the full step-by-step setup.
