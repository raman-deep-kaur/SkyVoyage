# Flight Route Optimization Tool

## Overview

The Flight Route Optimization Tool is a C++ application designed to find the most efficient routes between airports using Dijkstra's algorithm. This tool allows users to minimize travel time, cost, or both, and handle layovers effectively.

## Features

- **Graph Representation**: Uses an adjacency list to represent airports and routes.
- **Dijkstra's Algorithm**: Computes the shortest path based on time, cost, or stops.
- **Dynamic Data Loading**: Loads airport and route data from CSV files.
- **GUI Integration**: Designed for future integration with a graphical user interface (GUI).

## Installation

### Prerequisites

- **C++ Compiler**: Ensure you have a C++ compiler installed (e.g., GCC, Clang).
- **CMake**: Required for building the project.



   Place your `airports.dat` and `routes.dat` files in the `data/` directory. Ensure that the data files follow the correct format.



## Project Structure

- `src/` - Contains the source code files.
- `data/` - Data files used for the application (e.g., `airports.dat`, `routes.dat`).
- `CMakeLists.txt` - CMake build configuration file.
- `README.md` - This file.
