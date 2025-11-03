# 🖥️ OS Concepts Visualizer

An interactive, browser-based simulation tool that visually demonstrates essential Operating System concepts:

✅ Page Replacement Algorithms  
✅ CPU Scheduling Algorithms  

Designed for students to learn through real-time animation, statistics, and step-by-step execution.

---

## 📌 Features

| Feature | Description |
|--------|-------------|
| Page Replacement Visualizer | FIFO, LRU, Optimal algorithms |
| CPU Scheduling Visualizer | FCFS & Round Robin with time quantum |
| Full Animation | Step-wise playback with color-coded highlights |
| Statistics Panel | Page hits, faults, turnaround time, waiting time |
| Export Options | PNG snapshots, CSV & JSON data exports |
| Offline Support | Runs fully in browser; no server needed |

---

## ✅ System Requirements

| Component | Requirement |
|----------|-------------|
| Operating System | Windows / macOS / Linux |
| Browser | Chrome 90+, Edge 90+, Firefox Latest, Safari Latest |
| JavaScript | Must be enabled |
| Screen Size | ≥ 1280×720 recommended |
| Internet | ❌ Not required |

---

## 🚀 Getting Started

1️⃣ Download/open **os.html**  
2️⃣ Choose simulation type:
- Page Replacement ✅
- CPU Scheduling ✅  

3️⃣ Enter required inputs  
4️⃣ Click **Initialize Simulation**  
5️⃣ Control simulation using the playback panel

---

## 🔄 OS Concepts Covered

### 📌 Page Replacement
Algorithms supported:
- FIFO
- LRU
- Optimal

Required Inputs:
- Frame Count (1–5)
- Page Request String (comma-separated)

Example:
```
Frames: 3
Pages: 7,0,1,2,0,3,0,4,2,3,0,3,2
```

---

### ⏱ CPU Scheduling
Algorithms supported:
- FCFS (Non-preemptive)
- Round Robin (Preemptive)

Required Inputs:
- Arrival & Burst Time per process
- Time Quantum (only for RR)

Example format:
```
0,5
1,3
2,8
3,6
```

---

## 🎮 Controls

| Control | Action |
|--------|--------|
| ▶ Next | Move one animation step forward |
| ◀ Back | Go to previous step |
| ⏮ Start | Go to first step |
| ⏭ End | Go to last step |
| ⏸ / ▶ | Auto-play / pause |
| Speed Slider | Adjust execution speed |
| Reset | Clear everything and restart |

Keyboard shortcuts:
| Key | Action |
|----|--------|
| → | Next |
| ← | Back |
| Space | Pause/Play |
| Home | First step |
| End | Final step |
| R | Reset |

---

## 🎨 Color Coding

### 🧩 Page Replacement Mode
| Color | Meaning |
|------|---------|
| 🟩 Light Green | HIT — Page exists in memory |
| 🟥 Light Red | MISS + Replacement happened |
| 🟦 Blue/Violet | Page currently in frame |
| ⚪ White | Empty frame |
| 🟨 Yellow Border | Current page being referenced |
| ✓ / ✗ Icons | HIT / MISS indicator |

---

### ⏱ CPU Scheduling Mode
| Color | Meaning |
|------|---------|
| 🟩 Green | Running process |
| 🟨 Yellow | Ready/waiting process |
| 🔵 Blue | Current timeline animation |
| 🟪 Purple | Process segment in Gantt chart |
| ⚪ Gray | Idle period or completed |

---

## 📊 Output

### Page Replacement
- Frame-by-frame visualization
- Live HIT / MISS count
- Hit ratio & fault ratio

### CPU Scheduling
- Auto-generated Gantt chart
- Waiting time & turnaround time (average)
- Execution timeline updates

---

## 📤 Export Options

| Format | Use |
|-------|----|
| PNG | Visualization snapshot |
| JSON | Full state & stats — debugging/analysis |
| CSV | Useful for assignment reports & Excel |

Timestamps added to export filenames ✅

---

## ❗ Error Handling
- Invalid numbers or empty input triggers highlighted warnings
- Frames > 5 not allowed
- RR mode requires time quantum
- Incorrect process input format prompts correction

---

## 🧩 Educational Usage
Great for:
- Assignments ✅
- Lab demos ✅
- Mini-projects ✅
- Viva presentations ✅

Helps students learn:
- Memory management in paging
- Scheduling behavior with time progression
- Performance interpretation using statistics

---

## 👨‍💻 Tech Stack

| Component | Choice |
|----------|--------|
| Frontend | HTML5, CSS3, JavaScript (ES6) |
| Visualization | Canvas & DOM animations |
| Frameworks | ❌ None |
| Backend | ❌ None |

Runs fully offline ✅

---

## 📌 How to Contribute

1. Fork project  
2. Create feature branch  
3. Commit improvements  
4. Open a Pull Request 🚀

---

## 🏆 Authors & Credits

Developed as a practical educational tool for OS hands-on visualization and animation learning.

