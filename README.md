# 🐾 Codex Custom Pets Pack

A collection of original animated companions for the **[Codex Pet](https://marketplace.visualstudio.com/items?itemName=DinohouseDigitalLLC.vscode-codex-pet)** extension in VS Code: hybrid creatures and real animals, drawn as full spritesheets with idle, walking, jumping and reaction animations.

<p align="center">
  <img src="assets/stegosapo.png" height="50" alt="Stegosapo animation">
  &nbsp;&nbsp;
  <img src="assets/snow-leopardshark.png" height="50" alt="Snow Leopardshark animation">
  &nbsp;&nbsp;
  <img src="assets/african-penguin.png" height="50" alt="African Penguin animation">
  &nbsp;&nbsp;
  <img src="assets/turquoise-koi.png" height="50" alt="Turquoise Koi animation">
</p>

<p align="center"><sub>Previews generated directly from each pet's spritesheet (walk cycle, 2× scale).</sub></p>

---

## 🐸 Included Pets

| Preview | Pet | Description | Status |
| :---: | :--- | :--- | :---: |
| <img src="assets/stegosapo.png" width="37" alt="Stegosapo"> | **[Stegosapo](./pets/stegosapo/)** | A prehistoric hybrid of a toad and a stegosaurus, with a full jump cycle and smooth breathing. | ✅ Ready |
| <img src="assets/snow-leopardshark.png" width="37" alt="Snow Leopardshark"> | **[Snow Leopardshark](./pets/snow-leopardshark/)** | A mountain snow leopard cub with an aerodynamic shark dorsal fin. | ✅ Ready |
| <img src="assets/african-penguin.png" width="23" alt="African Penguin"> | **[African Penguin](./pets/pinguino-sudafricano/)** | A realistic African penguin that waddles, flaps its flippers and belly-slides. | ✅ Ready |
| <img src="assets/turquoise-koi.png" width="37" alt="Turquoise Koi"> | **[Turquoise & White Koi](./pets/turquoise-koi/)** | An elegant, vibrant koi that swims across your editor and turns around at the edges. Its animations are still being built. | 🚧 Under construction |

---

## 📂 Repository Structure

```text
codex-custom-pets/
├── assets/                     # Animated previews used in this README
├── pets/
│   ├── stegosapo/              # pet.json, spritesheet and reference artwork
│   ├── snow-leopardshark/      # pet.json, spritesheet + seamless variant
│   ├── pinguino-sudafricano/   # pet.json, spritesheet + seamless variant
│   └── turquoise-koi/          # Reference artwork (under construction)
├── LICENSE
└── README.md
```

Each ready pet folder contains a `pet.json` and its spritesheet (an 8 × 9 grid of 192 × 208 px cells). Some pets also include a `nonstandard-seamless/` variant with more frames per animation and custom speeds for smoother motion.

---

## ⚙️ Installation

### Prerequisites
Install the **[Codex Pet](https://marketplace.visualstudio.com/items?itemName=DinohouseDigitalLLC.vscode-codex-pet)** extension in VS Code (extension ID: `dinohousedigitalllc.vscode-codex-pet`).

### Step-by-step setup

1. **Clone or download** this repository:
   ```bash
   git clone https://github.com/Pau-Gallego-Cistero/codex-custom-pets.git
   ```
2. **Copy the pet folder** you want (for example `pets/stegosapo`) into the extension's pets directory:

   | OS | Path |
   | :--- | :--- |
   | Windows | `%APPDATA%\Code\User\globalStorage\dinohousedigitalllc.vscode-codex-pet\pets\` |
   | macOS | `~/Library/Application Support/Code/User/globalStorage/dinohousedigitalllc.vscode-codex-pet/pets/` |
   | Linux | `~/.config/Code/User/globalStorage/dinohousedigitalllc.vscode-codex-pet/pets/` |

3. **Reload VS Code** (`Developer: Reload Window`) and choose the new pet in the Codex Pet extension.

---

## 🎨 Design & AI Workflow Disclosure

- **Visual concept & design:** the artistic concepts and original character ideas are entirely mine. Generative AI tools were used to adapt these designs into a cohesive sprite format.
- **Code & functionality:** the folder architecture, frame alignment and configuration files needed to make the sprites work in Codex were developed with heavy AI assistance.

---

## 📄 License

Distributed under the [MIT License](LICENSE).
