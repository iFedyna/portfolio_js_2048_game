# 2048 Game - JavaScript Implementation
[![Live Demo](https://img.shields.io/badge/Live%20Demo-View%20Online-blue)](https://iFedyna.github.io/portfolio_js_2048_game/)
[![Status](https://img.shields.io/badge/Status-Completed-green)](#)
## Project Name
**2048 Game** - A modern, responsive implementation of the classic sliding tile puzzle game built with vanilla JavaScript, showcasing clean code architecture and smooth gameplay mechanics.

## Short Description
This is a fully functional 2048 game that challenges players to slide and combine numbered tiles to reach the 2048 tile. The project demonstrates modern web development practices with a clean, modular architecture and responsive design that works seamlessly across different devices and browsers.

## Functionality
- **Core Gameplay**: Full 2048 game mechanics with tile sliding, merging, and scoring
- **Keyboard Controls**: Arrow keys for intuitive tile movement in all four directions
- **Game States**: Proper management of idle, playing, win, and lose states
- **Score Tracking**: Real-time score updates as tiles merge
- **Visual Feedback**: Dynamic color coding for different tile values and smooth animations
- **Responsive Design**: Optimized for both desktop and mobile devices
- **Game Messages**: User-friendly notifications for game start, win, and lose conditions
- **Restart Functionality**: Easy game reset with a single button click

## Technologies Used
- **JavaScript (ES6+)**: Core game logic using modern JavaScript features, classes, and modules
- **SCSS/Sass**: Advanced CSS preprocessing for maintainable and scalable styling
- **HTML5**: Semantic markup structure for accessibility and SEO
- **Gulp**: Build automation and task runner for development workflow
- **Parcel**: Modern bundler for efficient asset management and hot reloading
- **ESLint**: Code quality and consistency checking
- **Stylelint**: CSS/SCSS linting for style consistency
- **Prettier**: Code formatting for consistent style across the project
- **Browserslist**: Cross-browser compatibility management

## How to Run/Install

### Prerequisites
- Node.js (v14 or higher)
- npm (Node Package Manager)

### Installation Steps
1. **Clone the repository** (if not already cloned):
   ```bash
   git clone https://github.com/iFedyna/portfolio_js_2048_game.git
   cd portfolio_js_2048_game
   ```

2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Start the development server**:
   ```bash
   npm start
   ```

4. **Open your browser** and navigate to `http://localhost:1234` (the exact port may vary)

### Build for Production
To create an optimized production build:
```bash
npm run build
```

## Motivation and Challenges
### Why This Project?
I chose to implement 2048 as it presents an excellent opportunity to showcase fundamental programming concepts while creating an engaging user experience. The game's logic requires careful attention to state management, algorithm design, and user interaction - making it an ideal project to demonstrate problem-solving abilities.

### Technical Challenges and Solutions

**Challenge 1: Game Logic Implementation**
- **Problem**: Implementing the complex tile movement and merging logic in all four directions
- **Solution**: Created a modular `Game` class with dedicated methods for each direction, using a core `_slide()` method that handles the fundamental sliding and merging logic

**Challenge 2: State Management**
- **Problem**: Managing multiple game states (idle, playing, win, lose) and ensuring proper transitions
- **Solution**: Implemented a robust state management system with clear state definitions and automatic status checking after each move

**Challenge 3: Performance Optimization**
- **Problem**: Ensuring smooth gameplay and efficient board rendering
- **Solution**: Optimized DOM manipulation by only updating changed elements and using efficient algorithms for board manipulation

**Challenge 4: Responsive Design**
- **Problem**: Creating a consistent experience across different screen sizes
- **Solution**: Implemented flexible CSS using SCSS with modular, reusable components and proper viewport management

## Experience Gained
- **Object-Oriented Programming**: Deepened understanding of ES6 classes, encapsulation, and modular design
- **Algorithm Development**: Strengthened problem-solving skills through implementing complex game logic
- **State Management**: Learned effective techniques for managing application state and user interactions
- **Modern JavaScript**: Gained proficiency in ES6+ features, modules, and best practices
- **Build Tools**: Experience with modern development tools including Gulp, Parcel, and various linters
- **Code Quality**: Developed habits for writing clean, maintainable, and well-documented code
- **Debugging Skills**: Enhanced ability to identify and resolve complex logical issues
- **Performance Optimization**: Learned techniques for creating efficient and responsive web applications

## Further Plans
- **Touch Support**: Implement swipe gestures for mobile devices
- **Animation Enhancements**: Add smooth tile movement animations using CSS transitions
- **Score Persistence**: Implement local storage to save high scores and game statistics
- **Difficulty Levels**: Add options for different board sizes and target numbers
- **Undo Functionality**: Allow players to undo their last move
- **Sound Effects**: Add audio feedback for tile movements and game events
- **Multiplayer Mode**: Explore possibilities for competitive or cooperative gameplay
- **AI Opponent**: Implement an AI that can play the game automatically for demonstration purposes
- **Theme Customization**: Allow users to choose different color schemes and visual themes

## Author and Contact
**Author**: IURII FEDYNA  
**Portfolio**: [Live Demo](https://iFedyna.github.io/portfolio_js_2048_game/)  
**LinkedIn**: [linkedin.com/in/ifedyna/](https://www.linkedin.com/in/ifedyna/)  
**GitHub**: [github.com/iFedyna](https://github.com/iFedyna)

**License**: GPL-3.0 (see LICENSE file for details)

---

*This project was developed as part of my portfolio to demonstrate my understanding of modern web development practices and my ability to create engaging, functional applications.*