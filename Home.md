# Welcome to the UTEP Spring 2025 ECE3360 Introduction to Robotics and Autonomous Systems class wiki!

This course is adapted from the [2022 WPI NSF Intro to Robotics Workshop](https://github.com/WPIRoboticsEngineering/NSF-Intro-to-Robotics-Workshop/) held in January 2022.

This site is intended for the UTEP ECE3360 Mobile Robotics course.  If you spot an error, please notify the instructor.

# Day 1 -  Introductions

Today we went over the syllabus and covered basic introductory material.  Please visit the UTEP Blackboard page for more information if you missed it.

# Days 2-4 - Getting Started

For the first module, you will be assembling your basic Romi robot platform and will get getting your software environment installed and working.  By the end of this class, you will have a working robot and be able to program it.  _Yay!_

Remember, this is an experimental class, if you see an error, or some of these instructions are unclear, please make a note of it in your laboratory notebook and let the instructor know, so he can fix it!

* Now, let's [build a robot!](https://github.com/UTEP-EE4935-5390-Robotics/Module-1---Getting-Started/wiki/Assembly-Guide) - Only do phase 1 of the build.
* Next, let's [program a robot!](https://github.com/UTEP-EE4935-5390-Robotics/Module-1---Getting-Started/wiki/Module-1----Getting-Started)

Whew, not bad for one day!

 Days 5 - 7 -  Robot Locomotion

In the second week of the course, you will first, complete the first module and demo it to the instructor if you haven't.  Next, you will tackle Module 2, where you will get your robot moving!  A new project has been added to the code repository.  Additionally, the robot assembly guide has been updated for the next steps.

* Now let's [get that robot moving!](https://github.com/UTEP-EE4935-5390-Robotics/Class-Modules/wiki/Module-2---Robot-Locomotion)

# Days 8+ - Getting On Track

Welcome back!   For the next module, your team will implement line following to allow your robot to navigate a course.

* Now let's [Get on Track] (https://github.com/UTEP-EE4935-5390-Robotics/Class-Modules/wiki/Module-3---Getting-on-Track)

# March 31st - Big Beefy Arm -- Work on the Final competition

If you look to the right you will find three more modules.
The next module is the ultrasonic distance sensor and robot arms. 
After that there is an OLED display module.
Finally there is a module on 3D printing.  
These will be needed for the final competition. You should work through them quickly to prepare for the final competition.


# Troubleshooting Guide

* **Compile tools unavailable** If you have opened a folder in VSCode, but it cannot find _platformio_ or there is no compile button.  Don't panic!  You have to open folders at the "right level".  That means you can only open one project at a time, that has a _platformio.ini_ inside of it.   If you have accidentally opened two or more projects, (or the entire folder of them), then _platformio_ gets confused.   Check what you have opened carefully.

* **Uploading to the robot repeatedly fails.** Here, your code compiles, but you cannot upload – _platformio_ says “looking for upload port,” but it cannot find one. This occurs when the microcontroller gets in a state where the USB is tied up (more formally, it cannot execute and interrupt to read from the USB stream). This problem is almost always fixed with a “double-tap” of the reset button, which forces the microcontroller into _bootloader_ mode. Timing is important, but following these guidelines generally works:


– Click the upload button and then immediately press the Reset button twice in rapid succession. Let the computer try to upload. If it works, you’re done. If not,

– Do the procedure again, but this time, as soon as the upload tool says that it’s looking for
an upload port, double-tap again.

Again, timing is important, so you may need to try a few times until you get it correct.



