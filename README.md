```
 ██████╗  ██╗   ██╗███████╗███████╗████████╗
██╔════╝  ██║   ██║██╔════╝██╔════╝╚══██╔══╝
██║  ███╗ ██║   ██║█████╗  ███████╗   ██║   
██║   ██║ ██║   ██║██╔══╝  ╚════██║   ██║   
╚██████╔╝ ╚██████╔╝███████╗███████║   ██║   
 ╚═════╝   ╚═════╝ ╚══════╝╚══════╝   ╚═╝    
        LIVE GHOST VISION FILTER 👻
```

---

# **👻 Live Ghost Vision Filter**

### *A real-time horror-style visual effect using OpenCV.*

<p align="center">
  <img src="https://github.com/alok-kumar8765/night_vision/blob/main/code1.jpg" width="220" alt="Ghost Vision Logo"/>
</p>

<p align="center">
Transform your webcam into a haunting, eerie, ghostly vision system.  
Perfect for horror projects, live streams, Halloween effects, or experimental computer vision fun.
</p>

---

# 🏅 **2. Badges**

```
![License](https://img.shields.io/badge/license-MIT-red)
![Python](https://img.shields.io/badge/python-3.x-blue)
![OpenCV](https://img.shields.io/badge/OpenCV-Live%20Filter-orange)
![Stars](https://img.shields.io/github/stars/alok-kumar8765/night_vision)
![Forks](https://img.shields.io/github/forks/alok-kumar8765/night_vision)
![Issues](https://img.shields.io/github/issues/alok-kumar8765/night_vision)
![Pull Requests](https://img.shields.io/github/issues-pr/alok-kumar8765/night_vision)
![Code Quality](https://img.shields.io/badge/code%20quality-A+-brightgreen)
```

---

## 📌 **Table of Contents**

