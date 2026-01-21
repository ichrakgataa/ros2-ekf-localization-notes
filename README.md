# ROS 2 EKF Localization – Technical Notes (Humble)

## Overview
This repository provides a concise technical overview of a mobile robot localization architecture implemented in ROS 2 (Humble). The system is based on sensor fusion using an Extended Kalman Filter (EKF) to improve pose estimation robustness by combining odometry, IMU, and LiDAR-based localization (AMCL).

This documentation was created independently to demonstrate practical understanding of ROS 2 localization concepts while respecting confidentiality constraints.


---

## Localization Problem
Accurate localization is essential for autonomous navigation. A mobile robot must continuously estimate its pose (x, y, θ) despite sensor noise and environmental disturbances.

Wheel odometry alone accumulates drift over time due to wheel slip and modeling errors. To address this limitation, probabilistic sensor fusion techniques are commonly used to combine complementary sensor data and correct long-term errors.
Note :Full autonomous navigation using Nav2 and Wheel slip detection and correction methods were used .
---

## Sensor Inputs
The localization pipeline relies on standard sensors used in indoor mobile robotics:

- **Wheel Odometry**  
  Provides high-frequency relative motion estimation but suffers from cumulative drift.

- **IMU**  
  Supplies angular velocity and linear acceleration, improving short-term orientation estimation and motion prediction.

- **LiDAR-based Localization (AMCL)**  
  Uses laser scans and a known map to provide global pose corrections at a lower frequency.

Each sensor contributes complementary information to the state estimation process.

---

## ROS 2 Architecture
The system follows a modular ROS 2 node-based architecture:

- Odometry publisher node  
- IMU publisher node  
- AMCL localization node  
- EKF fusion node  

Nodes communicate through ROS 2 topics, while TF is used to maintain a consistent relationship between reference frames. This design allows easy integration with navigation stacks such as Nav2.

---

## Extended Kalman Filter (EKF)
The Extended Kalman Filter is used to estimate the robot state in nonlinear systems.

The EKF operates in two phases:
- **Prediction**: estimates the next state using the robot motion model and odometry/IMU data.
- **Update**: corrects the predicted state using external measurements such as the AMCL pose.

This approach combines high-rate local sensing with global corrections, resulting in smoother and more reliable localization.

---

## Topics and TF Frames

### Main Topics
- `/odom` – raw wheel odometry  
- `/imu/data` – IMU measurements  
- `/amcl_pose` – global pose estimate  
- `/odom_ekf` – filtered localization output  

### TF Frames
- `map` – global reference frame  
- `odom` – local continuous frame  
- `base_link` – robot base frame  

Maintaining a correct `map → odom → base_link` TF tree is critical for stable localization and navigation.

---

## Simulation and Visualization
The localization architecture can be evaluated in simulation using:
- **Gazebo** for robot motion and sensor simulation
- **RViz** for visualization of TF frames, odometry paths, and pose estimates

RViz enables comparison between raw odometry and EKF-filtered output, allowing qualitative evaluation of localization performance.

---

## Possible Extensions
This architecture can be extended to:

- Fusion with additional sensors (e.g. visual odometry)
- Deployment on real differential-drive robots

---

## Conclusion
This documentation demonstrates a practical understanding of mobile robot localization using ROS 2 and EKF-based sensor fusion. While simplified, the presented architecture reflects real-world robotics design practices and provides a solid foundation for autonomous navigation systems.

---

## Disclaimer
This content was created independently for demonstration purposes and does not include any proprietary or confidential material from previous internships or companies.
