# 🐍 Bubble Snake 100

A 100-level progressive arcade Snake game built as an offline-capable Progressive Web App (PWA) with synthesized bubble sound effects and children's rhymes.

## ✨ Features
- **100 Progressive Levels**: Increasing bubble targets, faster movement speeds, and dynamic board obstacles starting from Level 5.
- **Offline Play (PWA)**: Installable on mobile and desktop devices with full offline caching via Service Worker (`sw.js`).
- **Built-in Web Audio Engine**: Synthesized bubble-pop sound effects and 5 selectable mono melodies (*Twinkle Twinkle*, *Mary Had a Little Lamb*, *Row Your Boat*, *Old MacDonald*, and *If You're Happy*).
- **Flexible Controls**:
  - **1-Hand Mode**: On-screen D-Pad or touch swipe gestures.
  - **2-Hand Mode**: Split left/right and up/down controls.
  - **Desktop**: Arrow keys (`↑ ↓ ← →`) or `W A S D`.
- **Local Save System**: Automatically saves unlocked levels, personal best clear times, player profile, and audio/control preferences in `localStorage`.

## 📂 Project Structure
```text
├── index.html      # Complete game UI, CSS styling, and HTML5 Canvas engine
├── manifest.json   # PWA manifest with inline SVG icons
├── sw.js           # Service Worker for offline asset caching
└── README.md       # Project documentation
```

## 🚀 How to Deploy on GitHub Pages
1. Upload `index.html`, `manifest.json`, `sw.js`, and `README.md` to the **root** folder of your GitHub repository.
2. Open your repository **Settings** → **Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**.
4. Choose the `main` branch and `/ (root)` folder, then click **Save**.
5. Access your live game at `https://<your-username>.github.io/<repository-name>/`.

## 🎮 How to Play
- Guide the snake to collect the target number of red bubbles on each level.
- Avoid colliding with your own tail or gray obstacles (walls wrap around the edges).
- **Single-tap** the game board at any time to pause or resume.
