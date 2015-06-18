# Project Leonardo

**Marker based localization and navigation with a Parrot AR Drone 2.0** 

<img src=http://www.volarecon.it/ridimensiona-dicodici.jpg width="850" title="Macchina volante di Leonardo">

This project was developed for the Robotics course of the "Università degli Studi di Bergamo", taught by Prof. Davide Brugali.

Authors

 - Nicola Pasta
 - Roberto Gazia
 - Giuliano Breviario
 - Claudio Capelli


##Index
[TOC]


## Introduction
Leonardo is a collection of ROS nodes that allow a quadcopter to fly autonomously.
It uses the [ardrone_autonomy] driver and the [ArUco] library to localize and fly a Parrot AR Drone.

We use the ArUco library to recognize markers placed on the ground as seen by the Parrot bottom camera.
When a marker is visible, we can estimate the drone's location based on our knowledge of the marker's position.
After we've estimate our position, we use that information to navigate the drone through the environment.