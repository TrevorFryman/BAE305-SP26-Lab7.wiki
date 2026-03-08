# Laboratory 7 - There's an App for That: App Development
* Trevor Fryman
* Cole Crumbaker 
Date Submitted: 

# Introduction

## Materials
* SparkFun Inventor's Kit
>* RedBoard
>* Ultrasonic sensor
>* Two motors
>* Motor Driver
>* Battery pack
* HC-05 Bluetooth UART Module
* A 1k Ohm and a 2k Ohm resistor

# Methods
## Equipment 
* Computer running Arduino IDE and Chrome Browser
* Smartphone running an Android OS
>* With the __MIT AI2 Companion__ app installed

## Part 1 - Assemble and Test Your Robot
> Use serial imports with the completed robot connected to your computer to control it in the Serial Monitor from Arduino IDE.
1. Assemble the SparkFun robot.
* Attach wheels to the motors and circuit used in Lab 6.
2. Make sure the robot moves forward, backward, right, and left at different speeds using commands sent via serial port communication.
> You might have to change the minimum speed required to move the robot.
3. Attach the battery pack to the bottom of the robot.
> Make sure it does not drag on the floor when the binder clip is installed.
4. **Discussion question:** In the previous lab, we found out the minimum speed that will spin the motors. Now determine the minimum speed needed to move the completed car.

## Part 2 - Develop the App
> Develop an app to connect your Android phone to control your assembled robot.
1. Create an account for App Inventor 2 Web-based tool and log in to it.
2. Create a new project and give it a **__spicy__** name by some combination of the team members' names. 
> Make it different from everyone else in the lab. 
3. In the Designer environment, add the following:
* One button to initialize serial communication
* Label to display messages received from the Arduino
* Control buttons for the robot's movement
4. Add the following components from the App Inventor libraries:
* Serial communication component
* Clock Component
5. Switch to the Blocks environment and program the logic to open serial communication when the connection button is pressed.
6. Program each control button to send a command string to the Arduino using serial communication.
7. Build the application as an APK file and install it on the smartphone using the generated QR code.
8. Connect the smartphone to the RedBoard using a USB adapter and Arduino cable.
9. Test the application by controlling the robot through the phone interface.
<img width="782" height="671" alt="image" src="https://github.com/user-attachments/assets/0ba74ab9-a9c5-4e5e-a947-8a371a2046d7" />

> Figure 1: Given example of blocks needed to control the serial communications.

## Part 3 - Wireless Remote
> Modify your app so that you can connect your Android phone to your robot using Bluetooth.
1.

# Results

# Discussion

# Conclusion