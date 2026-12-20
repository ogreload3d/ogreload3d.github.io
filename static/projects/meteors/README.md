# Meteors

A complete Meteors clone built with HTML5 Canvas and WebAudio. No external dependencies or assets.

## Controls

### Desktop
- **Arrow Keys** or **WASD**: Move the ship
- **Space**: Shoot bullets
- **P**: Pause the game
- **Enter**: Start/restart the game
- **G**: Toggle psychedelic shader effect (FX button on touch)
- **M**: Mute/unmute

### Mobile
- On-screen touch buttons for left, right, thrust, and fire
- Prevents scrolling/zoom gestures on the game canvas
- Tap on canvas to start game
- Round FX and mute buttons top-right; left/right/thrust/fire bottom

## How to Host

Simply open `index.html` in any modern web browser. No server required.

To host on a blog or static site:
1. Upload the `index.html` file to your hosting provider
2. Link to it from your blog post
3. Ensure the file is served with correct MIME type (`text/html`)

## Architecture

The game is structured as follows:

1. **State Management**: All game state is stored in the `state` object
2. **Update Loop**: Handles physics, collisions, and game logic
3. **Render Loop**: Draws all game objects to an offscreen canvas
4. **Present Function**: Draws the offscreen canvas to the visible canvas (SHADER HOOK)
5. **Input Handling**: Keyboard and touch controls
6. **Audio System**: WebAudio synthesized sounds

### Psychedelic WebGL Shader

The game now includes a built-in psychedelic post-processing shader that applies multiple visual effects:

- **Hue rotation / color cycling**: Colors shift and cycle based on game time and intensity
- **Sinusoidal warp**: Screen distortion that moves with the game
- **Chromatic aberration**: RGB split effect for a trippy look
- **Vignette and pulse**: Darkening at edges with rhythmic pulsing

The shader intensity automatically increases based on game progress:
```
intensity = min(1.0, (time/120)*0.2 + (level/10)*0.5 + (score/5000)*0.3)
```

- Level 1: Subtle effects
- Later levels: Full psychedelic experience
- Intensity is capped at 1.0 for sane visuals
- Can be toggled with **G** key or disabled if WebGL is unavailable

The shader uses a performant approach:
- Caps devicePixelRatio to 1.5 for mobile performance
- Reuses WebGL buffers and programs
- No per-frame allocations in hot loops
- Falls back to simple drawImage if WebGL is unavailable

## Adding Psychedelic WebGL/Post-Processing Shader

To add a shader effect:

1. Modify the `present()` function to use WebGL
2. Create a fragment shader with your desired effect
3. Pass the `sceneCanvas` as a texture to your shader
4. Example shader effects could include:
   - Color inversion
   - Scanlines
   - Vignette
   - Chromatic aberration
   - Pixelation
   - Distortion effects

## Score Tracking

The game tracks both current score and session best score:

- **Score**: Increases when meteors are destroyed
- **Best**: Highest score achieved during the current page session
- **Session-only**: Best score is kept in memory only and resets on reload (no cookies, no localStorage)
- **HUD display**: Both score and best are shown in the top-left corner

## Test Hook

The game exposes a test hook via `window.__meteors`:

```javascript
{
  getState: () => ({
    score: number,
    bestScore: number,
    lives: number,
    level: number,
    meteors: array,
    bullets: array,
    ship: object,
    paused: boolean,
    started: boolean,
    shaderIntensity: number,
    shaderEnabled: boolean
  }),
  splitMeteor: (meteor) => void,
  wrapPosition: (obj) => void,
  toggleShader: () => void
}
```

This allows automated tests to inspect game state, shader settings, and call specific functions.

## Game Features

- Player spaceship with rotation, thrust, and shooting
- Three sizes of meteors (large, medium, small)
- Meteors split when shot
- Screen wrap for ship, meteors, and bullets
- Collision detection with lives and game over
- Score tracking with session best
- Level progression (more/faster meteors each level)
- Pause/restart functionality
- Responsive design for mobile and desktop
- WebAudio synthesized sounds
- Mute toggle
- Psychedelic WebGL shader with intensity based on game progress
- Invulnerability period after losing a life
- No external dependencies or assets
