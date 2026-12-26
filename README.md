# 2048 Game

A browser version of the classic 2048 puzzle game, built with vanilla JavaScript.

## Project Description

2048 is a single-player puzzle game on a 4×4 board. The player moves the tiles with the arrow keys, and tiles with the same number merge into one. The goal is to create a tile with the number 2048 before the board fills up and no moves are left.

The game logic is written as a separate `Game` class that does not depend on the page. The interface only reads the game state and displays it.

### Game Rules

- Each game starts with two random tiles.
- Every move shifts all tiles in the chosen direction as far as possible.
- Two equal tiles merge into one, and its value is added to the score.
- A tile can merge only once per move.
- After each successful move, a new tile appears in a random empty cell: 2 (90% chance) or 4 (10% chance).
- A move that does not change the board is ignored.
- The game is won when a 2048 tile appears, and lost when there are no moves left.

## Technical Requirements

To run this project, you will need:

- **[Node.js](https://nodejs.org/)** (version 20.x or newer): runs the development server and build tools.
- **npm** (included with Node.js): installs the project dependencies.
- **[Git](https://git-scm.com/)**: clones the repository.

## Installation and Setup

To install the project and run it locally, follow these steps:

1. **Clone the repository:**

   ```bash
   git clone https://github.com/kosigorek/2048-game-implementation.git
   ```

2. **Navigate to the project directory:**

   ```bash
   cd 2048-game-implementation
   ```

3. **Install dependencies:**

   ```bash
   npm install
   ```

4. **Start the local development server:**

   ```bash
   npm start
   ```

## Usage

After starting the project, open [http://localhost:8080](http://localhost:8080) in your browser.

1. Click **Start** to begin the game.
2. Use the arrow keys (`←` `→` `↑` `↓`) to move the tiles.
3. Click **Restart** to clear the board and reset the score, then click **Start** to play again.

The game is controlled from the keyboard, so it is designed for desktop browsers.

To create a production build, run:

```bash
npm run build
```

The compiled files are saved to the `dist` folder.

## Features

- **Classic Gameplay:** tiles move and merge in four directions according to the original rules.
- **Score Counter:** the score updates after every merge.
- **Game Messages:** the page shows start, win and lose messages.
- **Start and Restart:** one button changes its label and color depending on the game status.
- **Tile Colors:** each tile value from 2 to 2048 has its own color.
- **Separated Logic:** the `Game` class handles the rules, and `main.js` handles the page.

## Example

You can play the game here: [DEMO LINK](https://kosigorek.github.io/2048-game-implementation/)

## Technologies Used

This project was built using the following technologies:

- **HTML5:** page structure.
- **CSS3:** layout with Flexbox and styles for the tiles.
- **Sass (SCSS):** nested rules for the tile styles.
- **JavaScript (ES6+):** game logic in a class, DOM updates and keyboard events.
- **Parcel:** development server and production build.
- **ESLint and Stylelint:** code quality checks.
- **npm:** dependency and script management.
- **Git and GitHub:** version control and repository hosting.
- **GitHub Pages:** hosting for the live demo.

## Contribution Guidelines

If you wish to contribute to this project, please follow these steps:

1. **Fork the repository:** create your own copy of the project on GitHub.
2. **Clone your fork:** download your copy to your local machine.
3. **Create a branch:** develop your feature or fix on a separate branch.
4. **Submit a pull request:** propose your changes to be merged into the main project.

## License

This project is licensed under the GNU General Public License v3.0. See the [LICENSE](LICENSE) file for details.
