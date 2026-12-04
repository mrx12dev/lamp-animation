# Light Bulb! 💡 — Interactive Pull-Cord SVG Toggle

An interactive, physics-inspired SVG light bulb toggle built with **HTML5**, **CSS3**, and **JavaScript (GSAP)**. Pull and release the hanging cord to snap the bulb on and off with spring-like SVG morphing, dynamic CSS custom property lighting transitions, and tactile click audio feedback.

---

## ✨ FEATURES

- **Draggable Pull-Cord Interaction:** Powered by **GSAP Draggable**, allowing users to grab and pull the cord handle (`> 50px` drag threshold) to trigger the switch.
- **Spring-Physics Cord Snap Animation:** Uses **GSAP MorphSVGPlugin** to morph through five wavy SVG path states when released, simulating a realistic recoil.
- **Dynamic CSS Variable Lighting (`--on`):** Toggling `--on` between `0` and `1` smoothly shifts background ambiance, filament glow, glass tint, cap shading, and specular highlights via `hsl()` / `hsla()` calculations.
- **Audio Feedback:** Plays a crisp mechanical click sound effect upon every toggle state change.

---

## 🛠️ LANGUAGES & TECHNOLOGIES USED

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

- **HTML5:** Custom inline `<svg>` scene featuring multi-state cord paths, clip paths, markers, bulb cap, filament, and specular shine layers.
- **CSS3:** Reactive `:root` CSS custom properties (`--on`, `--bg`, `--filament`, `--shine`) driving dynamic color and brightness states.
- **JavaScript:** Interactive drag tracking, distance threshold detection, GSAP timeline animations, and audio playback.
- **Libraries (CDN):** GSAP 3, GSAP Draggable, GSAP MorphSVGPlugin, and Normalize.css.

---

### 👤 Author

**Mohamed Kammou (MRX)**
- **GitHub:** [@mrx12dev](https://github.com/mrx12dev)
- **LinkedIn:** [Mohamed Kammou](https://www.linkedin.com/in/mohamedkammou/)
- **Email:** [mrxmk700@gmail.com](mailto:mrxmk700@gmail.com)

---

## 📁 PROJECT STRUCTURE

```text
lampe-animation/
├── index.html      # SVG bulb & pull-cord markup + GSAP CDN imports
├── style.css       # Dynamic CSS variable themes & SVG styling
├── script.js       # GSAP Draggable & MorphSVG timeline logic
└── README.md       # Project documentation
