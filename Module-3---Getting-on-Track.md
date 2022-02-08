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

Vin is typically connected to some voltage source, and Vout would be connect to an Analog to Digital Conversion (ADC) capable input on your microcontroller.


Care must be taken to ensure that no current leaves the junction through an additional component connected to the circuit; otherwise, the voltage at the junction will change. For example, if Vout is a reference voltage for another purpose, it is important that the current is negligible compared to that
flowing through the resistors. The inputs on an oscilloscope and an Arduino pin set to INPUT have extremely high resistances, so this is not a concern in this activity. In other cases, you can construct a buffer circuit to prevent changes in voltage.

## 4.2  Analog-to-digital conversion


To read a voltage with a microcontroller, you’ll use something called an analog-to-digital converter, or simply an ADC, which converts a voltage into a value (number) that can be used by the microprocessor. For the microcontroller on the Romi, the ADC value is given by the formula,
Equation 1
![ADC](https://github.com/UTEP-EE4935-5390-Robotics/Class-Modules/blob/main/wiki%20media/adc1.png)

where the ADC value is rounded to the nearest integer5 and constrained to be between 0 - 1023. For example, if the ADC were to sample 2 V, it would record a value of
Equation 2
![ADC](https://github.com/UTEP-EE4935-5390-Robotics/Class-Modules/blob/main/wiki%20media/adc2.png)

The resolution of the ADC is the smallest change in voltage that is needed to change the result by 1. By substituting a 1 for the ADC value in Equation 1 and rearranging for the voltage, one can determine that for the microcontroller on the Romi, the resolution is given by,

Equation 3
![ADC](https://github.com/UTEP-EE4935-5390-Robotics/Class-Modules/blob/main/wiki%20media/adc3.png)

## 4.3 Reflectance Sensor

Reflectance sensors have several uses, including line tracking or proximity detection. They emit infrared light and then detect how much light is reflected back using the voltage divider you just explored, except that they make their own (IR) light so that the lighting conditions are more consistent.

1. If you have not yet wired up your reflectance array, do so now.
2. In `platformio`, open the folder `module03-prep.line-sensors`, which reads both reflectance elements using `analogRead()` and prints the results to the Serial Monitor. Note that the pins for reading the line sensors are already defined as `LEFT_LINE_SENSE` and `RIGHT_LINE_SENSE`.

3. Put a piece of dark tape on a white piece of paper. Move the sensors back and forth over the tape. How does the color of the surface affect the output values of the sensor? Record your observations in the your notebook (look at worksheet below).

4. What happens when you lift your Romi up? Does that affect the readings?

**Before proceeding, please complete the pre-lab (Section 9) and look at the Worksheet (Section 8) you should complete while doing the remaining exercises.**

# 5 Line following using proportional control

Proportional-integral-derivative (PID) control is a common method of controlling motors and other actuators. There are more advanced (and complex) methods that provide better performance, but PID control is easy to implement and works well in many contexts.

Here, we only implement proportional control, where the control effort is proportional to the error. Using motor speed as an example, we can define the `error` and the difference between a target speed and the current (actual) speed. The effort to the motor is the error times some gain, `Kp` . The greater the difference between the target speed and the current speed, the harder the motor works to
speed up.

Derivative control can improve performance by making turns sharper. Integral control is not necessary and generally lowers performance because due to overshooting.

## 5.1 Motors

As noted in the previous activity, your Romi is driven using two brushed, DC motors. To control the speed of the motors, the microcontroller does not control the supply voltage directly, but uses something called _pulse width modulation (PWM)_ to rapidly cycle the voltage applied to the motor. The percentage of time that the pin is HIGH – referred to as the duty cycle – will affect the apparent voltage applied to the motor. If the duty cycle is small, then only short bursts of current are fed to
the motor and it turns slowly. For high duty cycles, the motor turns much faster.

Further, the microcontroller cannot produce nearly enough current to power a motor directly. To drive the motors with high currents, a motor driver is used. Different kinds of motors require different driver circuits – a brushed DC motor typically uses an _H-bridge_, so named because the schematic is laid out in the shape of the letter ‘H’. When current flow through different legs of the ‘H’, the motor
will turn in opposite directions.

## 5.2 Line following using proportional control.

Here, you will implement proportional control for the purpose of line following. Your approach will be to define the error as the _difference_ between the two line sensor elements – when the Romi is centered on the line, both sensor elements will read some level of “gray,” since they will be over the edge of the tape. When the romi deviates from the line, one sensor will read darker than the other
– it will be up to you to program the Romi to correct itself.

**Procedure**

1. Start using your code from the previous module.  You can rename it as a new project. If using example code, adjust the kinematic parameters to what you found in the previous activity.

2. Add the `ROBOT_LINING` state to the list of states.

3. Define a variable, `baseSpeed`, and set it to 10 (which is in units of cm per second). What variable type will you use?

4. Add code to `handleKeyPress()` that puts the robot in the ROBOT_LINING state when the SETUP_BTN is pressed. It’s best to define a new function, `beginLineFollowing()`, which sets the state and turns on the LED.

5. Add code so that when the robot is in the `ROBOT_LINING` state, it calls a function, `handleLineFollow()` that takes a `baseSpeed` as a parameter.

6. Edit `handleLineFollowing()` to implement a proportional control algorithm.

     (a) Define an error term that is related to the difference between the sensor outputs and calculate the effort.
     (b) Define an `turnEffort` that is the error times some constant, `K_p`.
     (c) Call `chassis.setTwist() `using a combination of `baseSpeed `and the `turnEffort` you calculated above. You’ll have to do some thought experiments to determine if you want to add or subtract from each wheel speed.

7. Using your figure-8 (or whatever course you have), test the basic functionality. Adjust the gain (`K_p`) to give qualitatively good results. Keep your thumb on the `ENTER_SAVE` button in case you need to make an emergency stop!

## 5.3 Speed control

One of the most useful features of implementing a state machine is that your robot can do multiple things at once – because none of the code blocks for extensive periods of time, you can respond to multiple inputs (events). You’ve already seen this in it’s ability to both line follow and look for an intersection, but those two functions are so closely tied together that it doesn’t make for a good
example. Here, you’ll add the ability to control the speed of your Romi while it’s line following.

**Procedure**

1. In your `handleKeyPress()` function, add code that checks if the VOL and VOL- buttons on your IR remote were pressed. Add or subtract 5 to/from `baseSpeed` so that the line following algorithm changes the average value passed to the motors.

2. Test your code. Can you control the speed? How fast can you go?

# 6 Intersections

With the code above, if your robot passes an intersection, it will likely do a short “hiccup” and then continue on its way. To be able to navigate the arena (covered in Activity 4), your robot will need to be able to detect intersections so that is can drive in the right direction. Here, you’ll program your robot to stop at an intersection, where it will wait for another command. You’ll write your program to detect the event of reaching an intersection, which will allow it to continue on when you press a
new button.

# 7 Handling Intersections

1. Using your observations of the line sensor in Section 4, identify a suitable threshold value that will allow you to determine if a sensor element is over the tape or not. Describe your rationale in your notebook.

2. Edit the checker function, `checkIntersectionEvent()`, to detect the event of reaching an intersection. You must use proper event checking (i.e., your function should only return true upon arriving at the intersection and not while your robot is sitting over the cross tape). Be careful with the logic!

3. In your `ROBOT_LINING `state, add code to check for an intersection. When one is detected, command your vehicle to call the `handleIntersection()` function, which will command the robot to stop and return to the `ROBOT_IDLE` state.

4. Test your system to be sure that it both detects intersections and allow you to command the robot to starts driving again. Can you command it to turn?

# 8 Worksheet

Team exercise

1. Record the results of your experiments with the photoresistor.

![ADC](https://github.com/UTEP-EE4935-5390-Robotics/Class-Modules/blob/main/wiki%20media/adctable1.png)
Table 1: Record you predictions and observations here. Use as many lines as needed.

2. Record the results of your experiments with the reflectance sensors in Table 2.

![ADC](https://github.com/UTEP-EE4935-5390-Robotics/Class-Modules/blob/main/wiki%20media/adctable2.png)
Table 2: Record the results of the experiment with the reflectance sensors here. Use one column for each student – as many as needed.

3. Describe how the line sensor works.
(a) Draw out a schematic.
(b) Referring to the schematic, describe the behavior of the sensor for both light and dark surfaces. Give qualitative explanation of how and why the voltages change.
4. Describe your control algorithm. How is the error calculated? How is the effort calculated?
5. Describe your rationale for the threshold for detecting the tape at an intersection. What happens if you make it too high? Too low?
6. Describe the results of your testing. Did you meet your requirements? Explain how teleoperation can make it easier to build in autonomous behavior later.
7. Don’t forget to include your code in your notebook.

# 9 Pre-lab worksheet

1. Identify the key functions that your Romi needs to do to complete the prescribed activity in Table 3. Indicate if the function fits best with Sense/Think/Act and the component/process that will be used to meet that function. Try to break the functionality down into basic components, but you do not have to limit yourself to one of S/T/A.

For example, for the LED in the first lab, you might write:

![ADC](https://github.com/UTEP-EE4935-5390-Robotics/Class-Modules/blob/main/wiki%20media/adctable3.png)
Table 3: Identify functionality here.

2. Identify two or three important requirements for this activity. While we normally want you to discuss ideas with others, in this case, make the list yourself – you’ll combine your ideas with your team later. Just give a good try and you’ll be fine.

3. With respect to the light-responsive vehicle described in the video on Braitenberg vehicles, (Section 3.1), in each of the figures in Figure 2, the lines represent the influence of the light (illumination of the photoresistor) on the motor. For example, in Figure (a), the the positive connection means that more light on the right sensor will lead to more effort to the right
wheel.

Describe the behavior of each of the configurations.
![ADC](https://github.com/UTEP-EE4935-5390-Robotics/Class-Modules/blob/main/wiki%20media/adc_figure2.png)
Figure 2: Four configurations for a Braitenberg vehicle.

4. For the line (tape) following in this activity, which sensor elements do you think will provide the best performance? Why?



