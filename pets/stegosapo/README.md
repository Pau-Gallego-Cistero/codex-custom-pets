# Stegosapo

<p align="center">
  <img src="../../assets/stegosapo.png" height="120" alt="Stegosapo jumping animation">
</p>

A prehistoric hybrid: half **toad**, half **stegosaurus**, with the plated back and spiky tail of a dinosaur and the legs of a frog. Instead of walking, it crosses your editor in long leaps: it crouches, launches itself forward, glides through the air and lands with a soft bounce. When it is resting, it breathes calmly.

---

## 🎞️ Animations

| Action | What it does | Frames |
| :--- | :--- | :---: |
| `idle` | Stands still, breathing gently | 6 |
| `running-right` / `running-left` | Crosses the screen in long jumps: crouch, take-off, flight, landing and recovery | 8 / 8 |
| `waving` | Greets you with a short breath | 4 |
| `jumping` | Jumps on the spot and lands again | 5 |
| `failed` | Crouches against the ground and rests | 8 |
| `waiting` | Shown while Codex waits for your input | 6 |
| `running` | Shown while Codex is working | 6 |
| `review` | Shown while Codex reviews changes | 6 |

---

## 📂 Files

| File | Description |
| :--- | :--- |
| `pet.json` | Pet definition used by the Codex Pet extension (shown at 1.5× scale). |
| `spritesheet.webp` | Spritesheet: 8 × 11 grid of 192 × 208 px cells. |
| `generator_stegosapo.py` | Python script that removes the background from the reference images and builds `spritesheet.webp`. |
| `stegosapo.jpg` | Reference artwork for the resting pose. |
| `Stegosapo_jump.jpg` | Reference artwork for the jump. |
| `stegosapo_landing.jpg` | Reference artwork for the landing. |

---

## ⚙️ Installation

Copy this folder into the Codex Pet extension's pets directory and select **Stegosapo** in the extension. See the [main README](../../README.md#installation) for the full step-by-step setup.
