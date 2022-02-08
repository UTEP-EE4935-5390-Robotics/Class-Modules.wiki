# 1. Introduction

This page is to provide assembly instructions for your Romi robot kit. For the this course, you will be using Pololu’s Romi robot platform, customized with a lifter assembly and several sensors. The Blue robot parts were arranged by WPI for Pololu to pre-solder headers onto the Romi Control Board, so assembly consists of putting some robot parts together, attaching the lifter arm, and wiring the components. For teams with the black (old TI robots) Dr Roberts is soldering these headers manually (hopefully, if he's not slacking off) to match.  Later we may need to add some more headers. If this happens, please coordinate with the instructor first.

In this class with will assemble the robot in multiple phases. This will allow you to gain an understanding parts of the robot, before adding more complexity.    As you assemble the robot, remember to take good pictures for your lab notebook and documentation.

# 2. General Assembly Details

## 2.1  Materials and Tools Needed

* A Bill of Materials can be found **TODO, add BOM**
* Small Phillips head screwdriver (provided).
* Potentially a small pair of needle-nose pliers for holding nuts while assembling.  If you need these, ask the instructor.
* **NOTE:**  One size standoff (the shortest) is has M2.5 threading, whereas all of the other standoffs are threaded 2-56. If you find M2.5 standoffs – you can give them back to the instructor, since none of the provided screws or nuts will work with it.

# 3. Phase 1 - Rolling Chassis (for January 20th lab)

1. **Build the basic Romi.** Referring to the [Romi User’s Guide](https://www.pololu.com/docs/0J68), build the Romi base. You should browse the first three pages of the User’s Guide and then do the build according to [Assembling the Romi Chassis](https://www.pololu.com/docs/0J68/4). Note that if no soldering is necessary, you can skip steps 1-3 and step 5 of the assembly instructions – since it is already done for you!  If, you have a board that isn't soldered, we can fix it quick.

2. **Check that the motors can move freely.** _Gently_ turn the wheels back and forth. They should move freely, though you can hear the gears engaging. If the motors are hard to turn or you hear clicking, the magnetic encoder disks may be pressed on too far. For any stuck motor, gently pry off the small brown disk on the side of the motor and then push it back on. It should only be pressed such that the outside edge is just flush with the end of the motor shaft.

Congratulations, you have a rolling chassis!  You will become good friends with this little rascal.

     NOTE: The power buttons (back left) on the Romi board are stupid delicate, and can break easily.  
     Try to be gentle when operating them.  The slide switch does not need to be used, only the push button.

Now, you can return to the main page and complete the _Hello World activity_ to get started programming your robot!

# 4 Phase 2 - Breadboard and IR remote control (For Jan 25th lab)

In this part of the robot build, you will attach a breadboard to the robot.  You will then wire the IR receiver to the robot so you can control it remotely.  There are many locations to mount the breadboard, but an example is shown below.   To complete the part of the build you will need.
* 1 breadboard
* 2 3/4" long 2-56 screws
* 2 2-56 nuts
* 2 short pieces of tubing (1/4") to form spacers
* IR receiver (Vishay TSOP38438 - [Datasheet](https://github.com/UTEP-EE4935-5390-Robotics/Class-Modules/blob/main/wiki%20media/tsop384.pdf))
* IR transmitter
* Jumper wire kit

![Romi with Breadboard](https://github.com/UTEP-EE4935-5390-Robotics/Class-Modules/blob/main/wiki%20media/RomiBreadboard.png)

**Procedure**

1. Attach your breadboard to the Romi.  (Make sure you document your work!)

     (a) Using  plastic tubing, cut (2) 1/4" lengths to be used as spacers. Using 3/4" screws, mount the breadboard to the base with the spacer between the breadboard and the chassis, as shown in the Figure above. Alternatively, you can just use tape or a rubber band to hold the breadboard to the Romi, but do not remove the backing paper on the breadboard – you’ll never get it off if you want to move it later!

     (b) Using the provided wires, connect the 5V socket on the Romi Control Board to the ‘+’ power rail on the breadboard. Connect GND to the ‘-’ rail. Refer to [the pin diagram for the Romi](https://www.pololu.com/docs/0J69/3.6) for which pins are where.

2. Connect the IR receiver.

     (a) Insert the IR receiver such that it is pointing forward. Connect Vcc on the rangefinder to the ‘+’ rail and Gnd to the ‘-’ rail. Connect the OUT pin to pin 1 on the Romi. The pinout for the sensor can be found on the first page of the [datasheet](https://github.com/UTEP-EE4935-5390-Robotics/Class-Modules/blob/main/wiki%20media/tsop384.pdf).

3. Install batteries

     (a) Collect 6 rechargeable batteries and install them in your Romi.

# 5 Phase 3 - Install line sensor array.

In this part of the process, you will install the line sensor array.  You may need to remove and reinstall your breadboard.

See the Figure below for mounting.     Using two (2) 3/4" standoffs, attach the line sensor array to the front of the robot.  Arrange it such that the nuts are on top of the robot chassis so they don't stick down and catch the floor.

Connect the 5V and Ground connections to the corresponding points on your breadboard. Connect one line sensor to pin A3 of your microcontroller and a second line sensor to A4 of your sensor.  You will likely want to skip a few in between to make room for the tape.

![Romi with Line Sensor](https://github.com/UTEP-EE4935-5390-Robotics/Class-Modules/blob/main/wiki%20media/linesensor.png)