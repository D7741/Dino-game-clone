Below is a clean, professional, GitHub-ready README for your Dino Game project.
It acknowledges your learning process, includes attribution, explains the tech stack, documents core concepts (delta time, CSS variables, modules, game loop), and presents it as a proper software engineering exercise.
You can copy-paste it directly into README.md.
🦖 Chrome Dino Game Clone
A small, fully-browser-based Dino runner game built using vanilla JavaScript, HTML, and CSS.
This project was mainly created for learning purposes, focusing on:
Game loop design using requestAnimationFrame
Delta time–based physics
Modular JavaScript structure (ES Modules)
CSS custom properties for animation
DOM-based collision detection
Responsive rendering with simple assets
I did not complete this project entirely on my own — it was built while learning game development fundamentals with help from:
ChatGPT (problem-solving, debugging, explanations)
Original tutorial repo by WebDevSimplified
https://github.com/WebDevSimplified/chrome-dino-game-clone
This README documents the project as a portfolio piece demonstrating an understanding of core frontend/game-loop concepts.
🚀 Features
1. ES Module–based architecture
Each game behavior is separated into dedicated modules:
dino.js – physics, jump logic, animation frames
ground.js – infinite scrolling ground
cactus.js – obstacle spawning + movement
updateCustomProperty.js – unified interface for CSS variable manipulation
script.js – game loop, state machine, speed scaling, collision detection
2. Delta-time physics
Ensures consistent gameplay regardless of device frame rate:
Movement speeds = velocity * delta
Jump arc controlled through gravity simulation
Animation frames update at fixed time intervals
3. CSS variables for smooth animation
Positions (--left, --bottom) are controlled purely via JS but rendered by CSS:
bottom: calc(var(--bottom) * 1%);
left: calc(var(--left) * 1%);
This separates logic (JS) from rendering (CSS) and keeps performance smooth.
4. Responsive & DOM-based rendering
No canvas — the game uses:
Regular DOM elements
Absolute positioning
CSS percentage-based units (vmin, %)
Pixel-perfect collision via getBoundingClientRect()
5. Full game loop
Start screen → running → lose state
Speed scaling over time
Random cactus spawning
Frame-based running animation
Loss detection + restart mechanic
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
    ├── dino-run-0.png
    ├── dino-run-1.png
    ├── dino-stationary.png
    ├── dino-lose.png
    └── cactus.png
🧠 What I Learned
Game loop logic
How to design update cycles that run at frame rate and process delta time correctly.
Physics basics
Velocity, gravity, collision boxes, movement formula:
position += velocity * delta
velocity -= gravity * delta
ES modules
Separate logic cleanly and avoid global namespace pollution.
CSS + JS hybrid animation
Use CSS custom properties as “render targets” for JavaScript-controlled values.
Debugging browser path issues
Learned how asset paths, modules, and event listeners behave in a real project.
▶️ Running the Game
No build tools required.
Just clone and open in any modern browser that supports ES Modules.
git clone <your-repo-url>
cd dino-game
open index.html
Or start a local server:
npx serve
# or
python3 -m http.server
🙏 Credits
WebDevSimplified's original Chrome Dino tutorial
https://github.com/WebDevSimplified/chrome-dino-game-clone
Provided the base logic, game loop structure, assets, and conceptual framework.
ChatGPT Guidance
Helped with:
Understanding delta-time physics
Rewriting broken parts
Debugging module imports
Fixing CSS/HTML inconsistencies
Explaining game architectural design
Learning game-engine concepts in a frontend context
📘 License
This project is for educational and portfolio purposes only.
Not intended for commercial use.
Assets belong to their respective creators.
