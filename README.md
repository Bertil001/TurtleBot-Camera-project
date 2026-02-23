# TurtleBot-Camera-project
1️LIDAR Monitoring on a Real TurtleBot

The objective is to implement LIDAR-based monitoring on a real robot. The robot will patrol a predefined route and perform environmental scans only when it is stationary. When the robot is moving, no scan should be performed.
The patrol consists of several predefined points (a, b, c, and d). At each point, the robot must stop completely before starting a scan. Once the scan is finished, the robot continues to the next patrol point.
This ensures that scanning data is not corrupted by motion.

2️Separation of Tasks: Patrol and Scan

The system must clearly separate two processes:
On one side: the patrol behavior (robot navigation).
On the other side: the scanning process (environment monitoring).
The patrol controls movement between waypoints.
The scanning process analyzes the environment, but only when the robot is stopped.
When the robot is moving, scanning must be disabled.

3️Motion Detection Using a Camera (Without the Robot)

Before connecting the robot, motion detection should be implemented and tested independently.
The idea is to use image comparison to determine what has moved from the camera’s perspective. The OpenCV library can be used for pixel-by-pixel image differentiation.
  The method consists of:
      - Capturing two images,
      - Subtracting one image from the other,
Highlighting the regions where changes occurred.
  In simple terms:
    - Image 1 − Image 2 = detected movement
Special attention must be given to environmental factors such as:
Lighting variations,
Image noise,
Small camera disturbances.
The system must also be optimized for analysis speed.

4️Python Script Requirement

A Python script must be developed that:
Takes two images as input,
Compares them,
Determines whether a change has occurred,
Displays the areas where motion is detected.
This implementation should be completed and validated before integrating it with the robot.

5️Integration with ROS on a Real TurtleBot

After validating the motion detection algorithm independently, the next step is to integrate it into a ROS-based system running on a real TurtleBot.
  ROS will manage:
    - Robot navigation (patrol behavior),
    - Sensor data acquisition,
Coordination between movement and scanning.
  The robot must:
    - Move to a patrol point,
Stop,
Perform a scan,
Analyze the data,

Continue to the next point.

Scanning must never occur while the robot is moving.
