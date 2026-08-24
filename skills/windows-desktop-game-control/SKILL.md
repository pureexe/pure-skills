---
name: windows_desktop_game_control
description: Controls Windows GUI and DirectX desktop games using Python. Provides capabilities for cursor tracking, mouse movement, clicking, keyboard input simulation, and real-time screen capture.
---

# Skill: Windows Desktop GUI & Game Automation Control

This skill document defines standardized Python techniques for controlling keyboard inputs, tracking the mouse cursor, moving the mouse, and executing clicks on Windows. These methods are designed for desktop environments and direct XInput/Win32 application interaction (e.g., visual tools, games, and 3D applications like Koikatsu).

---

## 1. Environment Setup

For reliable high-speed GUI control, install `pyautogui`, `pynput`, and `pydirectinput`.

```bash
pip install pyautogui pynput pydirectinput pillow
```

> **Important (DirectX / Game Compatibility):** Standard API calls like standard `pyautogui` clicks sometimes get ignored by DirectX / OpenGL games because they bypass OS-level hardware scan codes. For games and 3D viewports, use `pydirectinput` or direct Win32 API scan codes.

---

## 2. Cursor Tracking (Getting Mouse Location)

### Method A: Using `pyautogui` (Quick & General)
```python
import pyautogui

# Get current (x, y) coordinates of the mouse
x, y = pyautogui.position()
print(f"Current Cursor Position: X={x}, Y={y}")

# Get screen size to ensure coordinates stay within bounds
screen_width, screen_height = pyautogui.size()
print(f"Screen Resolution: {screen_width}x{screen_height}")
```

### Method B: Continuous Real-Time Tracking with `pynput`
```python
from pynput import mouse

def on_move(x, y):
    print(f"Mouse moved to ({x}, {y})")

# Non-blocking listener
listener = mouse.Listener(on_move=on_move)
listener.start()
```

---

## 3. Mouse Movement & Clicking

### Method A: Standard OS Control (`pyautogui`)
Use this for regular desktop applications, standard windows, and browser GUIs.

```python
import pyautogui
import time

# Disable fail-safe if moving to screen corners intentionally (default is True)
pyautogui.FAILSAFE = True
# Set default delay after each call (seconds)
pyautogui.PAUSE = 0.05

# 1. Absolute Movement
pyautogui.moveTo(500, 500, duration=0.2)  # Smooth move over 0.2s

# 2. Relative Movement (Delta offset)
pyautogui.moveRel(50, -20, duration=0.1)  # Move 50px right, 20px up

# 3. Mouse Clicking
pyautogui.click()                         # Left click
pyautogui.doubleClick()                   # Double click
pyautogui.rightClick(x=600, y=400)        # Right click at specific coordinate
pyautogui.middleClick()                   # Middle mouse button click

# 4. Drag & Drop / Hold Click
pyautogui.mouseDown(button='left')
pyautogui.moveTo(800, 600, duration=0.5)
pyautogui.mouseUp(button='left')

# 5. Scroll Wheel
pyautogui.scroll(100)   # Scroll up
pyautogui.scroll(-100)  # Scroll down
```

### Method B: DirectX / Game-Compatible Control (`pydirectinput`)
Use this when controlling 3D viewports, character customizers, or full-screen games where `pyautogui` does not register camera drag or button clicks.

```python
import pydirectinput

# DirectInput uses low-level hardware scan codes
pydirectinput.moveTo(600, 400)
pydirectinput.click()
pydirectinput.mouseDown(button='right')  # Useful for holding camera rotation in 3D views
pydirectinput.moveRel(100, 0)            # Rotate camera
pydirectinput.mouseUp(button='right')
```

---

## 4. Keyboard Input Control

### Method A: Standard Text & Hotkey Simulation (`pyautogui`)
```python
import pyautogui
import time

# 1. Typing strings (with configurable delay between keypresses)
pyautogui.write("Hello World", interval=0.05)

# 2. Pressing single non-printable keys
pyautogui.press('enter')
pyautogui.press('tab')
pyautogui.press('esc')
pyautogui.press('f11')

# 3. Key combinations / Shortcuts
pyautogui.hotkey('ctrl', 's')            # Save
pyautogui.hotkey('alt', 'tab')           # Switch window
pyautogui.hotkey('ctrl', 'shift', 'esc') # Task manager
```

### Method B: Direct Hardware Scan-Code Press (`pydirectinput`)
Essential for game controls (WASD movement, camera keys, hold-and-release actions).

```python
import pydirectinput
import time

# Hold a key down for continuous movement/action
pydirectinput.keyDown('w')
time.sleep(1.0)  # Walk forward for 1 second
pydirectinput.keyUp('w')

# Single precise keypress
pydirectinput.press('space')
```

---

## 5. Screen Capture Integration (Providing Vision to the Agent)

To enable visual feedback loops for screen-guided actions:

```python
import pyautogui
from PIL import Image

# Capture full screen
screenshot = pyautogui.screenshot()
screenshot.save("current_screen.png")

# Capture specific bounding box region: (left, top, width, height)
region_crop = pyautogui.screenshot(region=(100, 100, 800, 600))
region_crop.save("focused_region.png")
```

---

## 6. Safety & Best Practices for Automation Agents

1. **Fail-Safe Corner:** Keep `pyautogui.FAILSAFE = True`. Slamming the cursor to the top-left corner of the primary screen instantly aborts the Python script.
2. **Explicit Delays:** Always introduce short delays (`time.sleep(0.1)` or `pyautogui.PAUSE = 0.05`) between key strokes and clicks to allow game UI animations or menu transitions to complete.
3. **Focus Verification:** Ensure target applications are brought into foreground focus before issuing input sequences.
