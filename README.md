# 🤖 CyberAgent — Wumpus World Logic Engine

> A propositional logic-based AI agent that navigates the classic Wumpus World environment using **CNF clause reasoning** and **resolution refutation inference**.

---

##  Overview

CyberAgent is an interactive browser-based simulation of the **Wumpus World** problem from AI literature. The agent explores a grid environment filled with hazards — pits and a Wumpus — and must retrieve gold using only its local percepts and a propositional Knowledge Base (KB) to reason about the world.

The simulation demonstrates core concepts from **Artificial Intelligence**:
- Knowledge representation in propositional logic
- CNF (Conjunctive Normal Form) clause encoding
- Resolution refutation for logical inference
- BFS-based safe-path navigation

---

## 🎮 Features

| Feature | Description |
|---|---|
| **Configurable Grid** | Adjustable rows (3–8) and columns (3–8) |
| **Variable Pit Density** | 10%–40% pit probability per cell |
| **Live Knowledge Base** | Real-time CNF clause buffer display |
| **Step / Auto Mode** | Manual step-through or automated simulation |
| **Inference Engine** | Resolution refutation to prove cell safety |
| **Telemetry Panel** | Score, moves, position, and inference count |
| **Propositional KB Panel** | Live view of known-safe cells and confirmed hazards |
| **Win / Lose Overlay** | Full-screen outcome with final score |

---

## 🧠 How the AI Works

### Percept-to-KB Pipeline

At each cell the agent visits, it perceives two signals:

- **Breeze** → At least one neighboring cell contains a pit
- **Stench** → At least one neighboring cell contains the Wumpus

These percepts are encoded as **CNF clauses** and added to the Knowledge Base.

```
Breeze at (r,c)    ⇒  P_(r-1)_c ∨ P_(r+1)_c ∨ P_r_(c-1) ∨ P_r_(c+1)
No Breeze at (r,c) ⇒  ¬P_(neighbor) for each neighbor
```

### Inference via Resolution Refutation

To determine if a cell `(r, c)` is **safe**, the engine attempts to **refute** the assumption that it is dangerous:

1. Temporarily assert `P_r_c` (assume pit exists) into a copy of the KB
2. Run the **resolution algorithm** — repeatedly resolve clause pairs
3. If the empty clause `{}` is derived → contradiction found → cell is **NOT a pit**
4. Repeat for `W_r_c` (Wumpus hypothesis)
5. If both are refuted → cell is **proved safe**

### Navigation

The agent uses **Breadth-First Search (BFS)** over the set of known-safe cells to find the nearest unvisited safe cell, moving one step at a time.

---

## 🗂️ Project Structure

```
wumpus-world/
└── index.html          # Single-file application (HTML + CSS + JS)
```

All logic, UI, and styles are contained in a single self-contained HTML file — no build step required.

---

## 🚀 Getting Started

### Prerequisites

- A modern web browser (Chrome, Firefox, Edge, Safari)
- No server, build tools, or dependencies required

### Running

```bash
# Option 1: Open directly
open index.html

# Option 2: Serve locally (optional)
npx serve .
# or
python3 -m http.server 8080
```

Then navigate to `http://localhost:8080` in your browser.

---

## 🕹️ Usage Guide

### Controls

| Control | Action |
|---|---|
| **ROWS / COLS** | Set grid dimensions (3–8) |
| **PIT DENSITY** | Adjust probability of pits spawning (10–40%) |
| **Initialize** | Generate a new random environment and reset agent |
| **Step** | Execute one agent decision step |
| **Auto** | Run the simulation continuously at selected speed |
| **STOP** | Halt auto-simulation |
| **Simulation Speed** | Adjust auto-run speed (1 = slowest, 10 = fastest) |

### Reading the UI

