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

***

* If you have not done so already, assemble your Romi robot. Instructions to assemble your robot can be found in the [Assembly Guide](https://github.com/UTEP-EE4935-5390-Robotics/Module-1---Getting-Started/wiki/Assembly-Guide). 

***
![Pololu Romi Motherboard](https://github.com/UTEP-EE4935-5390-Robotics/Module-1---Getting-Started/blob/main/wiki%20media/pololu_pinout.png)
Figure 1: Pinout of the Romi Control Board. From [Pololu’s Romi User Guide](https://www.pololu.com/docs/0J69).

## 2.1 Materials

* A Romi with Pololu's Romi Control Board.
* A USB cable to connect to your computer

# Activities
# 3 Overview

Your goal is to program your Romi such that when you press one of the buttons on the Control
Board, an LED will toggle on and off. You will also need to add code to keep track of how many
times the LED was toggled.

## 3.1 Functionality

A major theme of this class will be robot _functionality_. Functionality refers to the tasks the robot has to do, regardless of how it actually accomplishes those tasks. Of course, the physical components that make up the robot are essential to how it performs all of the necessary tasks, but by focusing on functionality, you will learn how to approach problems in robotics beyond the specific problems presented in this class.

Typically, we will approach each problem from the perspective of “Sense. Think. Act.” In that way, we’ll highlight the integrated nature of Robotics – how functionality often relies on concepts from multiple disciplines and how those concepts are put together to make a robot.

# 4 Input / Output (I/O) Fundamentals

Physically, input and output with a microcontroller happen through _pins_. Some of the pins on the microcontroller chip itself are connected to the larger pins on the edge of the development board, which allow you to easily connect other circuits, for example with the use of a breadboard. Each of the pins is labelled (e.g., `A0` or `TX` or `GND`). Some of the pins have special functionality, and we’ll explain some of that functionality throughout the course.

## 4.1 Digital input: Reading a button
For your microcontroller to sense anything, signals must be _input_ into the microcontroller. Common examples include reading a button or, as you will see in a later activity, reading an ultrasonic rangefinder. Here, you will use the microcontroller to respond to presses of one of the built-in buttons
on the Romi Control Board.

Your Romi Control Board has four buttons built into it. One is a reset button, labelled Reset, that will restart your program when you press and release it. The others are labelled `A`, `B`, and `C`, and can be used to register user input on pins `14`, `30`, and `17`, respectively (see Figure 1). Note that these pins can also be used for general input and output by connecting wires to the appropriate socket on the Romi Control Board. You should avoid using the buttons when you do so.

**Procedure**
1. Connect your Romi robot Control Board to your computer with the USB cable.
2. Open up VSCode.
3. Click on `File` --> `Open Folder...` and select the folder titled `activity00.button`


***

**Note!** With platformio, you must open folders that contains a _platformio.ini_ file. If you open a folder one directory above that, you won’t see the compile and upload buttons. If that happens, select _File->Close Folder_ and open the correct folder.

***

4. Click the Compile button at the bottom of the IDE (the checkmark). If all goes well, it’ll say "Success" in green. If not, see the Troubleshooting Guide below for pointers or contact the workshop staff.
5. Connect your Romi to your computer with a USB cable. Press the Upload button (the rightpointing arrow at the bottom of the window). Again, you should see “Success” in green.

## 4.2 The Serial Monitor

Debugging an microcontroller program is not as easy as debugging a regular computer program. Without special hardware, you cannot stop the program and probe values in the program itself. Instead, you will often make use of the Serial Monitor, which is a convenient way to send information from your
board to your computer (and vice versa). That way, you can output notifications or important values to help you understand what’s going on (or what’s going wrong) with your robot.

To use the Serial Monitor, you must call,

     Serial.begin(<baud rate>);

in the `setup()` routine, where `<baud rate>` is the speed that the microcontroller will send data, in bits per second. Common choices are 9600 (the default in “Arduino” examples) and 115200 (a recommended higher speed). In the sample programs, the baud rate will be 115200, so you need to tell
`platformio` to use the same baud rate, otherwise you will get gibberish. This is done with the line in the `platformio.ini` file that reads:

     monitor_speed = 115200

In your code, you tell your robot to write to the Serial Monitor using,

     Serial.print(<data>);
and
     Serial.println(<data>);

where the second version will send a newline character after it sends the data, causing the output to scroll. data can be text or numbers, where the former must be enclosed in quotes, e.g.:

     float temperatureA = 22.5;
     float temperatureB = 30.1;
     Serial.print(”Temperature A = ”);
     Serial.println(temperatureA);
     Serial.print(”Temperature B = ”);
     Serial.println(temperatureB);

would output:

     Temperature A = 22.5
     Temperature B = 30.1


