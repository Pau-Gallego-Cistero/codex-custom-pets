# Stegosapo

<p align="center">
  <img src="../../assets/stegosapo.png" height="80" alt="Stegosapo jumping animation">
</p>

A prehistoric hybrid: half **toad**, half **stegosaurus**, with the plated back and spiky tail of a dinosaur. It moves across your editor in small hops and, when it is not moving, it simply breathes.

---

## 🎞️ Animations

| Action | What it does | Frames |
| :--- | :--- | :---: |
| `idle` | Breathes gently | 6 |
| `running-right` / `running-left` | Moves sideways in small hops | 8 / 8 |
| `waving` | Breathes gently | 4 |
| `jumping` | One small hop | 5 |
| `failed` | Stays crouched, without moving | 8 |
| `waiting` | Breathes gently while Codex waits for your input | 6 |
| `running` | Breathes gently while Codex is working | 6 |
| `review` | Breathes gently while Codex reviews changes | 6 |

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
