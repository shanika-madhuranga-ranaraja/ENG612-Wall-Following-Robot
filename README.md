# ROS 2 Wall Following Robot

ENG612 Autonomous Systems Project 2
Murdoch University

## Project Overview

A ROS 2 wall-following controller for the TurtleBot3 Burger
designed to maintain a 0.30 m distance from the left wall.

## Controller Modes

- Single PID: Controls angular velocity at a fixed forward speed.
- Dual PID: Adds forward-speed reduction based on wall error
  and front clearance.

## Technologies

- ROS 2 Humble
- TurtleBot3 Burger
- Python
- LiDAR
- Gazebo
- PID control

## Features

- LiDAR wall-distance estimation
- Odometry-based 90-degree corner turns
- Obstacle and sensor timeout checks
- CSV telemetry logging
- Gazebo launch support

## ROS 2 Interfaces

- `/scan` for LiDAR data
- `/odom` for odometry
- `/cmd_vel` for velocity commands

## Team

- Shanika Madhuranga Ranaraja
- Lakmal Sagara

## Acknowledgements

Thanks to Amirmehdi Yazdani and Krishna for their guidance.
