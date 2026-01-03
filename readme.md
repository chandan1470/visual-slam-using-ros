# Visual SLAM Using ROS (Gazebo + RViz) 

This repository documents my MSc project focused on **Visual SLAM pipeline exploration** using **ROS**, **Gazebo**, and **RViz**. The project develops a simulation-based framework integrating a vehicle model equipped with **3D LiDAR, IMU, and a monocular camera**, evaluated across two environments: a **simple walls scenario** and a **complex city environment**.

The work emphasizes **sensor integration, simulation setup, and data visualization**, alongside a basic SLAM pipeline used to publish point cloud maps and validate system behaviour. Sensor streams and map outputs are visualized in RViz, enabling qualitative evaluation of performance differences between simple and complex environments.

While the SLAM logic remains intentionally basic, the framework demonstrates a **cost-effective and extensible platform for SLAM experimentation**, suitable for future extensions such as loop closure, improved sensor fusion, and dynamic obstacle handling.

## Demo
- Video: `assets/demo.mp4`
- Report: `report/Report.pdf`

## Overview
A simulated vehicle equipped with:
- 3D LiDAR (point clouds)
- IMU (orientation/motion signals)
- Monocular camera (image stream)

The system is run in Gazebo and visualized in RViz to validate sensor streams and basic map publishing.

## Technical Scope & Contributions

- Configured and validated a ROS–Gazebo simulation with a sensor-equipped vehicle (3D LiDAR, IMU, monocular camera)
- Integrated and visualized multi-sensor data streams in RViz
- Implemented and evaluated a basic SLAM pipeline publishing `PointCloud2` maps to the `/map` topic
- Tested the system in both simple (walls) and complex (city) environments
- Analysed system behaviour, limitations, and performance differences across environments


## Results Snapshot
From the experiments (vehicle remained static during runs):
- LiDAR frame rate: **~30 FPS (Walls)**, **~25 FPS (City)**
- Map accuracy (RMSE): **0.05 m (Walls)**, **0.12 m (City)**

(See the report for details and figures.)

## Key ROS Topics
- Input: `/points_raw` (LiDAR point cloud)
- Output: `/map` (published `PointCloud2` map)

## Limitations & Future Work

### Current Limitations

- The simulated vehicle remained static during experiments, which constrained evaluation of trajectory estimation, odometry drift, and long-term localization stability.
- The SLAM component was intentionally kept lightweight, focusing on sensor data ingestion and map publication without implementing loop closure, global optimization, or advanced multi-sensor fusion.
- Mapping accuracy and robustness were evaluated qualitatively; no ground-truth trajectory or quantitative benchmarking was performed.
- Use of a monocular camera introduces sensitivity to scene texture, illumination changes, and scale ambiguity, which were not explicitly addressed in the current setup.
- Performance and noise characteristics differed noticeably between simple and complex environments, highlighting limitations in scalability without further algorithmic refinement.

### Future Extensions

- Integrate established SLAM frameworks such as **ORB-SLAM2** or **RTAB-Map** to enable robust localization, loop closure, and global map optimization.
- Introduce controlled vehicle motion and trajectory logging to support quantitative evaluation of localization accuracy and drift.
- Incorporate tighter sensor fusion strategies combining LiDAR, IMU, and visual data for improved robustness in complex environments.
- Extend the framework to handle dynamic obstacles and evaluate performance under realistic urban scenarios.


# References & Attribution

This project is based on exploration and modification of existing open-source ROS simulation frameworks:

- SLAMEnvironment  
  https://github.com/BelalElhossany/SLAMEnvironment

- vehicle_sim  
  https://github.com/yukkysaito/vehicle_sim

All credit for the original simulation environments and ROS packages goes to the respective authors.
