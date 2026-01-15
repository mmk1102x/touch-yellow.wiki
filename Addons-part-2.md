# 🛠️ Touch Yellow Web: The Modding Bible

Welcome to the official modding guide for **Touch Yellow Web**. This game features a built-in Mod Loader that allows you to inject JavaScript code directly into the game engine to alter physics, visuals, logic, and more.

---

## 1. The File Format (`.addon`)

A mod is simply a **JSON file** with the extension `.addon` (or `.json`). It tells the Mod Loader who you are and what code to run.

### **Basic Template**
Save this as `my_mod.addon`:
```json
{
  "name": "My First Mod",
  "author": "YourName",
  "version": "1.0",
  "code": "console.log('Hello World! The mod is running.');"
}
```

### **Advanced Template (With Settings)**
If you want a settings menu (Gear Icon), add a `configSchema`.
```json
{
  "name": "Super Mod",
  "author": "YourName",
  "version": "2.0",
  "configSchema": {
    "enableCheats": { "name": "Enable Cheats", "type": "boolean", "default": true },
    "speed": { "name": "Game Speed", "type": "number", "default": 1.0 }
  },
  "code": "if(Settings.enableCheats) { console.log('Cheats Active at speed ' + Settings.speed); }"
}
```

---

## 2. The Modding API

Your code runs inside a secure function wrapper. You are given access to 4 special variables:

### **A. `ModAPI` (The Hook System)**
Use this to intercept and change game functions.
*   **`ModAPI.hook('Target', Callback)`**
    *   **Target:** String name of the function (e.g., `'Engine.die'`).
    *   **Callback:** A function that receives the `original` function as the first argument, followed by the original arguments.

### **B. `Engine` (The Game Core)**
Direct access to the game state.
*   `Engine.active`: (Bool) Is the game loop running?
*   `Engine.state`: `'menu'`, `'waiting'`, or `'playing'`.
*   `Engine.hitboxes`: Array of all level objects.
*   `Engine.die()`: Kills the player.
*   `Engine.win(next)`: Wins the level.
*   `Engine.spawn(x, y, w, h, type)`: Creates an object.

### **C. `Net` (Multiplayer)**
*   `Net.send(data)`: Sends data to the connected peer.
*   `Net.isHost`: (Bool) Are you the host?

### **D. `Settings` (User Config)**
Contains the values chosen by the user in the Mod Menu (defined in your `configSchema`).

---

## 3. How to Write Code for JSON
Writing JavaScript inside a JSON string (the `"code"` field) is annoying because you can't use newlines or unescaped quotes.

### **The Recommended Workflow:**
1.  **Write** your code in a normal JavaScript file or the Browser Console (`F12`).
2.  **Test** it in the console to make sure it works.
3.  **Stringify** it using this helper script in the console:

```javascript
// 1. Paste your code here
const myScript = `
    ModAPI.hook('Engine.die', (orig) => {
        console.log("I refuse to die!");
    });
`;

// 2. Run this to get the JSON string
console.log( JSON.stringify(myScript) );
```
4.  **Paste** the result into the `"code": ...` field of your `.addon` file.

---

## 4. Example Mods

### **Example 1: God Mode (Invincibility)**
This mod hooks the death function. Instead of running the original death logic, it does nothing.

```json
{
  "name": "God Mode",
  "author": "Cheater",
  "version": "1.0",
  "code": "ModAPI.hook('Engine.die', function(orig) { console.log('Blocked Death'); });"
}
```

### **Example 2: Rainbow Background**
Changes the game background color over time.

```json
{
  "name": "Rainbow UI",
  "author": "Artist",
  "version": "1.0",
  "code": "setInterval(() => { const h = (Date.now()/20)%360; document.getElementById('game').style.boxShadow = `0 0 50px hsl(${h}, 100%, 50%)`; }, 16);"
}
```

### **Example 3: Teleport Click**
Allows you to teleport by Middle Clicking (Scroll wheel click).

```json
{
  "name": "Click Teleport",
  "author": "Dev",
  "version": "1.0",
  "code": "window.addEventListener('mousedown', e => { if(e.button===1 && Engine.state==='playing') { const r=document.getElementById('game').getBoundingClientRect(); Engine.cursorX=((e.clientX-r.left)/r.width)*100; Engine.cursorY=((e.clientY-r.top)/r.height)*100; } });"
}
```

### **Example 4: Configurable Speed**
Shows how to use the Settings object.

```json
{
  "name": "Game Speed",
  "author": "Speedrunner",
  "version": "1.0",
  "configSchema": {
    "speed": { "name": "Animation Speed", "type": "number", "default": 0.5 }
  },
  "code": "ModAPI.hook('Engine.spawn', (orig, x, y, w, h, type, anim) => { if(anim) { const parts = anim.split(' '); parts[1] = Settings.speed + 's'; anim = parts.join(' '); } orig(x, y, w, h, type, anim); });"
}
```

---

## 5. Configuration Types
When defining `configSchema`, you can use these types:

| Type | Description | UI Element |
| :--- | :--- | :--- |
| `"boolean"` | True/False toggle. | Checkbox |
| `"number"` | Numeric value. | Input Box |
| `"text"` | String value. | Input Box |
| `"key"` | Keyboard key binder. | Key Recorder |

---

## 6. Troubleshooting
*   **Mod didn't load?** Check the Browser Console (`F12`). Errors starting with `[Mod]` will tell you what went wrong.
*   **Game crashed?** Use the console command `deleteMod('Mod Name')` to force-delete a bad mod and reload.
*   **"Restart Required"?** Mods inject code when the game starts. If you change a mod, you MUST reload the page for changes to take effect.
```