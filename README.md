# 🏦 Banker's Algorithm Simulator

An interactive, browser-based simulator for the **Banker's Algorithm**, the
classic operating-systems technique for **deadlock avoidance**.

**Live demo:** https://vatstanu05-alt.github.io/bankers-algorithm-simulator/

## Features

- Editable **Allocation**, **Max**, and **Available** matrices
- Supports up to 8 processes and 5 resource types
- **Need** matrix calculated automatically (`Need = Max − Allocation`)
- **Safety algorithm**: checks whether the system is in a safe state and shows
  the safe sequence with step-by-step working
- **Resource-request algorithm**: tests whether a request from a process can
  be safely granted or must be denied
- Responsive layout with automatic light and dark mode

## How to use

1. Set the number of processes and resources.
2. Enter or edit the matrices (a classic 5-process, 3-resource example is
   preloaded).
3. Click **Check safe state** to run the safety algorithm.
4. Choose a process, enter a request vector, and click **Test request**.

## Tech

Plain HTML, CSS, and JavaScript in a single file. No dependencies or build
step. Just open `index.html` in a browser.

## License

MIT
