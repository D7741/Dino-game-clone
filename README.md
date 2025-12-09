🦖 Chrome Dino Game Clone
A lightweight Dino runner game built with Vanilla JavaScript (with help from WebDevSimplified & ChatGPT)
🌐 Demo
[https://dinosaur-game.io]
🎯 Overview
This is a browser-based clone of the classic Chrome Dino game.
The project was completed for learning purposes with support from:
ChatGPT – debugging, explanations & architecture guidance
WebDevSimplified tutorial – base logic & assets
[https://github.com/WebDevSimplified/chrome-dino-game-clone] 
The goal was to understand:
How a game loop works
How to use delta time for consistent physics
How to apply ES modules in a real project
How CSS variables can control animation
How DOM-based collision detection works
🚀 Features
✔ ES Module Architecture
script.js          → Game loop, world state, collision
dino.js            → Dino physics + animation
ground.js          → Infinite scrolling ground
cactus.js          → Obstacle generation
updateCustomProperty.js → CSS variable manipulation helpers
✔ Delta Time Physics
Ensures consistent speed across different frame rates.
✔ Smooth CSS Variable Animation
Position updates flow through CSS custom properties (e.g. --left, --bottom).
✔ DOM Collision Detection
Simple bounding-box collision using getBoundingClientRect().
✔ Responsive Rendering
Works on different screen sizes via % and vmin.
📂 Project Structure
.
├── index.html
├── style.css
├── script.js
├── dino.js
├── ground.js
├── cactus.js
├── updateCustomProperty.js
└── imgs/
    ├── ground.png
    ├── cactus.png
    ├── dino-run-0.png
    ├── dino-run-1.png
    ├── dino-stationary.png
    └── dino-lose.png
🧠 What I Learned
How to implement a requestAnimationFrame game loop
How delta time stabilizes movement regardless of FPS
Basic physics concepts: jump velocity, gravity, frame timing
Avoiding global namespace pollution using ES Modules
How to debug DOM assets, event listeners, and CSS/JS integration
Using CSS variables as a rendering layer for game objects
▶️ Run the Project
Option 1: Open directly
Just open index.html in any modern browser:
open index.html
Option 2: Run via local server
(Recommended for ES Module imports)
npx serve
# or
python3 -m http.server
Then open the URL printed in your terminal.
🙏 Credits
Original Tutorial
WebDevSimplified – Chrome Dino Game Clone
https://github.com/WebDevSimplified/chrome-dino-game-clone
Assistance
ChatGPT – helped with debugging, architectural explanation, rewriting broken logic, and understanding delta-time physics + animation systems.
📘 License
This project is for educational and portfolio use only.
Assets belong to their original creators.