```
┌─────────────────────────────────────────────────────┐
│  LEFT PANEL          CENTER           RIGHT PANEL    │
│  ─────────────        ──────          ─────────────  │
│  Parameters          Status Bar       Telemetry      │
│  KB Log              Grid View        Propositional  │
│                      Inference Log    KB State       │
│                                       CNF Buffer     │
└─────────────────────────────────────────────────────┘
```

### Cell Legend

| Symbol | Meaning |
|---|---|
| 🤖 | Agent (current position) |
| 💥 | Agent (dead) |
| 🏆 | Gold |
| 👹 | Wumpus (revealed after game ends) |
| 🕳️ | Pit (revealed after game ends) |
| ✓ | Confirmed safe, unvisited |
| 💨 | Breeze percept |
| 🤢 | Stench percept |

---

## ⚙️ Game Rules & Scoring

| Event | Score Change |
|---|---|
| Each move | −1 |
| Falling into a pit | −1000 |
| Killed by Wumpus | −1000 |
| Grabbing gold | +1000 |

The agent starts at `(rows-1, 0)` — the bottom-left corner — which is always guaranteed safe.

---

## 🧩 Core Architecture

### Global State (`G`)

```javascript
G = {
  rows, cols,          // Grid dimensions
  cells[][],           // 2D array of cell objects
  agent: {r, c},       // Agent position
  gold, wumpus,        // Entity positions
  alive,               // Agent survival status
  hasGold,             // Gold retrieval flag
  score, moves,        // Performance metrics
  gameActive,          // Simulation running flag
  pitDensity           // Pit spawn probability
}
```

### Knowledge Base (`KB`)

```javascript
KB = {
  safeSet,        // Set of confirmed safe cell keys "r,c"
  pitSet,         // Set of confirmed pit cells
  wumpusCell,     // Confirmed Wumpus location (or null)
  breezeSet,      // Cells where breeze was perceived
  stenchSet,      // Cells where stench was perceived
  visitedSet,     // All visited cell keys
  clauses,        // Array of CNF clause arrays (each clause = array of literals)
  inferenceSteps  // Total inference operations performed
}
```

### Key Functions

| Function | Role |
|---|---|
| `initGame()` | Resets all state and generates a new world |
| `percieveAndUpdate()` | Reads percepts and updates KB at current cell |
| `addClause(literals)` | Adds a disjunctive clause to the KB |
| `refute(literal)` | Runs resolution refutation on the KB |
| `askKB_safe(r, c)` | Checks if a cell can be proved safe |
| `propagateKnowledge()` | Extracts unit clauses to update confirmed hazards |
| `agentStep()` | Executes one decision cycle |
| `findNextTarget()` | BFS to find the nearest safe unvisited cell |
| `moveTo(r, c)` | Moves agent and checks for hazards |
| `renderGrid()` | Re-renders the visual grid |

---

## 📚 AI Concepts Demonstrated

- **Knowledge-Based Agent** — The agent acts based on a logical KB, not hard-coded rules
- **Propositional Logic** — World facts expressed as propositional sentences
- **CNF Encoding** — All clauses stored in Conjunctive Normal Form for resolution
- **Resolution Refutation** — Proof by contradiction to derive new facts
- **Completeness vs. Tractability** — The resolution procedure is capped at 100 iterations to remain interactive
- **Safe Exploration** — The agent only visits cells it can logically prove are safe

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| **HTML5** | Structure |
| **Tailwind CSS v3** | Utility-first styling |
| **Vanilla JavaScript (ES6+)** | Game logic and inference engine |
| **Google Fonts** | Inter, Space Grotesk, JetBrains Mono |
| **Material Symbols** | UI icons |

No frameworks. No build step. No `npm install`.

---

## 📄 License

This project is open source. Feel free to use, modify, and distribute for educational and personal purposes.

---

## 🙏 Acknowledgements

Wumpus World was originally introduced by **Gregory Yob (1973)** and popularized as an AI teaching tool by **Russell & Norvig** in *Artificial Intelligence: A Modern Approach*.
