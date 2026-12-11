# ⚡ FlowViz — Interactive Algorithm & Data Structure Visualizer

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=3B82F6&center=true&vCenter=true&width=750&lines=Visualize+Algorithms+Step+by+Step;Understand+DSA+Through+Interaction;Learn+Sorting%2C+Graphs%2C+DP+and+More;Turn+Complex+Logic+Into+Visual+Stories" alt="FlowViz animated tagline" />
</p>

<p align="center">
  <a href="https://flow-viz.vercel.app/">
    <img src="https://img.shields.io/badge/Live%20Demo-FlowViz-3B82F6?style=for-the-badge&logo=vercel&logoColor=white" alt="Live Demo" />
  </a>
  <img src="https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React" />
  <img src="https://img.shields.io/badge/Vite-7-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/D3.js-Visualization-F9A03C?style=for-the-badge&logo=d3.js&logoColor=white" alt="D3.js" />
  <img src="https://img.shields.io/badge/Tailwind%20CSS-Styling-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/Framer%20Motion-Animations-0055FF?style=for-the-badge&logo=framer&logoColor=white" alt="Framer Motion" />
</p>

<p align="center">
  **Understand algorithms visually. Explore data structures interactively. Learn DSA with FlowViz.**
</p>

---

## 📌 Overview

**FlowViz** is an interactive algorithm and data structure visualization platform designed to make learning complex DSA concepts easier and more intuitive.

Instead of simply reading algorithm explanations or looking at code, users can explore how algorithms work through step-by-step visualizations, animated transitions, and code examples.

Built using **React, D3.js, Framer Motion, and Tailwind CSS**, FlowViz transforms abstract algorithmic concepts into interactive visual experiences.

## ✨ Key Features

### 🔄 Algorithm Visualization
- Step-by-step sorting algorithm demonstrations.
- Interactive searching visualizations.
- Graph traversal and graph algorithm demonstrations.
- Dynamic programming visualizations using arrays and tables.
- Animated backtracking and greedy algorithm demonstrations.

### 🧠 Data Structures & Algorithms
Explore a wide range of DSA topics:

| Category | Examples |
|---|---|
| Sorting | Bubble Sort, Selection Sort, Insertion Sort, Merge Sort, Quick Sort, Heap Sort |
| Searching | Linear Search, Binary Search, Jump Search, Interpolation Search |
| Graphs | BFS, DFS, Dijkstra's, Prim's, Kruskal's, Bellman-Ford |
| Dynamic Programming | Fibonacci, 0/1 Knapsack, LCS, Coin Change, Edit Distance |
| Backtracking | N-Queens, Sudoku Solver, Rat in a Maze, Subset Sum |
| Greedy | Greedy algorithm concepts and visualizations |
| Divide & Conquer | Algorithm explanations and visualizations |
| Branch & Bound | Branch and Bound concepts and visualizations |
| Strings | String algorithm concepts and visualizations |
| Hashing | Hashing algorithms and concepts |
| Bit Manipulation | Bit manipulation concepts and visualizations |
| Number Theory | Number theory algorithms and concepts |
| Game Search | Game search concepts and visualizations |
| Data Structures | Arrays, Stacks, Queues, Linked Lists, Heaps, Trees |

### 📊 Real-Time Visual Feedback
- Watch algorithm operations as they execute.
- Track comparisons, swaps, passes, and other algorithm-specific progress.
- Observe highlighted elements, graph nodes, and traversal paths.
- Follow dynamic programming table updates.

### 💻 Multi-Language Code Examples
Explore algorithm implementations and code examples in:
- Java
- Python
- C++
- JavaScript

### 🎨 Interactive User Experience
- Animated transitions using Framer Motion.
- Data-driven visualizations using D3.js.
- Responsive interface with Tailwind CSS.
- Dedicated overview and visualization pages.
- Navigation between different DSA topics.

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Frontend | React.js 19 |
| Build Tool | Vite |
| Data Visualization | D3.js |
| Animations | Framer Motion |
| Styling | Tailwind CSS |
| Routing | React Router DOM |
| Icons | Lucide React, React Icons |
| Language | JavaScript |
| Code Examples | Java, Python, C++, JavaScript |
| Version Control | Git, GitHub |
| Deployment | Vercel |

## 📁 Project Structure

