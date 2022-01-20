# Welcome to the UTEP Spring 2022 EE4395 / EE5390 Mobile Robotics class wiki!

This course is adapted from the [2022 WPI NSF Intro to Robotics Workshop](https://github.com/WPIRoboticsEngineering/NSF-Intro-to-Robotics-Workshop/) held in January 2022.

This site is intended for the Spring 2022 UTEP EE4395 / EE5390 Mobile Robotics course.  If you spot an error, please notify the instructor.

# Day 1 - January 18th - Introductions

Today we went over the syllabus and covered basic introductory material.  Please visit the UTEP Blackboard page for more information if you missed it.

# Day 2 - January 20th - Getting Started

For the first module, you will be assembling your basic Romi robot platform and will get getting your software environment installed and working.  By the end of this class, you will have a working robot and be able to program it.  _Yay!_

Remember, this is an experimental class, if you see an error, or some of these instructions are unclear, please make a note of it in your laboratory notebook and let the instructor know, so he can fix it!

* Now, let's [build a robot!](https://github.com/UTEP-EE4935-5390-Robotics/Module-1---Getting-Started/wiki/Assembly-Guide)
* Next, let's [program a robot!]()

Whew, not bad for day 1!






# Welcome to the Module-1---Getting-Started wiki!

This tutorial is adapted from the [2022 WPI NSF Intro to Robotics Workshop](https://github.com/WPIRoboticsEngineering/NSF-Intro-to-Robotics-Workshop/blob/main/activities/build%20instructions/hello%20world.pdf)

This tutorial is intended for the Spring 2022 UTEP EE4395 / EE5390 Mobile Robotics course.  If you spot an error, please notify the instructor.

# 1 Introduction
In this exercise, you’ll be introduced to programming a microcontroller. We’ll provide you with some
skeleton code (i.e., code that is partially written but still needs some meat on its bones) and ask you
to change parameters and logical elements to achieve the desired behavior.

Though the end result will hardly be groundbreaking – you’ll simply turn an LED on and off – it will
demonstrate basic functionality and prove that your setup is alive and well. Starting with the basic
program provided in this activity, you will add functionality throughout the course until your robot
is able to complete the complex tasks for the final project.

Unlike the trivial `Blink` example provided by the Arduino IDE, you will implement similar behavior
using a _state machine_, which will serve as the framework for almost everything you do with your
robot this term (and many future projects). A state machine is an important tool that can be used to
manage complex behaviors in robots, and you will be expected to develop and implement more of
the details as the course progresses.

## 1.1 Objectives

Upon successful completion of this activity, a student will be able to:
* Edit and upload code to a microcontroller, in this case the microcontroller on the Romi Control Board,
* Use basic library routines to read inputs and control outputs,
* Use program flow control (`for`, `while`, and `if..else` statements) to control the behavior of a microcontroller, and
* Describe how a simple state machine can be used to control a robot’s behavior.

The specific board that you’ll use is the Romi Control Board, which we’ll often refer to simply as your
“Romi”. The “brains” of the Romi is the [`ATmega32u4`](https://ww1.microchip.com/downloads/en/DeviceDoc/Atmel-7766-8-bit-AVR-ATmega16U4-32U4_Datasheet.pdf), a low-cost microcontroller from Microchip that
is the same microprocessor found on the Arduino Leonardo. The [Romi Control Board](https://www.pololu.com/product/3544) includes the
chip, several sensors, and a number of useful interfaces: a USB connection for programming, pins
for connecting additional sensors and circuits, and so forth. Figure 1 shows an annotated diagram
of the Control Board.

# 2 Preparation

To get started:

* Review [How do microcontrollers work?](https://www.autodesk.com/products/eagle/blog/how-microcontrollers-work/)

* Install an Integrated Development Environment (IDE), which you will need for programming your robot. For this course, we will be using `Visual Studio Code` (VSCode) with the `platformio` extension, and all example code used in the class will be formatted for use in this environment. _**If you are using a UTEP computer, you the instructor may need to help with installation of the software.**_

1. To install both `VSCode` and `platformio`, follow the instructions on the [platformio webpage](https://platformio.org/install/ide?install=vscode).
2. Read through the [Quick Start Guide](https://docs.platformio.org/en/latest/integration/ide/vscode.html#quick-start) for how to set up a project.   
3. Familiarize yourself with the [PlatformIO Toolbar](https://docs.platformio.org/en/latest/integration/ide/vscode.html#platformio-toolbar).

`platformio` is a flexible Integrated Development Environment (IDE) that works on all the common operating systems. The setup and workflow is a little different than with the Arduino IDE, but `platformio` has some nice features, such as automatic code completion, the ability to click into function definitions, and `github` integration. In short, it is a more professional development environment than the Arduino IDE, so we prefer it for code development. We hope you will spend some time exploring its capabilities.

***

Concerned about privacy? By default, both `VSCode` and `platformio` share telemetry with developers. Instructions for disabling telemetry can be found on these pages:

* [`VSCode`](https://code.visualstudio.com/docs/getstarted/telemetry)
* [`platformio`](https://docs.platformio.org/en/latest/core/userguide/cmd_settings.html#enable-telemetry)

***
*Obtain example code, which are provided through a `github` _**repository**_ on a _github_ site. You have two options for obtaining example codes:

1. **Clone a repository using Github Desktop.** First, install [Github Desktop](https://docs.github.com/en/desktop/installing-and-configuring-github-desktop/installing-and-authenticating-to-github-desktop/installing-github-desktop). You may also need to install [git](https://git-scm.com/downloads) itself, depending on how your computer was originally set up. 

After installation, use your web browser to navigate [the EE4395/EE5390 class page](https://github.com/UTEP-EE4935-5390-Robotics). Click the green “Code” button and choose “Open with Github Desktop”. Follow the instructions and put the repository in the folder of your choice

2. **Download the examples as a `.zip` file and unzip it.** Use your browser to navigate the [the EE4395/EE5390 class page](https://github.com/UTEP-EE4935-5390-Robotics). Click the green “Code” button and choose “Download ZIP”. Save the .zip file and unzip it into the directory of your choice.

* Windows users may need to install a board driver from Pololu. Scroll down to “Pololu A-Star 32U4 drivers for Windows” on [the Romi Control Board Resources page](https://www.pololu.com/product/3544/resources) from Pololu.

* If you have not done so already, assemble your Romi robot. Instructions to assemble your robot can be found in the **TODO: Assembly Guide**. 


