### Waseem Sajjad · Robotics engineer, localisation and multi-sensor fusion

I work on the part of robotics that keeps a robot knowing where it is when GNSS is weak or gone: IMU, GNSS/RTK, LiDAR and camera fusion, SLAM evaluation, and the firmware and field tests around them. Six years across sewer inspection probes, warehouse AMRs, drone swarms and autonomous vehicles, most of it on real hardware.

**Portfolio:** [waseem1109.github.io](https://waseem1109.github.io) · **LinkedIn:** [waseem-sajjad](https://www.linkedin.com/in/waseem-sajjad-762956133/) 
Based in Multan, Pakistan · open to relocation in Europe (EU Blue Card eligible)

#### Selected work

| Project | What it shows | Evidence |
|---|---|---|
| [**Hitchpoint**](https://github.com/Waseem1109/hitchpoint): autonomous truck-trailer | Lidar map localisation in an EKF, **2.7 cm RMSE** over 2.6 km without GNSS (ideal map); benchmark of **8 lidar SLAM/LIO methods** under GNSS loss; hitch-angle EKF at **0.22°** | Simulation (ROS 2, Gazebo), scored against ground truth |
| **Sewer inspection probe** (TechCore) | Trajectory reconstruction inside the pipe from IMU signal patterns, with automatic bend detection | Real hardware, field trials against GPS |
| **Drone swarm over a custom LoRa mesh** (NUST) | TDMA mesh protocol with AES-128-GCM on ESP32 + SX1278; decentralised formation control on ROS 2 + PX4; multi-vehicle ground station | [Real flight tests](https://waseem1109.github.io/#work) |
| **Warehouse AMR fleet** (freelance) | Localisation that switches method when the LiDAR-to-map match drops; YOLO + LiDAR yielding to cranes and people; Open-RMF, Nav2 | 10–12 real robots |

#### Currently
- Localising Hitchpoint on a map built by SLAM instead of an ideal map, with repeated runs
- Learning German (A1 → B1)

#### Tools
C++ · Python · ROS 2 · Nav2 · robot_localization · FAST-LIO2 / LIO-SAM / Cartographer · PX4 · Gazebo · Docker · ESP32 / STM32 / Jetson
