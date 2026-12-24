# Dhaka City Navigation and Ambulance Dispatch System 

A C++ based **Dhaka City Navigation System** that uses Graph Data Structures and Shortest Path Algorithms to find optimal routes between different areas of Dhaka, locate nearby hospitals, and simulate ambulance emergency dispatch.

## Project Overview

The Dhaka City Navigation System is a console-based application designed to make navigation and emergency hospital searches easier across Dhaka.

The system represents Dhaka as a weighted, undirected graph, where locations are vertices and roads are edges with distances measured in kilometers.

It implements **Dijkstra's Algorithm** and **Breadth-First Search (BFS)** to provide different navigation solutions.

## Features

The application provides five main functionalities:

### 1. Place-to-Place Navigation
- Find the shortest-distance route between two locations.
- Display the complete route.
- Calculate total road distance.
- Show the number of stops along the route.

### 2. Nearest Hospital Finder
- Find the nearest hospitals based on the user's current location.
- Display the top 4 nearest hospitals.
- Show hospital specialties and locations.
- Calculate total distance, including the estimated walking distance to the hospital gate.

### 3. Place-to-Hospital Navigation
- Select a starting location.
- Choose a hospital from the available list.
- Find the shortest route to the selected hospital.
- Display road distance and walking distance separately.

### 4. Fewest Stops Navigation
- Uses Breadth-First Search (BFS).
- Finds a route with the minimum number of stops.
- Displays the route and its total road distance.

### 5. Ambulance Emergency System
- Simulates an ambulance emergency dispatch.
- Collects patient name and medical condition.
- Automatically identifies the nearest hospital.
- Displays hospital contact information.
- Provides up to 3 backup hospitals.
- Estimates ambulance arrival time using an assumed average speed of 40 km/h.
- Displays emergency contact numbers.

## Locations Covered

The system includes 19 locations across Dhaka:

- Mirpur
- Uttara
- Gulshan
- Banani
- Mohakhali
- Farmgate
- Dhanmondi
- Shahbag
- Motijheel
- Old Dhaka
- Jatrabari
- Rampura
- EWU
- Badda
- Khilgaon
- Tejgaon
- Malibagh
- Demra
- Narayanganj

## Hospital Database

The project includes 19 predefined hospital entries with information such as:

- Hospital name
- Medical specialty
- Contact number
- Associated location
- Walking distance to the hospital gate

## Algorithms & Data Structures

| Algorithm / Data Structure | Purpose |
|---|---|
| Graph (Adjacency List) | Represents Dhaka's road network |
| Dijkstra's Algorithm | Finds the shortest-distance route |
| Breadth-First Search (BFS) | Finds the route with the fewest stops |
| Priority Queue | Efficiently processes shortest-path candidates |
| Queue | Supports BFS traversal |
| Vector | Stores graph connections, paths, and hospital data |
| Sorting | Ranks hospitals by total distance |

## Technologies Used

- **Language:** C++
- **Core Concepts:** Graph Theory, Shortest Path Algorithms, Data Structures
- **Standard Libraries:** iostream, vector, queue, string, algorithm, iomanip, ctime

##  Installation & Execution

### Prerequisites

You need a C++ compiler such as:
- GCC / G++
- MinGW
- Visual Studio Code with a C++ compiler configured

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
```

### 2. Navigate to the Project Directory

```bash
cd YOUR-REPOSITORY
```

### 3. Compile the Program

```bash
g++ -std=c++11 main.cpp -o navigation
```

### 4. Run the Program

**Windows:**
```bash
navigation.exe
```

**Linux / macOS:**
```bash
./navigation
```

## How to Use

After running the program, a menu will appear:

```text
Navigation System
---------------------------------------------
[1] Place to Place
[2] Nearest Hospital from my Location
[3] Place to Hospital
[4] Fewest Stops
[5] AMBULANCE EMERGENCY
[0] Exit
---------------------------------------------
Choose:
```

Select an option from 0 to 5 and follow the instructions displayed in the terminal.

For location-based operations, enter the corresponding location ID from the displayed location list.

## Limitations

- Road distances are predefined and do not represent live road conditions.
- Ambulance arrival times are estimates based on a fixed average speed of 40 km/h.
- The system does not integrate with GPS or real-time traffic services.
- Hospital information and contact numbers are predefined and should be independently verified.
- The application currently operates through a command-line interface.

## Future Improvements

- Integrate Google Maps or OpenStreetMap APIs.
- Add real-time traffic information.
- Implement GPS-based current location detection.
- Develop a graphical user interface (GUI).
- Add dynamic hospital availability and emergency service information.
- Improve ambulance route optimization using real-time traffic conditions.

##  Project Information

**Project Name:** Dhaka City Navigation And Ambulance Dispatch System  
**Language:** C++  
**Project Type:** Academic / Data Structures & Algorithms Project

---

*Developed as an academic project to demonstrate the practical implementation of Graph Theory, Dijkstra's Algorithm, and Breadth-First Search in a real-world navigation scenario.*
