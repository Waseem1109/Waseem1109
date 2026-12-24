### Waseem Sajjad

I'm a robotics engineer in Multan, Pakistan. I work on localization and sensor fusion for robots that can't rely on GNSS, mostly with IMU, LiDAR and cameras. I also write firmware and run field tests.

[Portfolio](https://waseem1109.github.io) | [LinkedIn](https://www.linkedin.com/in/waseem-sajjad-762956133/)

#### Projects

**[Hitchpoint](https://github.com/Waseem1109/hitchpoint)** (simulation)
An autonomous truck and trailer in ROS 2 and Gazebo. It localizes on a LiDAR map with 2.7 cm RMSE over 2.6 km without GNSS. The map is ideal, so expect worse on a real one. I also compared 8 LiDAR SLAM and LIO methods on it.

**Sewer inspection probe** (TechCore)
I lead the team. I wrote the code that rebuilds the probe's path inside the pipe from IMU data and finds the bends. We checked it against GPS in two field trials.

**Drone swarm** (NUST)
I designed the encrypted LoRa mesh for 5 drones (ESP32, SX1278) and the formation control on ROS 2 and PX4. [Flight video](https://waseem1109.github.io/#p-air)

**Warehouse robots** (freelance)
Fleet software for 10-12 robots with Open-RMF and Nav2. The robots switch localization method when the LiDAR scan stops matching the map. I also built a prototype that makes them stop for people and cranes.

#### Now
Running Hitchpoint on a map built by SLAM instead of the ideal one. Learning German (A1).

#### Tools
C++, Python, ROS 2, Nav2, robot_localization, FAST-LIO2, LIO-SAM, Cartographer, PX4, Gazebo, Docker, ESP32, STM32, Jetson
