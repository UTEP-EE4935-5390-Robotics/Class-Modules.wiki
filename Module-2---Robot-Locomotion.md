# 1 Introduction

In this module, you will implement basic driving functionality for your robot. Specifically, after completing the activity you will be able to command your robot to drive or turn a specified distance by sending signals from an IR remote. You will not only program the robot to respond to commands, but calibrate the robot’s _kinematic parameters_ so that it can accomplish accurate motions.

## 1.1 Objectives

By the end of the exercise, the student will have:
* Implemented a state machine to control basic motion of a robot,
* Calibrated robot parameters for the purpose of dead reckoning, and
* Performed tests to verify performance.

## 1.2 Problem Statement

Your goal is to program your Romi such that when you press one of the arrow keys on your IR remote, the Romi will drive or turn a specified amount, after which it will come to a stop. The Romi must resume driving in response to subsequent button presses. In addition, it must respond to a designated “emergency stop” button by stopping and entering an idle state.

# Preparation

## 2.1 Resources

* You should understand the basic concepts of bits and bytes, as well as variable types. This [Arduino tutorial](https://www.tutorialspoint.com/arduino/arduino_data_types.htm) has a good overview.
* As part of the Pre-lab activities, you will do some research on kinematics of a differential drive robot.

## 2.2 Materials
