# TT-02 Autonomous Vehicle

**Model predictive control, LiDAR-based local planning and real-world tracking tests on a Tamiya TT-02.**

Research internship at **DRIVE Laboratory, ISAT, Université de Bourgogne** · Nevers, France · February–September 2026  
**Mehdi Cheria** · Master VIBOT

How accurately can a small autonomous car follow a trajectory when steering range, sensor quality and onboard computation are limited? I investigated this question by separating controller evaluation from local path planning, then measuring tracking errors on the physical vehicle.

## Vehicle and control architecture

| Component | Role |
| --- | --- |
| Raspberry Pi 4 | Processes LiDAR scans, estimates vehicle state, plans local paths, runs the controller and records telemetry. |
| STM32L432KC | Reads onboard sensors and drives the steering servo and electronic speed controller through PWM. |
| RPLIDAR A2 | Provides range scans for local obstacle perception and LiDAR odometry. |
| BNO055 IMU and optical wheel sensor | Supply inertial measurements and wheel speed for state estimation. |
| Infrared and ultrasonic sensors | Provide additional short-range distance measurements. |

The Raspberry Pi and STM32 exchange commands and sensor data over SPI. An extended Kalman filter combines wheel speed, inertial measurements and LiDAR odometry to estimate vehicle motion.

## From simulation to the test track

### 1. Controller comparison in MATLAB and Simulink

I used a nonlinear bicycle model and predefined straight and circular paths to compare linear parameter-varying model predictive control (LPV-MPC) with a PI–NMPC architecture. Fixed paths made it possible to study tracking under steering and acceleration constraints independently of the planner.

### 2. Local planning in Webots

On a simulated circuit, the planner generated candidate paths from the current vehicle state. LiDAR observations helped reject paths obstructed by obstacles. The controller then tracked the selected local path. Unlike the fixed-path tests, the reference changed with the environment.

### 3. Physical integration and validation

I restored the SPI link, integrated the onboard sensors and analysed recorded speed, position and heading in Python. Comparing reference and estimated trajectories helped identify where tracking degraded in turns.

## Experimental result

| Test on the physical vehicle | Speed | Lateral RMSE |
| --- | ---: | ---: |
| Straight-line tracking | 0.87 m/s | 2.17 cm |

This measurement applies to the straight-line trial. Errors increased in turns, so the value should not be used as a full-lap performance estimate.

## Repository scope

This page summarizes the research and experimental setup. The original controller implementation, STM32 firmware, simulation models and raw test logs are not included in this documentation release.

**Tools:** Python, MATLAB, Simulink, Webots, Raspberry Pi, STM32, SPI, PWM.
