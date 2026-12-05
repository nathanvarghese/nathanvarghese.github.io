---
layout: page
title: Robotic Development Kit
description: Robotics Intern @ Inspector Bots
img: assets/img/Dev_bot.png
importance: 1
category: work
related_publications: false
---

#### Project Overview
The project initially aimed to develop a modular robotics development kit integrating GPS, LiDAR, IMU, and Raspberry Pi cameras, deployed on the Jetson Orin Nano using Docker and ROS 2 Humble. That was aimed towards labs, field deployment teams and robotics researchers. However, following further customer research and needs assessment, the project direction evolved towards supporting the larger customer base and using pre-existing software and hardware solutions.

<!-- In this project I focus on making a Development Kit for the Minibot Jr. robot at Inspector Bots. I use an NVIDIA Jetson Orin Nano board, leveraging an Rplidar A1M8 and Pi-camera to enable robust perception capabilities. The work uses Linux-based tools with Docker-managed ROS2 Humble environments to ensure reproducibility across devices, supported by Gazebo, Rviz, and rqt for Hardware-in-loop(HIL) and Software-in-loop(SIL) testing, simulation and visualization. -->

**Platform:** Pixhawk, Ardurover, Minibot, SPTM (NVIDIA Jetson Orin Nano, Rplidar A1M8, Pi-cam)

**Tools:** Linux systems, Docker, ROS2 Humble, Gazebo, Rviz, URDF, Tailscale (ssh)
<br>

##### Challenges faced

1. The biggest challenge by far was the sparse documentation on the Pixhawk Ardurover setup and configuration. This meant I was spending a lot of time in old forums, youtube and even reddit. Often slowing down the process of sensor integration and Hardware-in-loop(HIL) testing.
2. Sensor intergration testing exposed additional reliability issues, requiring debugging of motor controllers, electrical connections, firmware configurations, and analogue communication links.
3. Being in a dense neighbourhood meant that for any reliable GPS lock, I had to go to the public basketball court for testing. This did slow down the testing process to one or two tests a day.


<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/rviz.jpg" title="rviz" class="img-fluid rounded z-depth-1" %}
    </div>
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/Dev_bot.png" title="jetson nano" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    On the left, I'm running rviz inside a Dockerized ROS2. Right, a picture of the final development bot.
</div>

<br>

The video shows a glimpse of my time spent at Inspectorbots.

<iframe src="https://drive.google.com/file/d/1NpVp_tlz5JmHPtvVUERJ2rfQfLSD25UP/preview" width="100%" height="960"></iframe>
<br>

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/inspector_bots.png" title="company logo" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    <a href="https://www.inspectorbots.com">Inspector Bots</a> logo
</div>

<br>

