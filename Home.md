# 📒 Touch Yellow Web - Project Documentation

**Touch Yellow** is a hardcore browser-based precision maze game where your mouse is your lifeline. Navigate through tight corridors and dodge deadly obstacles to reach the Yellow Goal. One slip means instant death.

Features a custom DOM-based physics engine, a fully-featured WYSIWYG Level Editor, and a Logic System for creating complex puzzles.

---

## 🎮 Player Guide

### **Objective**
Navigate the mouse cursor through the **Blue/Cyan** safe zones to reach the **Yellow Goal**.
*   **Black Void:** Instant Death.
*   **Red Obstacles:** Moving death zones.
*   **Green Buttons:** Triggers that open doors or move objects.

### **Controls**
*   **Desktop:** Move mouse to navigate.
*   **Mobile:** Touch and **Hold** to move (simulated drag).
*   **Hold Mode:** Toggle in the main menu to force "Click & Drag" movement on Desktop.

### **Game Rules**
1.  **Hardcore Start:** In official levels, spawning inside a wall or void kills you instantly. No I-frames.
2.  **Ghost Mode:** In *Custom Levels* and *World 2*, you spawn in a "Waiting" state. You must touch the **Green Start Zone** to activate the game physics.
3.  **Capture Time:** Some goals (e.g., Boss Levels) require you to **Hold** the cursor on them for 0.5 seconds to win.

---

## 🛠️ Creator Mode (Level Editor)

The editor (`creator.html`) allows building complex levels without coding.

### **Toolbar & Shortcuts**
*   **Select (V):** Click objects to edit properties. Drag to move.
*   **Path (P):** Select an object, then click anywhere to add a **Keyframe** (orange dot) for animation.
*   **Add (+):** Spawns blocks.
    *   `+Blk`: Safe Path.
    *   `+Obs`: Deadly Obstacle.
    *   `+Goal`: Win Zone.
    *   `+Btn`: Logic Trigger (Green).
    *   `+Trig`: Invisible Logic Trigger.
    *   `+Start`: Spawn point (Green Ring).
*   **Shortcuts:**
    *   `Ctrl + Z`: Undo.
    *   `Ctrl + Y`: Redo.
    *   `Delete`: Remove selected object.
    *   `F1`: Toggle Help.

### **Properties Panel**
*   **Geometry:** X, Y, W, H (Percentages), Rotation (R), Layer (Z-Index).
*   **Logic System:**
    *   **Tag:** Give an object a unique ID (e.g., `door1`).
    *   **Link:** Tell a Button which Tag to activate (e.g., `door1`).
*   **Animation:**
    *   **Wait:** If checked, animation starts **Paused**. A Button/Link is required to unpause it.
    *   **Loop:** If checked, animation repeats. If unchecked, it plays once and stops (useful for opening doors).
    *   **Dur:** Duration of one cycle in seconds.

### **Saving & Sharing**
*   **File > Quick Save:** Saves to browser LocalStorage.
*   **File > Export File:** Downloads a `.level` file.
*   **File > Copy Hash:** Copies the raw level data string to clipboard.
*   **File > Link:** Generates a playable URL (`index.html?data=...`) to share with friends.

---

## 💻 Developer & Technical Guide

### **1. Architecture**
The game runs on a custom engine without Canvas or WebGL. It uses the DOM for rendering and `getBoundingClientRect` for collision detection.
*   **#gfx-layer (Z:10):** Visual elements (CSS Animations).
*   **#phy-layer (Z:20):** Invisible Hitboxes (Collision logic).
*   **#ui-layer (Z:500):** Menus and Overlays.

**Coordinate System:** All positions are stored as **Percentages (0-100%)** of the 16:9 container. This ensures perfect responsiveness on any screen size.

### **2. Console Commands**
Open the Browser Console (`F12`) to use these cheats. They persist after reload.

| Command | Description |
| :--- | :--- |
| `debug` | Toggles Debug View (Hitboxes, Crosshair, Coordinates). |
| `noclip` | Toggles God Mode (Immunity to death). |
| `load(N)` | Warps to Level N (e.g., `load(4)`). |
| `load(s1)` | Unlocks and loads World 2 (Save 1). |
| `clear` | Wipes all save data and resets the game. |

### **3. Level Data Structure (JS)**
Levels are defined in `index.html` inside the `LevelData` object.

```javascript
// Example Level Definition
1: (d) => {
    // d.path(x, y, w, h)
    d.path(0, 50, 100, 10); 
    
    // d.obs(x, y, w, h, animation_string)
    d.obs(50, 0, 10, 100, "slicerMove 2s linear infinite");
    
    // d.goal(x, y, w, h, next_level_id, hold_time_ms)
    d.goal(90, 45, 10, 20, 2, 0);
}
```
All code is written by AI, as well as this Wiki, if noone except creator commited something. 