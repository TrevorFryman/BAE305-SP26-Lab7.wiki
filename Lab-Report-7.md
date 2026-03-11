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
1. With the area left on your breadboard, wire the HC-05 module using Figure 2 as a reference.
> * Use pins 2 and 3 for Rx and Tx, respectively. Make sure to include the 1k Ohm - 2k Ohm voltage divider.
<img width="597" height="354" alt="image" src="https://github.com/user-attachments/assets/ae1de89a-579b-4240-be9e-e3dadf012e53" />

> Figure 2: HC-05 Wiring diagram. 

2. In Arduino IDE, open up the code used to spin the motors and insert the following provided code.
> * Be sure to pay attention to where each line of code goes. You might have to change some of the variable names to fit the code you already have.

````cpp
//---------------------------------------------------------------------------
// INCLUDE THESE LINES AT THE BEGINNING OF THE SKETCH FILE
#include <SoftwareSerial.h>

SoftwareSerial mySerial(2, 3); // HC-05 Tx connected to Arduino #2 & HC-05 Rx to Arduino #3

const byte numChars = 16;       
char receivedChars[numChars];  // an array to store the received data
char tempChars[numChars];

char botDir[numChars] = {0};         // char type variable for the direction of the robot
int botSpeed = 0;           //stores the speed of the whole robot
boolean newData = false;

//---------------------------------------------------------------------------
// INCLUDE THIS LINE WITHIN THE SETUP FUNCTION
  mySerial.begin(9600);       //Default Baud Rate for software serial communications

//---------------------------------------------------------------------------
// INCLUDE THESE LINES WITHIN THE LOOP FUNCTION BELOW THE
// "if (Serial.available() > 0)                         //if the user has sent a command to the RedBoard"
// LINE
  recvWithEndMarker();                    // Calls a function to check the software serial port
  if (newData == true)                    // Any new data from the software serial port?
  {
    strcpy(tempChars, receivedChars);    // Creates a copy of the received data
    parseData();                         // Call to a function that parses the received Data
    botDirection = botDir;               // Assigns the direction received via softweare serial port
    motorSpeed = botSpeed;               // Assigns the speed received via softweare serial port
    newData = false;                     // Reset the new data flag
    Serial.println(botDirection);        // Print new direction and speed
    Serial.println(motorSpeed);
  }

//---------------------------------------------------------------------------
// INCLUDE THESE TWO FUNCTIONS AT THE END OF THE SKETCH

/********************************************************************************/
void recvWithEndMarker() {
    static byte ndx = 0;
    char endMarker = '\n';
    char rc;
    while (mySerial.available() > 0 && newData == false){
      rc = mySerial.read();
      if (rc != endMarker) {
        receivedChars[ndx] = rc;
        ndx++;
        if (ndx >= numChars){
          ndx = numChars - 1;
        }
      }
      else {
        receivedChars[ndx] = '\0'; // terminate the string
        ndx = 0;
        newData = true;
      }
    }
}
/*****************************************************************************************/
void parseData() {      // split the data into its parts

    char * strtokIndx; // this is used by strtok() as an index
    strtokIndx = strtok(tempChars," ");      // get the first part - the string
    strcpy(botDir, strtokIndx); // copy it to messageFromPC
 
    strtokIndx = strtok(NULL, "\l\n"); // this continues where the previous call left off
    //strcpy(botSpeed, strtokIndx); // Use this line for sending speed as text
    botSpeed = atoi(strtokIndx);     // Use this line for sending speed as an integer

}

````

> Figure 3: Provide code to insert throughout your motor speed control code.

3. In App Inventor 2:

3a. Create a copy of the previous MIT App Inventor project.

3b. In the Designer, add a BluetoothClient component and a ListPicker component 

3c. Replace the original serial connection button with the ListPicker. 

3d. Program the ListPicker to display available paired Bluetooth devices. 

3e. Replace the serial communication blocks with Bluetooth blocks using "BluetoothClient.SendText" 

3f. Add a newline character (/n) to each command so the Arduino can detect the end of the command string. 

3g. Install the updated application on the smartphone. 

3h. Pair the phone with the HC-05 Bluetooth module. 

4. Test the wireless control functionality.

<img width="732" height="452" alt="image" src="https://github.com/user-attachments/assets/e984b7ff-947f-4687-897e-4ca392b13dae" />

> Figure 4: Given example of blocks to add for Bluetooth Control.
# Results

# Discussion

# Conclusion