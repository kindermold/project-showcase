# 🚁 VANTAGE: Air–Ground Search & Rescue, Perception and Operator Interface

**Subject:** 41068 Robotics Studio 1 (UTS, 2026) · **Team:** 5 students
**My role:** Sensing and perception, plus the operator interface

![Operator interface](media/operator-ui.png)
<!-- Suggested image: the RViz operator interface (Fig. 1 in section 4.3.4 of the report) -->

▶️ **Demo video:** [Watch on YouTube](ADD-LINK-HERE)

## Overview
VANTAGE is a simulated air–ground system for finding and helping casualties in forested terrain, built for a defence-training scenario. A **Parrot drone** flies a search route and finds people with **thermal and RGB-D cameras**. It confirms a casualty only when both sensors agree. Then it either drops a simulated medical package or, if no safe aerial route exists, hands the casualty location to a **Husky ground robot**. The Husky stays still until the drone has returned and landed.

**Final results (6 full-mission runs in the 50 × 50 m forest world):** 3 package drops, 3 no-drop handoffs to the Husky, and 5 of 6 safe landings. In the sixth run the drone caught an unsafe tilt and stopped safely. In live perception testing, **all 4 casualties were confirmed with 0 false confirmations**.

## What I built

### Thermal candidate detection
- Added a **thermal camera** to the drone model (URDF/xacro, Gazebo plugin, ROS bridge)
- Wrote `thermal_candidates.py`, which **groups hot pixels (>300 K) into blobs** of at least 8 pixels and scores confidence up to body temperature (310 K)
- The thermal camera has no depth, so I **mapped each thermal pixel onto the RGB-D depth image** using the ratio of the two cameras' focal lengths, and projected detections into world coordinates. Stale depth (>0.7 s) is rejected, with a flat-ground fallback beyond depth range.

### RGB-D classifier
- Built an **OpenCV colour-and-depth pipeline** (`rgbd_classifier.py`, `rgbd_perception.py`) that finds coloured vest panels and classifies each person as **ally or enemy** (blue/red) and **prone or upright** (posture from panel height above ground)
- **Paired RGB and depth frames by timestamp** so every detection is placed at the correct 3D position
- Publishes annotated, labelled bounding-box images for the live camera feed

### Downward sensing and person registry
- A **downward depth camera** that measures ground clearance and builds a 6 × 6 m traversability grid, used by the delivery safety gate
- A **person registry** that tracks everyone seen during a flight. People are created only from RGB-D sightings, and thermal readings only confirm existing entries, which avoids false or badly placed people.

### Operator interface (RViz)
- **Map markers** for every person (colour = side, shape = posture, rings = confirmed/unresolved), heat-only detections, the full flight trail and a landing-clearance marker
- A custom **C++ RViz "Drone Status" panel** with a health banner, mission phase, flight data (altitude, speed, distance from home) and a live target table
- An `operator_status` node that combines many topics into one clean message for the UI

### Simulation world
- Added the **coloured target panels and heat values** to the people models in the demo world so the sensors could detect them

## Testing
- **95 unit tests** across my components: thermal (17), RGB-D (18), registry (10), downward sensing (19), UI (31)
- Multi-angle detection checks using manual flight control
- Integrated into the team's full mission runs, with logs and rosbag evidence

## Limitations I identified
- Every simulated person has the same temperature, so thermal works as a simple yes/no check. Real bodies and real heat sources (vehicles, fire) would need more nuanced scoring.
- The bright vest panels are deliberately unrealistic. The next step is detecting subtler uniform markings, likely with a learned detector instead of colour rules.
- Projection assumes the drone flies level, which holds for this simulated drone but not for a real airframe
- The RGB-D node dropped some frames under heavy rendering load

## Tools
`ROS 2 Humble` · `Ignition Gazebo Fortress` · `Nav2` · `RViz` · `Python` · `C++` · `OpenCV` · `NumPy` · `pytest` · `Git`
