# 1 Introduction

In this activity, you’ll add the ability to detect and lift one of an object or "bag" that might be useful in the future. You will use theory from mechanics to predict and improve the performance of your Romi and then do experiments to verify the results.

## 1.1 Objectives

To successfully complete this lab, the student will be able to:
* Use analytical tools to assess and improve the performance of a robot,
* Implement sensors and actuators to accomplish a specified task, in this case, lifting a bag as required for the final demo, and
* Develop and execute test plans to verify performance.

# 2 Pre-lab
## 2.1 Robot Upgrade
Please navigate to the robot assembly guide and follow the instructions to install the robot arm on your Romi.

## 2.2 Pre-lab and Worksheet Questions

Please complete the Pre-lab and Worksheet questions in your notebook.  It may be helpful to complete these questions before you complete the lab, so I am introducing them here first. You may want to add them to your notebook now and answer them as you go. 


# 3 Overview
## 3.1 Problem Statement

Your goal is to program your Romi such that when you press a specific button on the IR remote, it will initiate the pickup sequence, where your Romi will detect a delivery bag, approach it, and lift it. You will also determine the geometric configuration that will allow to lift heavy weights to sufficient heights.

## 3.2 Materials

* Your Romi, fully assembled with the lifting assembly and ultrasonic rangefinder.
* An space for doing the bag pickup.
* A "bag". A small soup can with a paperclip for a handleworks well, but exact size is not important.

## 3.3 Resources

A MATLAB tool for analyzing the lifter performance can be obtained from [github](https://github.com/gcl8a/lifter.dist) (Windows only – if you have a mac/linux, use a lab computer).  You may also have to install some MATLAB runtime files.

# 4 Improving performance of the lifting arm
Figure 1 shows a basic configuration of the Romi with a lifter arm. The dimensions are defined as follows:

* _Lfore_ is the length from the pivot point of the arm to the hook;
* _Laft_ is the length from the pivot point of the arm to the mounting point of the counterweight;
* _Lrocker_ is the length from the pivot point of the arm to the mounting point of the coupler;
* _Harm_ is the height of the pivot above the mounting plate;
* _Hservo_ is the height of the servo hub from the mounting plate;
* _Lservo_ is the horizontal distance from the arm mount (pivot) to the servo hub;
* _Lhorn_ is the length of the servo horn;
* _Lcoupler_ is the length of the coupler that connects the servo horn to the arm.

For any configuration, it will be important to calculate the following performance metrics:

* The _stroke_ of the lifting arm, defined as the difference between the lowest and highest point of the hook.
![Lifter Arm](https://github.com/UTEP-EE4935-5390-Robotics/Class-Modules/blob/main/wiki%20media/lifterarm.png)
Figure 1: The Romi with a basic lifter configuration.

* For a given bag mass, the maximum torque on the motor in both the laden and unladen scenarios.
* The location of the center-of-gravity of the system (robot + bag + counterweight) for both the laden and unladen scenarios.

# 8 Worksheet

Please complete the following items as part of this module.

1. Be sure to include your complete source code in your notebook.

2. Record the parameters for each of your lifting arm configurations in Table 1 below. Record the results of your analysis in Table 2. Use as many rows as needed. The first line is the same calculation in the pre-lab, without the simplification of right angles.

![Arm Analysis Tables](https://github.com/UTEP-EE4935-5390-Robotics/Class-Modules/blob/main/wiki%20media/armanalysistables.png)
Table - Identify functionality here.

3. Across all your calculations/simulations, which one gives you the best performance? Why did you select that configuration?

4. For the ultrasonic sensor experiment, record the average reading for each distance for each student’s robot in a Table for 20cm, 40cm, 60cm, 80cm, and 100cm distance.  If your group members are each writing code, how do your readings compare?

5. Using your datasets in the previous problem, create a single graph plotting distance data. Plot the average distance reported by each sensor as a function of the actual distance. Add error bars that correspond to the standard deviation. Find the linear best fit for each dataset. What is the offset (zero shift) error? What would the ideal slope be? How close is the actual slope to the ideal? Attach your graph to your notebook.

6. What is the largest deviation of your best fit calculation from the actual distance?

7. What are some of the sources of error that arise from using the ultrasonic sensor?

8. Briefly describe one or two things you learned while optimizing the lifter mechanism.

9. Identify some unintended interactions, as described in Section 7.3. List one or two actions you could take to mitigate those interactions.

# 9 Pre-Lab 
1. Draw a free-body-diagram of your Romi as a rigid body when the arm is in a horizontal position. Consider the bag weight and the counterweight as external forces. Be sure to include important dimensions, applied forces (including reaction forces), and a coordinate system. You may have to review free body diagrams.

2. Identify the key functions that your Romi needs to do to complete the prescribed activity in the Table below. Indicate if the function fits best with Sense/Think/Act and the component/process that will be used to meet that function. Try to break the functionality down into basic components, but you do not have to limit yourself to one of S/T/A.

For example, for the LED in the first lab, you might write:
Indicate state | A | Light LED

![STA Table](https://github.com/UTEP-EE4935-5390-Robotics/Class-Modules/blob/main/wiki%20media/statable.png)
Table - Identify functionality here.

3. Identify two or three important requirements for this activity. While we normally want you to discuss ideas with others, in this case, make the list yourself – you’ll combine your ideas with your team later. Just give a good try and you’ll be fine.

4. For the arm configuration in Figure 1 with the dimensions shown in the Table below, calculate the torque on the motor if the bag weighs 100g. Ignore the weight of the arm itself. Even though the servo horn is at a slight angle in the figure, assume it is horizontal. That is, assume all
important angles in the figure are 90 degrees.
![Arm Values Table](https://github.com/UTEP-EE4935-5390-Robotics/Class-Modules/blob/main/wiki%20media/armvaltable.png)
Table - Parameters for the torque calculation

5. Estimate the stroke of the lifter arm, that is, the difference between the highest and lowest point of the hook’s motion. You do not have to go into trigonometric detail – just use (and state!) some simplifying approximations.

6. If the Romi weighs 500 g and center of gravity (without the bag) is directly over the drive wheels, how much weight could the arm hold and still remain stable if the hook is 20 cm in front of the axle? In this case, assume that the robot tips by pivoting on the front caster and
ignore the rear caster.

7. Consult the datasheet for the servo motor to estimate the maximum torque when it is powered by 5V.

8. For the configuration given, what is the maximum bag weight that can be lifted without exceeding 25% of the maximum torque at 5V?