```text
FlowViz/
│
├── public/
│   └── vite.svg
│
├── src/
│   │
│   ├── assets/                  # Static assets
│   │
│   ├── components/              # Reusable UI and visualization components
│   │   ├── AboutUs.jsx
│   │   ├── DP.jsx               # Dynamic programming visualization
│   │   ├── DoubtForm.jsx
│   │   ├── Features.jsx
│   │   ├── Footer.jsx
│   │   ├── Greedy.jsx
│   │   ├── Hero.jsx
│   │   ├── Navbar.jsx
│   │   ├── Search.jsx           # Searching visualization
│   │   └── Sort.jsx             # Sorting visualization
│   │
│   ├── data/
│   │   └── codes.js             # Algorithm code examples
│   │
│   ├── pages/                   # Algorithm and topic pages
│   │   ├── Home.jsx
│   │   ├── About.jsx
│   │   ├── ContactUs.jsx
│   │   ├── SortingOverview.jsx
│   │   ├── SortingVisualizer.jsx
│   │   ├── SearchingOverview.jsx
│   │   ├── SearchingVisualizer.jsx
│   │   ├── GraphOverview.jsx
│   │   ├── GraphVisualization.jsx
│   │   ├── DPOverview.jsx
│   │   ├── DPVisualizer.jsx
│   │   ├── GreedyOverview.jsx
│   │   ├── GreedyVisualizer.jsx
│   │   ├── BacktrackingOverview.jsx
│   │   ├── BacktrackingVisualizer.jsx
│   │   ├── StringOverview.jsx
│   │   ├── StringVisualizer.jsx
│   │   ├── DivideAndConquerOverview.jsx
│   │   ├── DivideAndConquerVisualizer.jsx
│   │   ├── BNBOverview.jsx
│   │   ├── BNBVisualizer.jsx
│   │   ├── HashingOverview.jsx
│   │   ├── HashingVisualizer.jsx
│   │   ├── BitOverview.jsx
│   │   ├── BitVisualizer.jsx
│   │   ├── NumberOverview.jsx
│   │   ├── NumberVisualizer.jsx
│   │   ├── GameOverview.jsx
│   │   ├── GameVisualizer.jsx
│   │   ├── DataStructuresOverview.jsx
│   │   ├── ArrayOverview.jsx
│   │   ├── ArrayAlgorithms.jsx
│   │   ├── StackOverview.jsx
│   │   ├── StackVisualizer.jsx
│   │   ├── QueueOverview.jsx
│   │   ├── QueueAlgorithms.jsx
│   │   ├── LLOverview.jsx
│   │   ├── LLAlgorithms.jsx
│   │   ├── HeapOverview.jsx
│   │   ├── HeapAlgorithms.jsx
│   │   ├── TreeOverview.jsx
│   │   └── TreeAlgorithms.jsx
│   │
│   ├── App.jsx                  # Application routing
│   ├── App.css                  # Application styles
│   ├── index.css                # Global styles
│   └── main.jsx                 # React entry point
│
├── index.html
├── package.json
├── package-lock.json
├── vite.config.js
├── tailwind.config.js
├── postcss.config.js
├── eslint.config.js
├── .gitignore
└── README.md
```

## 🖼️ Screenshots

<p align="center">
  <b>FlowViz — Home Page</b>
</p>

<p align="center">
  <img width="1912" height="992" alt="image" src="https://github.com/user-attachments/assets/c68ae4b4-4672-44dd-8dd1-e0ebaaee7664" />

</p>

<p align="center">
  <b>Sorting Algorithm Visualization</b>
</p>

<p align="center">
  <img width="1501" height="711" alt="image" src="https://github.com/user-attachments/assets/71281770-d5b9-42cf-b6e4-90da723bf1be" />

</p>

<p align="center">
  <b>Graph Algorithm</b>
</p>

<p align="center">
  <img src="PASTE_GRAPH_VISUALIZER_SCREENSHOT_URL_HERE" alt="FlowViz Graph Visualizer" width="90%" />
</p>

<p align="center">
  <b>Dynamic Programming Visualization</b>
</p>

<p align="center">
 <img width="1887" height="897" alt="image" src="https://github.com/user-attachments/assets/5e3383e4-7ed1-4c40-8611-074405c28309" />

</p>

## 🚀 Live Demo

Explore FlowViz and start visualizing algorithms:

<p align="center">
  <a href="https://flow-viz.vercel.app/">
    <img src="https://img.shields.io/badge/⚡%20Explore%20FlowViz-Open%20Live%20Application-3B82F6?style=for-the-badge&logo=vercel&logoColor=white" alt="Explore FlowViz" />
  </a>
</p>

## ⚙️ Installation & Setup

Follow these steps to run FlowViz locally.

### 1. Clone the Repository

```bash
git clone https://github.com/Sangeeta-20-stack/FlowViz.git
cd FlowViz
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Start the Development Server

```bash
npm run dev
```

### 4. Open in Browser

Open the local URL displayed in your terminal (usually `http://localhost:5173`).

## 📦 Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Starts the Vite development server |
| `npm run build` | Creates the production build |
| `npm run preview` | Previews the production build locally |
| `npm run lint` | Runs ESLint checks |

## 🎯 Project Goal

The goal of FlowViz is to make Data Structures and Algorithms more approachable by connecting theoretical concepts with interactive visual learning.

By combining algorithm explanations, code examples, and animated demonstrations, the platform helps learners build a clearer understanding of how algorithms work internally.

## 🔮 Future Enhancements

- Add more algorithm visualizations.
- Expand interactive input customization.
- Introduce additional data structure operations.
- Improve learning exercises and practice challenges.
- Add more detailed complexity comparisons.

## 👩‍💻 Developer

**Sangeeta Kundu**

B.Tech Information Technology | Full-Stack Developer

- LinkedIn: [Sangeeta Kundu](https://www.linkedin.com/in/sangeeta-kundu-785b4a349/)
- GitHub: [@Sangeeta-20-stack](https://github.com/Sangeeta-20-stack)

---

<p align="center">
  💡 <b>Making algorithms easier to understand, one visualization at a time.</b>
</p>

<p align="center">
  ⭐ If FlowViz helps you learn DSA, consider giving this repository a star!
</p>
