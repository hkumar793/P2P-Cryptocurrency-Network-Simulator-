# P2P Cryptocurrency Network Simulator

> This project simulates a peer-to-peer cryptocurrency network, modeling nodes, transactions, blocks, and network events. It is designed for educational purposes and experimentation with blockchain concepts.

## Folder Structure

- `main.py` — Entry point for the simulation.
- `block.py` — Block structure and related logic.
- `event.py` — Event structure for simulation scheduling.
- `id_manager.py` — Unique ID generation for blocks, transactions, and events.
- `node.py` — Node structure, blockchain management, and network logic.
- `transaction.py` — Transaction structure and related logic.
- `requirements.txt` — Python dependencies.
- `design.png` — Flowchart of the simulation process.
- `report.pdf` — Contains experiment results and theory questions.
- `CS765_Spring2025_HW1.pdf` — Assignment specification.

## Setup Instructions

1. **Install Graphviz** (optional, for better blockchain visualization):  
   [Graphviz Download](https://graphviz.org/download/)

2. **Set up a Python virtual environment:**
   ```sh
   python3 -m venv myvenv
   source myvenv/bin/activate
   ```

3. **Install dependencies:**
   ```sh
   pip install -r requirements.txt
   ```

4. **(Optional) Install PyGraphviz for enhanced graph drawing:**
   ```sh
   pip install pygraphviz
   ```

5. **Run the simulation:**
   ```sh
   python3 main.py --z0 50 --z1 50 --n 10 --T 1000 --ttx 1 --tblk 100
   ```
   - `--z0`: Percentage of slow nodes
   - `--z1`: Percentage of low CPU nodes
   - `--n`: Number of nodes
   - `--T`: Maximum simulation time (seconds)
   - `--ttx`: Mean transaction interval (seconds)
   - `--tblk`: Mean block interval (seconds)

## Output

- A visualization of the blockchain/blocktree will open (if Graphviz is installed).
- Simulation statistics are printed to the terminal.
- Each node exports its blocktree to a text file after simulation.

## Features

- Randomized node properties (slow/fast, low/high CPU).
- Transaction and block propagation with network delays.
- Block validation and orphan block handling.
- Analysis of blockchain statistics and branch lengths.

## Notes

- All times are in seconds.
- The simulation may take time depending on the number of nodes and your device.
- The code is compatible with macOS and tested on Apple M2.