# 🎆 Interactive 3D Photo Deck & Fireworks Gallery

A modern, interactive Web UI photo gallery showcasing glassmorphism design, custom HTML5 canvas fireworks, 3D card deck transitions, and smooth 360° dance & spin animations built with zero external dependencies.

---

## ✨ Features

- **🎆 Page Opening Fireworks**: Dynamic HTML5 canvas particle engine that shoots festive fireworks rockets upon opening the web page.
- **🖼️ Side-by-Side 3D Perspective**: Photo cards sit side-by-side with subtle 3D depth and hover elevation effects.
- **💃 Dance & Spin Card Selection**: Clicking a photo frame triggers a playful 360-degree 3D dance-and-spin animation with celebratory fireworks sparks.
- **🔄 3D Rotate-Behind Stacking**: When a card is selected, unselected cards curve gracefully through 3D space (`rotateY`, `rotateZ`, depth translation) to stack behind the main focused picture.
- **💎 Glassmorphism UI Aesthetic**: Designed with modern frosted-glass effects (`backdrop-filter: blur`), ambient soft drop shadows, and clean typography.
- **📱 Fully Responsive**: Fluid 3D transforms adapt seamlessly across desktop, tablet, and mobile screens.
- **⚡ Zero External JS Dependencies**: Lightweight vanilla JavaScript and CSS3 3D keyframe animations.

---

## 🛠️ Built With

- **HTML5**: Semantic structure and Canvas element API.
- **CSS3**: 3D Transforms (`perspective`, `rotateY`, `rotateZ`, `translate3d`), CSS Keyframe Animations, Glassmorphism backdrop filters.
- **JavaScript (ES6+)**: Custom particle dynamics for fireworks and interactive state handling.

---

## 🚀 Getting Started

1. **Clone the repository:**
   ```bash
   git clone https://github.com/your-username/3d-photo-gallery.git
   ```

2. **Open the application:**
   - Double-click [index.html](file:///Users/romeo/0811_2/index.html) or open it in any modern web browser.

---

## 🎮 How to Interact

- **Click any photo**: Triggers a fireworks burst, a 360° dance-and-spin animation, and focuses the selected card while the other card rotates behind it.
- **Click the peeking card behind**: Swaps the focused front card with the back card.
- **Click the background or focused card**: Resets the gallery back to the side-by-side view.

---

## 📁 File Structure

```text
├── index.html   # Main HTML structure, Canvas engine & interactivity logic
└── style.css    # Glassmorphism styling, 3D transforms & dance keyframe animations
```
