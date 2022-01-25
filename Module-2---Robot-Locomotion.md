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

* Your Romi,
* The IR receiver,
* The IR remote,
* The breadboard installed onto your Romi. (See next section),
* A ruler for measuring distances, and
* A protractor or some graph paper for measuring angles.


## 2.3 Robot Upgrade

Head over to the robot build page and follow the instructions to install the breadboard and IR receiver on your robot.

## 2.4 Robot Motion calculations (Pre-lab)

1. Do some research (or use your understanding of geometry) to develop formulas for how far a robot will drive or turn, given a wheel motion.
For the first formula, assume the wheels are turning the same amount (i.e., the robot is driving straight). For the second, assume for now that the wheels turn the same amount, but in opposite directions.

* The distance a robot will travel, given a wheel diameter and a wheel rotation (in degrees), and

* The angle a robot will turn, given a wheel diameter, wheel track, and a wheel rotation (in degrees).

# 3 Commanding your Romi

The first function we’ll tackle is enabling the Romi to respond to user commands. In the introductory activity (“Hello, World!”), you used the pushbutton on the Romi to detect input from the user. The pushbutton wouldn’t be terribly practical for a mobile robot, however, so we’ll add a wireless solution, specifically an IR remote paired with an IR receiver.

## 3.1 IR remote control

We don’t go into too much detail about how an IR remote works here, but we’ll give enough of an overview to get you started.

When you push a key on an IR remote, it sends a unique code for that key. Depending on the remote, the code typically contains between 8 and 32 bits of information, where each bit is a 1 or a 0. The bits are not determined by a simple turning the IR emitter on or off, however. The IR remote uses a
modulated signal to send information. In this case, the IR light is toggled on and off at 38 kHz. The information – 1’s and 0’s – are actually encoded by the length of time between bursts of the 38 kHz modulated signal.

**NOTE: Your IR Remote will control ALL Romi robots nearby, so be sure to keep your motors off and keep your Romi up off the ground when you are testing.**

