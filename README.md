# Adaptive Path Planning and Collision Avoidance for Autonomous Vehicles on Unstructured Indian Roads

> Smart India Hackathon (SIH) Project | **Team Name:** Team SIH | **Team ID:** 22041

## Problem Statement

Most autonomous driving systems assume clear lane markings, standard signage, and predictable traffic flow. Indian roads are different — mixed traffic (cars, buses, auto-rickshaws, two-wheelers, pushcarts, pedestrians, and animals), unclear road edges, potholes, and informal driving behavior make traditional structured path-planning approaches unreliable.

This project prototypes and simulates an **adaptive path planning and collision avoidance system** for an autonomous vehicle navigating unstructured, mixed-traffic Indian road conditions in MATLAB/Simulink with RoadRunner scenario design.

## Objectives

- Model multi-sensor perception concepts (camera, LiDAR, radar) for diverse road users and obstacles.
- Plan safe, collision-free trajectories with real-time replanning.
- Handle missing lane markings, informal merging, sudden pedestrian movement, and unexpected obstacles.

## System Architecture

```text
Sensors (Camera / LiDAR / Radar)
        │
        ▼
   Perception Module ──► Object Detection & Classification
        │
        ▼
   Prediction Module ──► Short-term Trajectory Forecasting
        │
        ▼
   Path Planning ──► Collision-free Trajectory Generation
        │
        ▼
   Decision Logic (Stateflow) ──► Behavior Selection
        │
        ▼
   Vehicle Dynamics (Bicycle Model) ──► Motion Execution
```

## Tech Stack

| Component | Tool |
| :--- | :--- |
| Scenario Design | MathWorks RoadRunner |
| Sensor Modeling & Fusion | Automated Driving Toolbox |
| Planning & Decision Logic | Navigation Toolbox, Stateflow |
| Vehicle Behavior | Vehicle Dynamics Blockset / Simulink Bicycle Model |
| Detection & Trajectory Prediction | Deep Learning Toolbox |
| Simulation Environment | MATLAB / Simulink |

## Test Scenarios

Five MATLAB scenario scripts modeling realistic Indian road conditions:

1. **`scenario_village_road.m`** — Unmarked village road with irregular road edges.
2. **`scenario_urban_intersection.m`** — Unsignalized urban intersection with informal merging and mixed traffic.
3. **`scenario_highway_merge.m`** — Highway merge handling speed differentials from slow-moving vehicles.
4. **`scenario_market_area.m`** — Dense market area with high pedestrian and vendor density.
5. **`scenario_cattle_crossing.m`** — Sudden cattle-crossing event testing unpredictable obstacle response.

## Repository Structure

```text
SIH-project-prototype/
├── LICENSE
├── README.md
├── scenario_cattle_crossing.m
├── scenario_highway_merge.m
├── scenario_market_area.m
├── scenario_urban_intersection.m
└── scenario_village_road.m
```

## Getting Started

### Prerequisites
- MATLAB R2023b or later
- Automated Driving Toolbox
- Navigation Toolbox *(optional for extended planning)*
- Simulink / Stateflow *(for closed-loop integration)*

### Setup & Run
```bash
git clone https://github.com/deepak007679/SIH-project-prototype.git
cd SIH-project-prototype
```

Open MATLAB, navigate to the repository folder, and run any scenario script directly:
```matlab
scenario_village_road
```
You can also run `scenario_urban_intersection`, `scenario_highway_merge`, `scenario_market_area`, or `scenario_cattle_crossing`.

## Team

- **Team Name:** Team SIH
- **Team ID:** 22041

### Team Members
- Deepak R
- Roopa K
- Samarth
- Bharath L
- Dhanush D
- Chaitanya Bhat

## License

Licensed under the [MIT License](LICENSE). Built for the Smart India Hackathon (SIH) for academic and research purposes.
