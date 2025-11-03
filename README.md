# OS Interactive Visualizer — Round Robin + LRU (Merged)

## 📌 Project Description

This project is a **web-based interactive Operating System simulator** designed to visualize and animate the combined behavior of:

✅ **Round Robin CPU Scheduling** (Preemptive)  
✅ **LRU Page Replacement** (Per-process or Global Memory Allocation)

The goal of this tool is to help students clearly **understand the relationship between CPU scheduling delays and memory faults**, and how page loads affect process turnaround time.

The simulator runs **completely offline** inside any modern web browser without server dependencies. It allows step-by-step execution and real-time monitoring of CPU, ready queue, context switching, memory frames, and page fault activity.

This project satisfies the requirements of the Operating Systems course under **Process Management** and **Memory Management** visualization topics.

---

## ✨ Feature Overview

### 🎛️ Interactive Controls
- Play, Pause, Step Forward, Step Backward, Reset
- Keyboard shortcuts for faster navigation
- Adjustable animation speed

### ⚙️ Simulation Customization
- Configure **time quantum** for RR
- Set **page load penalty** (blocking time after faults)
- Choose **Per-Process** or **Global LRU** memory allocation
- Custom process definitions:
  - Arrival time
  - CPU burst length
  - Frame allocation
  - Page reference sequences
- Built-in sample presets (Small / Medium / High Contention)

### 🎨 Real-Time Visual Animation
- CPU activity display
- Ready Queue updates on every tick
- Memory frame tiles per process
- **Eviction flash animation** for page replacement
- Context-switch highlights

### 📊 Live Execution Statistics
- Current simulation time
- Context switch count
- Page Faults (global + per process)
- Execution timeline events

### 📤 Export Support
- Export current canvas as **PNG**
- Export event trace as **JSON**
- Export event trace as **CSV** (for analysis)

---

## 🚀 How to Run
1. Download and open `index.html`
2. Run directly in browser — **No installation required**
3. Start simulation using controls on left panel

---

## 🧠 Learning Outcomes
Students can understand:
- RR scheduling flow and queue behavior
- How page faults interrupt CPU execution
- LRU decision-making for memory eviction
- Performance effects of changing quantum + frames
- CPU–Memory interdependency in multitasking OS

---

## ✅ Technology Stack
| Component | Technology |
|----------|------------|
| Interface + Logic | HTML5, CSS3, JavaScript (ES6+) |
| Animation | Canvas API |
| Dependencies | ✅ None |
| Platform | Cross-browser (Chrome, Edge, Firefox, Safari) |

---

## 📝 Author Details
**Name:** *Your Name*  
**Course:** Operating Systems Laboratory  
**Institution:** *Your College/University Name*  
**Year/Semester:** *YYYY*  

---

> This interactive platform provides a more intuitive and visual interpretation of OS concepts than static theoretical explanations, making learning more engaging and practical.

---