If you’re interested in learning more about IR signaling, you can read about how an IR remote works here:
* [Very high level overview.](https://electronics.howstuffworks.com/remote-control.htm)
* [More detailed explanation of how signals are encoded.](https://www.vishay.com/docs/80071/dataform.pdf) The section titled, "The NEC Code" is the most relevant section.

The Vishay IR receiver included with your Romi detects the IR bursts and converts the signal to a series of high and low voltages – voltages that are easily detected by microcontroller. The receiver is resilient to ambient IR radiation – you want to be able to control your TV under any lighting conditions – because it uses a number of techniques to filter the incoming signal. In addition to a physical IR filter (950nm), the receiver is tuned only to look for modulated signals near 38 kHz. Doing so makes the receiver robust against ambient conditions.

We have simplified the use of the IR remote by encapsulating the functionality into a library that runs in the background of your program. All you need to do is initialize the IR receiver and periodically check for new IR codes. The example code demonstrates how to do this.

**Procedure**

**TIP: If the procedure asks you a question, answer it in your notebook.**

1. When you constructed your Romi, you should have added the IR receiver to a breadboard circuit. If you haven’t completed the build, do so now.

2. Open the Module 2 skeleton program, which can be found in the class code repository. (Remember to open the entire folder or `platformio` will be mad.)

3. Upload the program (as is) and open the Serial Monitor.

4. Point your IR remote at the receiver and press some buttons. What do you see in the Serial Monitor? What happens when you hold a button down?

5. In the line where the program checks for a new key press, edit the code to pass true as an argument to the `irDecoder.getCode()` function call. What happens now when you hold down a key?

You should be able to hold down CTRL (command on a mac) on your keyboard and click on the function, at which point `platformio` will take you to the function definition. You don’t have to worry about the details, but you can see that that passing true to the function will allow it to accept repeat codes. By default, the parameter is set to false, which means it will ignore repeats – to send the same code twice, you have to release the button and push it again.

Being able to click on functions to go to their definitions is a very useful feature of `platformio`. Use the serial port whenever you can.

6. From experience, you will probably not want to respond to repeat codes, so change the function call back to how it was when you started.

## 3.2 Object-oriented programming

In C++, code can be organized into _objects_, hence the term “object-oriented programming.” Though not necessary, objects in code often correspond to objects in the real world, for example a motor or a particular sensor. Each object has information about itself and a set of functions, usually called
_methods_, that are used to interact with it.

In this case, the IR receiver is treated as an object, but the code that manages the receiver does much more than detect the voltage created by the sensor – it keeps track of all the bit patterns, decodes them, and provides the latest result when asked.

The standard syntax for calling a member function, often called a _method_, is,

`<object>.<method>(<arguments>);`

where each method may take zero to several _arguments_.

Some questions:

1. What line of code is used to define the `IRDecoder` object? What does it take as an argument?

2. What line is used to _initialize_ the decoder?

3. What code is printed when you press the up arrow button on your remote?

4. What code is printed when you press the 1 button? What about the 2?

We have included another file, `ir_codes.h`, that maps the codes from the IR remote to a meaningful name to use in your code.  Locate it and take a look.

Now that you have the remote working, let’s use it to command the Romi.

**Procedure**

1. Edit the `handleKeyPress()` function to implement the basic state machine in Figure 1.

* If the `ENTER_SAVE` button is pressed, the robot goes to the `ROBOT_IDLE` state.

![Basic State Machine](https://github.com/UTEP-EE4935-5390-Robotics/Class-Modules/blob/main/wiki%20media/Module2-FSM.png)

**Figure 1:** Basic Robot State Machine

* If the robot is in the `ROBOT_IDLE` state and the ARROW_UP button is pressed, call `drive()`. For now, `drive()` just lights the LED and changes the state to `ROBOT_DRIVE_FOR` (we’ll edit the definition of `drive()` and actually make the Romi drive below).

2. Run the code and open the _Serial Monitor_. Are you able to switch states? How can you tell?

# 4 Let's get moving!

The next functionwe’ll tackle is driving, a core function of your Romi – there isn’t a whole lot you can do without your Romi being able to move around. Fundamentally, the two drive motors provide the power to drive around, and they are supplemented by wheels, gears, brackets, even the Romi body to provide _mobility_. Here, we’ll focus on the motors and the _encoders_, sensors that are connected to the motors and used to monitor the motor’s motion.

## 4.1 Motors

The motors that come with your robot are _brushed DC motors_. A brushed DC motor – often referred to simply as a “DC motor,” even though there are many other types of DC motors – has a set of fixed magnets and a rotor that acts as an electromagnet to induce rotational motion. The term “brushed” refers to the electrical contacts that allow electrical current to be switched back and forth over the course of each rotation.

Attached to the motors are special sensors called _encoders_, which are attached to a motor shaft and allow a microcontroller to track the motor’s rotation. The small disk that is attached to the motor shaft on each motor contains a number a magnets, and there are sensors that detect the magnets as they pass by. By keeping track of the number of passes, the microcontroller can use the encoders to determine the position of the motors, and from that determine the speed.

The library for the Romi has functions that allow you to set the target speed of the motors, read the actual speed, determine the absolute position, and several others. Here, you will explore the Romi motor interface.

## 4.2 Speed Control

You’ll start by controlling the speed of the motors, which will allow you to explore how _object-oriented programming_ can be used to simplify code.

Here, you’ll add code that will make the motors move when you press the button on your IR remote. Though the LED will turn on and off with only the USB cable plugged in, **the motors will not run unless you have batteries in your Romi and the power turned on.** There are both a button and a switch in the back left corner of the Romi Control Board – the switch has been known to break, so we recommend just using the button to turn the Romi on and off.

**Procedure**

1. _Gently_ turn the wheels back and forth. They should move freely, though you will hear the gears engaging. If the motors are hard to turn or you hear clicking, the magnetic encoder disks may be pressed on too far. For any stuck motor, gently pry off the small brown disk on the side of the motor and then push it back on. It should be pressed on such that the outside edge is just flush with the end of the motor shaft.

2. **Set your Romi on a box so it doesn’t drive off on you.** We’re just showing that we can get the motors going here, and we don’t want your Romi to do a gainer off the table!

3. At the top of the main.cpp file, add the line,

`#include <Chassis.h>`

which will tell the compiler to include the files that define all of the classes for controlling the motors.

4. Create a `Chassis` object. If you open the Chassis.h, you will see that the constructor for
    Chassis takes three arguments:
    * The wheel diameter (cm),
    * The number of encoder ticks per wheel rotation (ticks), and
    * The wheel track, which is the distance between the two drive wheels (cm).
    The nominal values for these parameters can be found in the [Romi User’s Guide](https://www.pololu.com/docs/0J68).

5. To initialize the chassis object, add the following to the `setup() `routine:
    `Chassis.init();`

6. Uncomment the line in `idle()` that calls `chassis.idle()`.

7. Add the following line of code to the `drive()` function (which is still called in responds to the _ARROW_UP_ key):
    `chassis.setWheelSpeeds(60, 0);`

8. Upload the code. Press the _ARROW_UP_ button on your IR remote. If all goes well, the left wheel should start spinning slowly (what are the units on the argument again?). The wheel should stop when you press _ENTER_SAVE_.

In the Romi library, motors are objects. Each motor keeps track of its own speed and position, among other things, and there are functions that can be used to command the motor to go a certain speed or move to a particular position.

The nice part is that with the object-oriented approach, each object contains its own data and is independent of other objects. So, setting the speed for the left motor does not affect the right motor. 

To demonstrate, do the following:

9. Add a line of code to command right_motor to turn _twice_ as fast as the left motor. Look at the definition of `setWheelSpeeds()` to see what each argument does.

10. Upload and run your code. Did the wheels spin at different speeds?

11. Try commanding the right wheel to turn in the opposite direction.

# 5 Tracking motion and dead reckoning

Controlling the motion of your robot with the IR remote is useful, but eventually, you’ll want the Romi to drive autonomously. We’ll cover line following in the next activity, but here we’ll get started with _dead reckoning_. With dead reckoning, the Romi estimates its motion (position, speed, orientation) with only proprioceptive sensors. Imagine closing your eyes and walking across the room. How well do you think you could keep track of your location?

Estimating the Romi’s complete pose, the position and orientation of the robot, is a subject for more advanced modules. Here, we’ll concentrate on driving a specified (straight) distance or turning a specified angle. To do this, the program will monitor the wheel motion as the Romi drives (in the `ROBOT_DRIVE_FOR` state).

## 5.1 Setting PID control parameters

The library has a speed controller built into the Motor class. The controller is designed to use proportional-integral-derivative (PID) control adjust the power sent to the motors so that they turn at the designated speed. By default, only the proportional control is enabled, which will result in a poor performance. To maintain a prescribed speed, you will need to tune the control parameters.

Figure 2 shows a standard control loop for a motor. Starting with a target speed, the control loop determines the error between the target and actual speeds. A control law is used to convert the error to an effort – the voltage sent to the motor, which results in motion. Encoders are used to
register the actual motor speed, which is fed back through the control loop, which is why this type of control is called feedback control.

**Procedure**

1. In the setup() function, add a line of code right after `chassis.init()` to call,
    `chassis.setMotorPIDcoeffs(1, 0);`

2. In the `drive()` function, command both wheels to move at 30 cm per second.

3. Adjust proportional by increasing the first value, which is the proportional control gain, by increments of 1, each time uploading the new code to check performance. Gently grab a wheel to see how it reacts – once the motors start vibrating a little, back the value off a bit.

If you time how fast the robot is moving, you will see that it is not moving at 30 cm per second. To get them to track speed, you need to add integral control.

4. Add integral control by adjusting the second argument in increments of 0.1. Again, if you get oscillations, back the value off.

5. Record your final values in your notebook.

# 6 Calibrating the robot motion

Here, you will use library functions to command your robot to drive straight a certain distance and turn a specified angle. You’ll do some tests to _calibrate_ the kinematic parameters so that the specified motion matches the actual motion.

## 6.1 Calling library functions

The library provides a method for driving a set distance and another for turning a specified number of degrees. We have also included a function, `Chassis::checkMotionComplete()` that determines if the commanded motion is finished.

**Procedure**

1. Update the `drive()` function definition to take two arguments: a distance and a speed. What data types will you use?

2. Remove the line that previously commanded the motors to spin and replace it with a line,

    `chassis.driveFor(50, 10);`

How far and how fast will the wheel turn? (Hint: Click into the function definition.)

3. Add code to check if the motion is complete and handle the event.
    * In the state machine in the `loop()` function, uncomment the line that calls `chassis.checkMotionComplete()`.
    * Write a new function, `handleMotionComplete()`, that simply calls `idle()`. Note that we don’t call `idle()` directly from the state machine because we’ll add more complex behavior in later activities and we don’t want to clutter the state machine.

4. Run the code and open the Serial Monitor. Press the `ARROW_UP` button. Does the wheel turn for a bit and then stop? What happens if you press the `ENTER_SAVE` button while the wheel is turning? Does it stop?

5. Add code so that the `ARROW_DOWN` button commands the Romi to drive backwards the same amount.

6. Add code so that the left and right arrow buttons on the remote command the Romi to turn left and right by 90 degrees. We have provided you with a skeleton `turn()` function, which you can fill in using `chassis.turnFor().`

## 6.2 Adjusting the kinematic parameters

In Section 4.2, you entered nominal dimensions for you robot. Unfortunately, those value won’t match the actual dimensions, which will cause your robot to drive (or turn) the wrong amount. Later on, you will need to execute accurate motions for tasks like picking up and dropping off objects.

Here, you will adjust the wheel diameter and wheel track so that when you command your Romi to drive 50 cm, it drives the correct amount.

**Procedure**

1. Using a tape measure, mark out 50 cm. Set your Romi at one end and command it to drive. Did it go exactly 50 cm?

2. Adjust the wheel diameter so that the Romi will drive 50 cm.

3. Now command the Romi to turn 90 degrees. Did it over- or undershoot?

4. Adjust the wheel track until the turn is 90 degrees.

## 6.3 Testing

Here you will perform some experiments to test your system performance.

**Procedure**

1. For each of the distances below, each team will command their robot to drive that distance for 10 trials. Using a ruler, measure the actual distance travelled for each trial and calculate the average and the standard deviation of the actual motion for each set of trials.  Record the results of your distance tests as a Table. Record each set of trials as an average ± the standard deviation, which is a representation of the reliability. For example, 19.5 ± 0.8. Note: if you don’t have access to a ruler, you can use multiples of a standard 8.5” sheet of paper,
which is 21.6 cm wide and do your best to estimate the true distance.

* 20cm
* 40cm
* 60cm
* 80 cm
* 100cm

# End of Lab Thought Questions

1. Describe how you could use `setWheelSpeeds() `and a timer to drive a prescribed distance.

2. Describe a reasonable requirement for how accurately your Romi needs to be able to drive a specified distance. How did you come up with your values?

3. Describe how you calibrated your Romi to drive a given distance. Was your formula from the pre-lab (Section 2.4) accurate?

4. Did your robot performance meet the requirements? Explain.

5. In this activity, you used dead reckoning with the encoders to track how far the robot drove. List five other ways you could keep track of the motion of a wheeled vehicle.
