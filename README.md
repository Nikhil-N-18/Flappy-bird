# Flappy Bird Game

A classic Flappy Bird game built with **HTML5 Canvas, CSS3, and JavaScript**. This is a simple, fun game where players navigate a bird through pipes without touching them.

## Features

- Simple and addictive gameplay
- Score and best-score tracking (with medals)
- Difficulty levels (Easy, Normal, Hard) and graphics quality settings
- In-game shop with unlockable bird skins and maps using collected coins
- Pause/resume and sound toggle support
- Clean and intuitive controls for desktop and mobile

## How to Play

1. Open `flappy-bird/index.html` in any modern web browser (or serve the `flappy-bird` folder with a local web server)
2. Click **PLAY**, then tap/click the screen or press **Space** to make the bird flap and fly upward
3. Navigate the bird through the gaps between the pipes
4. Each pipe passed earns one point (collect coins along the way to unlock skins and maps in the shop)
5. Game ends if the bird hits a pipe or falls to the ground

## Controls

- **Space bar** - Make the bird flap upward
- **Mouse Click / Tap** - Alternative control for the bird to flap

## Technologies Used

- **HTML5** (`<canvas>` for rendering the game)
- **CSS3** (responsive layout, screens, and UI styling)
- **JavaScript (ES6+)** (game loop, physics, collision detection, audio, and shop/settings state)

## Installation

No build tools or package dependencies are required.

1. Clone the repository:
   ```bash
   git clone https://github.com/Nikhil-N-18/Flappy-bird.git
   ```
2. Navigate to the project directory:
   ```bash
   cd Flappy-bird
   ```
3. Open `flappy-bird/index.html` directly in your browser, or start a local static server (for example, using VS Code Live Server or `npx serve flappy-bird`).

## Game Rules

- Don't hit the pipes
- Don't hit the ground or fly off the top of the screen
- Every pipe you pass awards one point

## Project Structure

```
Flappy-bird/
├── README.md
└── flappy-bird/
    ├── index.html   # Main HTML entry point and UI screens (start, pause, game over, settings, shop)
    ├── styles.css   # Styling for the game viewport, HUD, and menus
    └── game.js      # Core game logic, Canvas rendering, physics, and state management
```

## Contributing

Contributions, issues, and feature requests are welcome! Feel free to fork the repository and submit a pull request.

## License

This project is open source and available for learning and personal use.

## Acknowledgments

- Inspired by the original Flappy Bird game
- Built as a learning project
