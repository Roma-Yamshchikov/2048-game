
# 2048 Game

## Introduction
Welcome to **2048 Game**, a JavaScript implementation of the popular 2048 puzzle game. This project offers an interactive and engaging experience where players merge numbered tiles on a 4×4 grid to reach a single tile with the value of **2048**.

## Preview

🔗 **[Play the game](https://roma-yamshchikov.github.io/2048-game/)**

![2048 game preview](./screenshots/2048-game-js.png)

## How to play
- Press **Start** to begin
- Use the **arrow keys**, **swipe** on touch devices, or **drag** with the mouse to move the tiles
- Tiles with the same number merge into one
- Reach the **2048** tile to win

## Key Features

- **Mobile-friendly**: the game fits small screens and supports swipe controls.
- **Swipe and mouse controls**: play with swipe gestures on touch devices or by dragging with the mouse (Pointer Events API).
- **Score tracking**: keeps track of the player's score and updates it in real time.
- **Win and lose conditions**: notifies the player about winning or losing with the corresponding messages.
- **Restart**: lets players restart the game at any time.


## Challenges

Building this game came with a few challenges, from the core game logic to mobile controls.

1. **Tile movement and merging**: implementing the rules so that tiles move and merge correctly in all four directions, and each tile merges only once per move.
2. **Swipe controls**: detecting the swipe direction from the start and end points of the gesture, ignoring small accidental touches, and preventing the page from scrolling while playing. I later switched from Touch Events to the Pointer Events API, so the same code works with touch, mouse and pen.
3. **Keeping the UI in sync with the game state**: re-rendering the board, score and messages from the `Game` class state after every move.

## Technical Requirements

To run this project, you will need:

- A modern web browser (Chrome, Firefox, Safari or Edge)
- **Node.js 18** or newer (tested on Node.js 20)
- **npm** (installed together with Node.js)

## How to run locally
```bash
git clone https://github.com/Roma-Yamshchikov/2048-game.git
cd 2048-game
npm install
npm start
```
## Technologies Used

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white) ![SCSS](https://img.shields.io/badge/SCSS-CC6699?style=for-the-badge&logo=sass&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black) ![Parcel](https://img.shields.io/badge/Parcel-1E90FF?style=for-the-badge&logo=parcel&logoColor=white) ![ESLint](https://img.shields.io/badge/ESLint-4B32C3?style=for-the-badge&logo=eslint&logoColor=white) ![Stylelint](https://img.shields.io/badge/Stylelint-263238?style=for-the-badge&logo=stylelint&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white) ![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white) ![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-222222?style=for-the-badge&logo=githubpages&logoColor=white)

- **HTML5**: for structuring the content
- **SCSS**: for styling the game
- **JavaScript (ES6+)**: for the game logic and interactivity
- **Parcel**: for bundling and the local development server
- **ESLint, Stylelint**: for code quality
- **Git & GitHub**: for version control
- **GitHub Pages**: for hosting the live demo