* [About](#about)
* [Features](#features)
* [Architecture](#architecture)
* [Demo Preview](#demo-preview)
* [Installation](#installation)
* [Usage](#usage)
* [Technical Explanation](#technical-explanation)
* [Pros & Cons](#pros--cons)
* [Use Cases](#use-cases)
* [Roadmap](#roadmap)
* [Contributing](#contributing)
* [Discussions](#discussions)
* [Support](#support)

---

# 🧠 **About**

The **Live Ghost Vision Filter** creates a creepy, supernatural visual effect by manipulating real-time webcam footage.

It uses grayscale inversion, Gaussian blur, and intensity division to simulate a “ghost mode” similar to paranormal cameras seen in horror movies and games.

Works completely in real time — all you need is Python + OpenCV.

---

# 🔥 **Features**

* 👻 Real-time ghost/horror vision
* 📷 Works with any webcam
* 📦 Lightweight and fast
* 🧠 Uses only OpenCV + NumPy
* 🎃 Perfect for Halloween effects or spooky livestreams
* ⚙️ Simple and beginner-friendly

---

# 🏗️ **Architecture**

```mermaid
flowchart TD
    A[Capture Webcam Frame] --> B[Convert to Grayscale]
    B --> C[Invert Image]
    C --> D[Gaussian Blur]
    D --> E[Divide Gray Image by Blur]
    E --> F[Ghost Effect Frame]
    F --> G[Show Window 👻 Ghost Vision]
    G --> H{ESC Pressed?}
    H -->|Yes| I[Exit & Release Camera]
    H -->|No| A
```

---

# 🎬 **Demo Preview**

*(Add your image or GIF here)*
Example placeholder:

<p align="center">
  <img src="https://github.com/alok-kumar8765/night_vision/blob/main/code1.jpg" width="500"/>
</p>

---

# ⚙️ **Installation**

### 1️⃣ Clone the repository

```bash
git clone https://github.com/alok-kumar8765/night_vision
cd night_vision
```

### 2️⃣ Install required libraries

```bash
pip install opencv-python numpy
```

---

# ▶️ **Usage**

Run the script:

```bash
python ghost_filter.py
```

Press **ESC** to exit the ghost vision.

---

# 🧪 **Technical Explanation**

The effect is created using three main steps:

### **1. Grayscale Image**

Converts normal webcam frame → spooky monochrome.

### **2. Inversion + Blur**

```python
inv = cv2.bitwise_not(gray)
blur = cv2.GaussianBlur(inv, (21, 21), 0)
```

Softens edges to create spectral trails.

### **3. Division Operation**

```python
ghost = cv2.divide(gray, 255 - blur, scale=256)
```

This produces a glowing, washed-out paranormal look.

---


# 🖥️ **3. CLI Version (ghost_cli.py)**

This allows running different ghost filter modes from the terminal.

```python
import cv2
import numpy as np
import argparse

def ghost_filter(frame, mode):
    gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)
    inv = cv2.bitwise_not(gray)
    blur = cv2.GaussianBlur(inv, (21, 21), 0)
    
    if mode == "classic":
        return cv2.divide(gray, 255 - blur, scale=256)
    
    elif mode == "heavy":
        blur2 = cv2.GaussianBlur(inv, (51, 51), 0)
        return cv2.divide(gray, 255 - blur2, scale=300)

    elif mode == "shadow":
        edges = cv2.Canny(gray, 20, 60)
        shadow = cv2.addWeighted(gray, 0.5, edges, 0.8, 0)
        return shadow
        
    elif mode == "xray":
        return cv2.applyColorMap(cv2.divide(gray, 255 - blur, scale=256), cv2.COLORMAP_OCEAN)

    return gray


parser = argparse.ArgumentParser(description="CLI Ghost Vision Filter")
parser.add_argument("--mode", type=str, default="classic",
                    help="classic / heavy / shadow / xray")
args = parser.parse_args()

cap = cv2.VideoCapture(0)

while True:
    ret, frame = cap.read()
    filtered = ghost_filter(frame, args.mode)
    
    cv2.imshow(f"👻 Ghost Vision ({args.mode})", filtered)

    if cv2.waitKey(1) & 0xFF == 27:
        break

cap.release()
cv2.destroyAllWindows()
```

### Run it from terminal:

```
python ghost_cli.py --mode classic
python ghost_cli.py --mode heavy
python ghost_cli.py --mode shadow
python ghost_cli.py --mode xray
```

---

# 🖱️ **4. GUI Version (ghost_gui.py)**

A Tkinter GUI with buttons to switch ghost modes.

```python
import cv2
import numpy as np
import tkinter as tk
from tkinter import ttk

mode = "classic"

def change_mode(new_mode):
    global mode
    mode = new_mode
    label.config(text=f"Current Mode: {new_mode}")

def ghost_filter(frame):
    gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)
    inv = cv2.bitwise_not(gray)
    blur = cv2.GaussianBlur(inv, (21, 21), 0)

    if mode == "classic":
        return cv2.divide(gray, 255 - blur, scale=256)

    elif mode == "heavy":
        blur2 = cv2.GaussianBlur(inv, (51, 51), 0)
        return cv2.divide(gray, 255 - blur2, scale=300)

    elif mode == "shadow":
        edges = cv2.Canny(gray, 20, 60)
        return cv2.addWeighted(gray, 0.5, edges, 0.8, 0)

    elif mode == "xray":
        return cv2.applyColorMap(cv2.divide(gray, 255 - blur, scale=256), cv2.COLORMAP_OCEAN)

    return gray


def run_camera():
    cap = cv2.VideoCapture(0)
    while True:
        ret, frame = cap.read()
        filtered = ghost_filter(frame)
        cv2.imshow("👻 Ghost Vision GUI", filtered)

        if cv2.waitKey(1) & 0xFF == 27:
            break

    cap.release()
    cv2.destroyAllWindows()


app = tk.Tk()
app.title("Ghost Vision GUI")
app.geometry("350x300")

label = tk.Label(app, text="Current Mode: classic", font=("Arial", 12))
label.pack(pady=10)

modes = ["classic", "heavy", "shadow", "xray"]

for m in modes:
    ttk.Button(app, text=m.capitalize(), command=lambda m=m: change_mode(m)).pack(pady=5)

ttk.Button(app, text="Start Camera", command=run_camera).pack(pady=20)

app.mainloop()
```

---
# 👻 **5. More Ghost Filter Variations**

## **1. “Haunted Noise” Mode**

Adds random noise + blur for static-y haunted cameras.

```python
noise = np.random.randint(0, 50, gray.shape, dtype='uint8')
haunted = cv2.add(gray, noise)
```

## **2. “Spirit Outline” Mode**

Strong edges glowing.

```python
edges = cv2.Canny(gray, 40, 120)
ghost_outline = cv2.addWeighted(gray, 0.4, edges, 1.4, 0)
```

## **3. “Thermal Ghost”**

Color-mapped red-hot energy fields.

```python
thermal = cv2.applyColorMap(gray, cv2.COLORMAP_JET)
```

If you want, I can add these into the CLI + GUI as well.

---

# ✔️ **Pros & Cons**

### **Pros**

* Works in real time
* Only uses OpenCV + NumPy
* Extremely easy to modify
* Great for creative/horror projects
* Lightweight and fast

### **Cons**

* Requires a webcam
* Lighting affects visual quality
* Not suitable for low-performance systems
* No built-in recording (yet)

---

# 🎯 **Use Cases**

* Ghost effect for horror games
* Livestream filters
* Halloween camera app
* Paranormal effect simulations
* Artistic photo/video projects
* Fun computer vision experiments

---

# 🛣️ **Roadmap**

* ⬜ Add recording feature
* ⬜ Add multiple ghost styles
* ⬜ Add color-tinted ghost modes
* ⬜ Add GUI with filter sliders
* ⬜ Add motion-based ghost trails

---

# 🤝 **Contributing**

Want to improve the ghost effect?

1. Fork the repo
2. Create your feature branch
3. Submit a pull request
4. Get your feature merged 👻

Suggestions welcomed!

---

# 💬 **Discussions**

Have ideas, experiments, or questions?

Open a discussion in the **Discussions** tab!

---

# ⭐ **Support the Project**

If you enjoy this spooky project:
👉 **Star the repository**
👉 Share it with other Python/OpenCV learners
👉 Add your own custom filters

Your support keeps the ghost happy 👻💀

---
