# 2D Side-Scrolling Game

A browser-based 2D side-scrolling game built with HTML5 Canvas and JavaScript featuring animated sprites, collision detection, and responsive controls.

## Features

- **Animated Player Character**: Sprite-based animation with running and jumping states
- **Enemy System**: Randomly spawning enemies with collision detection
- **Scrolling Background**: Infinite scrolling background for continuous gameplay
- **Score System**: Points awarded for surviving enemy encounters
- **Mobile Support**: Touch controls with swipe gestures
- **Fullscreen Mode**: Toggle fullscreen for immersive gameplay
- **Game Over & Restart**: Complete game loop with restart functionality

## Controls

### Desktop
- **Arrow Keys**: Move left/right and jump
- **Enter**: Restart game when game over

### Mobile
- **Swipe Up**: Jump
- **Swipe Down**: Restart game when game over

## Game Mechanics

- **Player Movement**: Left/right movement with gravity-based jumping
- **Enemy Spawning**: Enemies spawn at random intervals from the right side
- **Collision Detection**: Circular collision detection between player and enemies
- **Score**: Increases each time an enemy passes the player
- **Game Over**: Triggered when player collides with an enemy

## Technical Implementation

### Core Classes

- **InputHandler**: Manages keyboard and touch input events
- **Player**: Handles player sprite animation, movement, and collision
- **Background**: Creates infinite scrolling background effect  
- **Enemy**: Manages enemy sprites, movement, and lifecycle

### Animation System
- Sprite sheet animation with configurable FPS
- Different animation states (running, jumping)
- Delta time-based smooth animation

### Performance Features
- Object pooling for enemies (mark for deletion system)
- Efficient collision detection using distance calculation
- Optimized rendering with canvas clearing

## File Structure

```
game_003-main/
├── index.html          # Main HTML structure
├── script.js           # Game logic and classes
├── style.css           # Styling and responsive design
├── player.png          # Player sprite sheet
├── enemy_1.png         # Enemy sprite sheet
├── background_single.png # Background image
└── README.md           # This file
```

## Setup & Installation

1. Clone or download the project files
2. Open `index.html` in a modern web browser
3. Click "Toggle Fullscreen" for best experience
4. Use arrow keys or touch controls to play

## Browser Compatibility

- Chrome (recommended)
- Firefox
- Safari
- Edge
- Mobile browsers with touch support

## Assets Required

- Player sprite sheet (200x400px with 9x2 frames)
- Enemy sprite sheet (960x119px with 6 frames) 
- Background image (2400x720px)

## Future Enhancements

- Power-ups and collectibles
- Multiple enemy types
- Sound effects and background music
- High score persistence
- Level progression system