# 🛠️ Touch Yellow Modding Bible

## 1. The File Format (`.addon`)
A mod is simply a **JSON file** with a specific extension (`.addon`). It contains metadata and a string of JavaScript code that the game executes upon loading.

**Template:**
```json
{
  "name": "My Cool Mod",
  "author": "YourName",
  "version": "1.0",
  "code": "console.log('Mod Loaded!');"
}
```

*   **name**: Displayed in the Mod List.
*   **code**: The actual JavaScript logic. **Important:** Since this is inside JSON, you must escape special characters (like `"` becoming `\"`) and remove newlines, OR use a stringifier tool.

---

## 2. The Modding API
When your code runs, the game gives you access to three powerful objects:

### A. `ModAPI` ( The Hook System)
This is your primary tool. It allows you to intercept game functions.

**Syntax:**
```javascript
ModAPI.hook('TargetObject.functionName', (originalFunction, ...arguments) => {
    // Code here runs BEFORE the original function
    
    originalFunction(...arguments); // Call the original (optional)
    
    // Code here runs AFTER the original function
});
```

### B. `Engine` (The Game Core)
You have full access to the game state.
*   `Engine.active`: Boolean. Is the game running?
*   `Engine.state`: `'menu'`, `'waiting'`, `'playing'`.
*   `Engine.hitboxes`: Array of all game objects (`{ type, x, y, w, h, vis, hit }`).
*   `Engine.die()`: Kills the player.
*   `Engine.win(next)`: Wins the level.
*   `Engine.spawn(...)`: Creates new objects.

### C. `Net` (Multiplayer Only)
*   `Net.send(data)`: Send data to the other player.
*   `Net.isHost`: Boolean.

---

## 3. Workflow: How to Write & Compile
Writing JS inside a JSON string is annoying. Here is the recommended workflow:

1.  **Write your code in a normal `.js` file.**
2.  **Test it** by pasting it into the Browser Console (`F12`) while the game is running.
3.  **Compile it** to JSON format.

**Helper Script to Compile:**
Open your browser console and run this to convert your JS code into the JSON format:
```javascript
const myCode = `
    // Paste your code here
    console.log("Hello World");
`;

const mod = {
    name: "My Mod",
    author: "Me",
    version: "1.0",
    code: myCode
};

console.log(JSON.stringify(mod));
```
*Copy the output and save it as `modname.addon`.*

---

## 4. Examples

### Example 1: God Mode (The "Prevent" Hook)
This mod hooks into `Engine.die`. Instead of letting the player die, it just logs a message and does nothing.

**JavaScript Code:**
```javascript
ModAPI.hook('Engine.die', (original) => {
    // We do NOT call original().
    // Therefore, the death logic never runs.
    console.log("Mod prevented death!");
    
    // Visual feedback
    document.body.style.backgroundColor = "#222"; // Reset red flash
});
```

### Example 2: Rainbow Player (Visual Manipulation)
This mod runs a loop to change the game container's shadow color.

**JavaScript Code:**
```javascript
// Run every 16ms (60fps)
setInterval(() => {
    const hue = (Date.now() / 10) % 360;
    const game = document.getElementById('game');
    if(game) {
        game.style.boxShadow = `0 0 50px hsl(${hue}, 100%, 50%)`;
        game.style.borderColor = `hsl(${hue}, 100%, 50%)`;
    }
}, 16);
```

### Example 3: Level Editor - "Teleport Click"
This mod allows you to click anywhere to teleport (Cheating). It hooks the `mousedown` event.

**JavaScript Code:**
```javascript
window.addEventListener('mousedown', (e) => {
    // Only if playing and Middle Click (Button 1)
    if (Engine.state === 'playing' && e.button === 1) {
        e.preventDefault();
        
        // Calculate % coordinates
        const r = document.getElementById('game').getBoundingClientRect();
        const px = ((e.clientX - r.left) / r.width) * 100;
        const py = ((e.clientY - r.top) / r.height) * 100;
        
        // Teleport internal engine coordinates
        // (Note: Engine.mx/my are updated by mousemove, so we override them)
        // But the loop reads cursorX/Y variables in the latest build:
        Engine.cursorX = px;
        Engine.cursorY = py;
        
        console.log("Teleported to", px, py);
    }
});
```

### Example 4: Custom Level Loader (Advanced)
This mod intercepts `Engine.start` to inject a custom level layout whenever Level 1 is loaded.

**JavaScript Code:**
```javascript
ModAPI.hook('Engine.start', (original, id) => {
    if (id === 1) {
        console.log("Hijacking Level 1!");
        
        // Reset engine manually
        Engine.reset();
        Engine.active = true;
        Engine.state = 'playing';
        document.getElementById('menu-screen').style.display = 'none';
        
        // Spawn custom objects
        // d.path(x, y, w, h)
        Engine.spawn(10, 40, 80, 20, 'path');
        Engine.spawn(40, 40, 20, 20, 'obs', 'crazyMove 1s infinite');
        Engine.spawn(80, 45, 10, 10, 'goal', null, 2);
        
        // Don't run original, we built our own
    } else {
        // Run normal logic for other levels
        original(id);
    }
});
```

---

## 5. Debugging Mods
If your mod crashes the game:
1.  Open **DevTools** (`F12` or `Ctrl+Shift+I`).
2.  Go to the **Console** tab.
3.  Look for errors prefixed with `[Mod]`.
4.  To uninstall a broken mod:
    *   Open the Mod Menu in-game.
    *   Click **DEL** next to the broken mod.
    *   Reload the page.
    *   *Emergency:* Type `localStorage.removeItem('ty_mods')` in the console to wipe all mods.
