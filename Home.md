# Cat Zombies Game Documentation

## Table of Contents
1. [Server Architecture](#server-architecture)
2. [Game Architecture](#game-architecture)
3. [Multiplayer System](#multiplayer-system)
4. [Deployment & Updates](#deployment--updates)
5. [URL Routing](#url-routing)
6. [Performance Optimization](#performance-optimization)

## Server Architecture

### Technology Stack
- **Node.js** - Server runtime
- **Express.js** - Web framework
- **Socket.IO** - Real-time communication
- **Vite** - Development and build tool

### Server Setup
```bash
# Install dependencies
npm install

# Development mode
npm run dev

# Production build
npm run build

# Start production server
npm start
```

### Directory Structure
```
├── src/
│   ├── models/       # Game object models
│   ├── controllers/  # Game controllers
│   ├── utils/       # Utility functions
│   └── styles/      # CSS styles
├── server.js        # Main server file
├── package.json     # Dependencies
└── vite.config.js   # Vite configuration
```

## Game Architecture

### Core Components
1. **Game Class** (`src/main.js`)
   - Main game loop
   - Object management
   - Physics and collision detection

2. **Scene Setup** (`src/utils/SceneSetup.js`)
   - Three.js scene initialization
   - Lighting and environment setup

3. **Models** (`src/models/`)
   - Cat.js - Player character
   - Zombie.js - Enemy AI
   - Other game objects

### State Management
- Game state is managed through the main Game class
- Multiplayer state is synced via Socket.IO
- Player states are tracked server-side

## Multiplayer System

### Server-Side State
```javascript
const players = new Map();
const zombies = new Map();
const MAX_PLAYERS = 5;
```

### Socket Events
- `player_joined` - New player connection
- `player_moved` - Player movement updates
- `player_shot` - Player shooting actions
- `zombie_spawned` - Zombie creation
- `zombie_died` - Zombie destruction

### State Synchronization
- Position updates every 50ms
- Health and damage sync on events
- Color changes broadcast to all players

## Deployment & Updates

### Production Deployment
1. Build the project:
```bash
npm run build
```

2. Start the server:
```bash
npm start
```

3. Configure your web server (e.g., Nginx):
```nginx
server {
    listen 80;
    server_name yourdomain.com;

    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

### URL Routing Setup
To add custom routes (e.g., `/game`, `/leaderboard`), modify `server.js`:

```javascript
const express = require('express');
const app = express();

// Serve static files
app.use(express.static('dist'));
app.use('/src', express.static('src'));

// Custom routes
app.get('/game', (req, res) => {
    res.sendFile(__dirname + '/dist/index.html');
});

app.get('/leaderboard', (req, res) => {
    res.sendFile(__dirname + '/dist/leaderboard.html');
});

// Catch-all route for SPA
app.get('*', (req, res) => {
    res.sendFile(__dirname + '/dist/index.html');
});
```

### Updating the Game
1. Pull latest changes:
```bash
git pull origin main
```

2. Install any new dependencies:
```bash
npm install
```

3. Build and restart:
```bash
npm run build
npm restart
```

## Performance Optimization

### Client-Side
- Use object pooling for frequently created objects (lasers, particles)
- Implement LOD (Level of Detail) for distant objects
- Optimize Three.js materials and geometries

### Server-Side
- Implement game state chunking for large maps
- Use spatial partitioning for collision detection
- Clean up disconnected players and stale data

### Network Optimization
- Compress socket data
- Implement delta compression for position updates
- Use binary protocols for large data transfers

## Monitoring & Maintenance

### Server Monitoring
```javascript
// Add to server.js
setInterval(() => {
    console.log({
        players: players.size,
        zombies: zombies.size,
        memory: process.memoryUsage()
    });
}, 60000);
```

### Error Handling
```javascript
process.on('uncaughtException', (err) => {
    console.error('Uncaught Exception:', err);
    // Implement error reporting
});

process.on('unhandledRejection', (reason, promise) => {
    console.error('Unhandled Rejection:', reason);
    // Implement error reporting
});
```

## Security Considerations

### Rate Limiting
```javascript
const rateLimit = require('express-rate-limit');

const limiter = rateLimit({
    windowMs: 15 * 60 * 1000, // 15 minutes
    max: 100 // limit each IP to 100 requests per windowMs
});

app.use(limiter);
```

### Input Validation
- Validate all socket events
- Sanitize player inputs
- Implement anti-cheat measures

## Environment Variables
Create a `.env` file:
```env
PORT=3000
NODE_ENV=production
MAX_PLAYERS=5
ZOMBIE_SPAWN_RATE=2000
```

Load with:
```javascript
require('dotenv').config();
const PORT = process.env.PORT || 3000;
```