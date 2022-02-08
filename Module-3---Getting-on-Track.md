# 1 Introduction

(Adapted from 2022 WPI NSF Robotics Workshop - Staying on Track)

Motion control is an important function of a mobile robot.(Well, any robot.) Whether a wheeled ground vehicle, an autonomous drone, a legged robot, or a robotic snake, the robot will need to be able to control its motion to achieve a desired position. Advanced robots may use very sophisticated methods
for motion control: for example, drones typically use feedback from inertial sensors to stabilize themselves and autonomous cars use vision or LiDAR to sense their surroundings and adjust their steering or speed. Can you think of other examples?

In each case, the robot needs to be able to gather and interpret sensor information, make decisions, and perform desired actions. The process of making and implementing those decisions is called control. In addition, the robot often observes the result of those actions to make the next decision – we call this feedback control, since the results of the actions are “fed back” into the control algorithm. In robotics, control happens at many different levels. When we speak of high-level control, we’re typically referring to system-level decisions: deciding to return to a docking station; deciding what
piece to pick up in a warehouse; calculating the shortest path to a destination; and so forth. Conversely, low-level control generally refers to control of individual components or sub-systems: how much power to feed a motor to maintain a target speed; how far to move an arm to be able to grab
something; how to angle the control surfaces of a drone to change attitude; and so on. Developing a control hierarchy, where each control function interacts predictably and efficiently with the other functions, is an important part of developing a robot, and we’ll discuss that concept in future
activities.

Focusing specifically on motion control, a simple method for controlling a wheeled vehicle is to use line-following. Many industrial robots, for example, follow fixed routes around the factory, which can be delineated using lines marked on the floor. Given the relative simplicity of line following,
the arena for your project uses several lines to help your robot keep itself on track.

Actually, industry is moving away from marked lines?   Why do you think this is a trend?  (In your notebook).

In this lab you will develop basic motion control through line following and also add a higher-level control function, namely detecting and stopping at an intersection. This latter function will serve as the foundation for navigation, which we’ll discuss next week. Upon completion, your robot will be
able to:

* Follow a line, and
* Detect and stop at an intersection.

You will build on previous exercises to add this functionality.

## 1.1 Objectives

For successful completion of this unit, a student will be able to:
* Calculate results of analog-to-digital conversion for a voltage divider circuit,
* Implement proportional control for common robotics problems,
* Describe how feedback control is used for line following, and
* Describe how parameters in a control algorithm (e.g., the gain) affect system performance.

# 2 Overview

## 2.1 Problem Statement
Your goal is to enable your robot to drive a “figure-8” made from tape on a white surface. While driving, you must be able to adjust the speed of the robot using the IR remote. The robot must stop when it reaches the intersection, accept a turn command, and then resume travelling once it is again commanded by the IR remote.

# 3 Preparation

## 3.1 Resources

* You’ll watch this video on [Braitenberg vehicles](https://www.youtube.com/watch?v=A-fxij3zM7g) for the Pre-lab.

## 3.2 Materials

* Your Romi,
* The line sensor array,
* A course for line following.

Your line sensor array contains six independent sensor elements, two of which you will connect to your Romi Control Board to get started.

# 4 The line sensor array

You have been provided with a [line sensor array](https://www.pololu.com/product/4246) from Pololu. Pololu makes a huge variety of sensor arrays, which vary in the number of elements, spacing, and power, but there are two main variants: a digital version and an analog version. You have the analog version. The analog version pairs a fixed resistor with a phototransistor, which has similar functionality to a photoresistor: When light hits a photoresistor or phototransistor, electrons are energized such that current flows more easily – the resistance decreases with increasing amounts of light (energy). When paired with a fixed resistor in a voltage divider, voltage between the two elements will be dependent on the amount of light hitting the photoreactive component. A microcontroller can be used to read that voltage, which enables it to determine how much light – at least qualitatively – is hitting the sensor. To understand better how all that works, let’s discuss some fundamental electronics.

## 4.1 The Voltage Divider

A voltage divider circuit consists of two (or more) resistors in series and can be used to translate a change in resistance (such as a phototransistor that responds to light) into light into a change in voltage that can then be easily read by a microcontroller.  It is by far the most common circuit you may find in electronics.

Please check out the details on the voltage divider on [Wikipedia](https://en.wikipedia.org/wiki/Voltage_divider).   Observe Figure 1 on that page and the resulting relationship between Vin and Vout with Z1 and Z2.   Reproduce these in your notebook. 