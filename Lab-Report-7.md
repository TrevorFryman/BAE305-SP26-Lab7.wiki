# Laboratory 7 - There's an App for That: App Development
* Trevor Fryman
* Cole Crumbaker 

Date Submitted: March 23rd, 2026

# Introduction

In this lab, you will use the combined code you have gathered throughout the last few labs and transfer it into your very own app!
With the help of MIT App Developer, you will create a code that allows your robot to be controlled on an app by a serial port from the robot to a andriod phone. This will be taken a step further by giving your robot a Bluetooth connection feature!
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
// "if (Serial.available() > 0)                         //if the user has sent a command to the RedBoard."
// LINE
  recvWithEndMarker();                    // Calls a function to check the software serial port
  if (newData == true)                    // Any new data from the software serial port?
  {
    strcpy(tempChars, receivedChars);    // Creates a copy of the received data
    parseData();                         // Call to a function that parses the received Data
    botDirection = botDir;               // Assigns the direction received via software serial port
    motorSpeed = botSpeed;               // Assigns the speed received via software serial port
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

**Overall Code: Code using the motor control speed from __lab 6__ and the code provided in the lab 7 manual.**

````cpp
//---------------------------------------------------------------------------

#include <SoftwareSerial.h>   //Incudes Software to program

SoftwareSerial mySerial(2, 3); // HC-05 Tx connected to Arduino #2 & HC-05 Rx to Arduino #3

const byte numChars = 16;      // set a constant array value 
char receivedChars[numChars];  // an array to store the received data
char tempChars[numChars];      // set a temp value for numChars

char botDir[numChars] = {0};         // char type variable for the direction of the robot
int botSpeed = 0;           //stores the speed of the whole robot
boolean newData = false;

//---------------------------------------------------------------------------
//the right motor will be controlled by the motor A pins on the motor driver
const int AIN1 = 13;           //control pin 1 on the motor driver for the right motor
const int AIN2 = 12;            //control pin 2 on the motor driver for the right motor
const int PWMA = 11;            //speed control pin on the motor driver for the right motor
//the left motor will be controlled by the motor B pins on the motor driver
const int PWMB = 10;           //speed control pin on the motor driver for the left motor
const int BIN2 = 9;           //control pin 2 on the motor driver for the left motor
const int BIN1 = 8;           //control pin 1 on the motor driver for the left motor

const int driveTime = 20;      //this is the number of milliseconds that it takes the robot to drive 1 inch
const int turnTime = 8;        //this is the number of milliseconds that it takes to turn the robot 1 degree

String botDirection;           //the direction that the robot will drive in (this changes which direction the two motors spin in)
String speed;               //the speed to travel in each directionconst int speedlow = 30;

const int trigPin = 6; // Pin that the trig is connected to.
const int echoPin = 7; // Pin that the echo is connected to.
float duration, D; // Duration: Length of soundwave, D: How far object is.
// float creates inputs for later on.

/********************************************************************************/

void setup()
{
  //set the motor control pins as outputs
  pinMode(AIN1, OUTPUT); //set right motor output to pin 13 on arduino 
  pinMode(AIN2, OUTPUT); //set right motor output to pin 12 on arduino 
  pinMode(PWMA, OUTPUT); //set right motor speed output to pin 11 on arduino 

  pinMode(BIN1, OUTPUT); //set left motor output to pin 10 on arduino 
  pinMode(BIN2, OUTPUT); //set left motor output to pin 9 on arduino 
  pinMode(PWMB, OUTPUT); //set left motor speed output to pin 8 on arduino 

  pinMode(trigPin, OUTPUT); //set ultrasonic sensor trig output to pin 6
  pinMode(echoPin, INPUT); //set ultrasonic sensor echo input to pin 7

  Serial.begin(9600);   //begin serial communication with the computer
  mySerial.begin(9600);       //Default Baud Rate for software serial communications
  
  //prompt the user to enter a command
  Serial.println("Enter a direction followed by a speed."); //print what to imput
  Serial.println("f = forward, b = backward, r = turn right, l = turn left"); //print options for directions
  Serial.println("low = low speed, med = medium speed, high = high speed"); //print options for speed
  Serial.println("Example command: f low "); //provide an example of an input
}

/********************************************************************************/
void loop()
{
  int x; //establish "x" as an integer

  digitalWrite(trigPin, LOW); //pin 6 voltage off
  delayMicroseconds(2); //wait 2 microseconds
  digitalWrite(trigPin, HIGH); //pin 6 voltage on
  delayMicroseconds(10); //wait 10 microseconds
  digitalWrite(trigPin, HIGH); //pin 6 voltage on
  duration = pulseIn(echoPin, HIGH); //establish variable "duration" from pin 7 received data
  D = (duration*.0343)/2; //calculate the distance in centimeters from input of pin 7
  delay(5000); //wait 5 seconds
  Serial.println(D); //used to see if distance is printed correctly
  if (D > 10) // if under 10 cm stop motors

  {                                                    
    if (Serial.available() > 0) //if the user has sent a command to the RedBoard
    {
      recvWithEndMarker();                    // Calls a function to check the software serial port
      if (newData == true)                    // Any new data from the software in serial port?                 
      {
        strcpy(tempChars, receivedChars);    // Creates a copy of the received data
        parseData();                         // Call to a function that parses the received Data
        botDirection = botDir;               // Assigns the direction received via software serial port
        speed = botSpeed;               // Assigns the speed received via software serial port
        newData = false;                     // Reset the new data flag
        Serial.println(botDirection);        // Print new direction and speed
        Serial.println(speed);
      }
    
      
      botDirection = Serial.readStringUntil(' '); //read the characters in the command until you reach the first space
      speed = Serial.readStringUntil(' '); //read the characters in the command until you reach the second space
      Serial.print(speed); //send input data to arduino for speed
      Serial.print(botDirection); //send input data to arduino for direction
      Serial.println(" "); //send output data from arduino to computer to display direction and speed
      
      if (speed == "low"){ //if speed input is "low" set x value to 100
        x = 100;
        Serial.println(x); //print value of speed
        Serial.println(speed);
     } else if (speed == "med"){ //if speed input is "med" set x value to 175
         x = 175;
         Serial.println(x); //print value of speed
        Serial.println(speed);
     } else if (speed == "high"){ //if speed input is "high" set x value to 255
        x = 255;
        Serial.println(x); //print value of speed
        Serial.println(speed);
      }
      
      if (botDirection == "f")  //if the entered direction is forward
      {
        rightMotor(x);   //drive the right wheel forward
        leftMotor(x);    //drive the left wheel forward    
      }
      else if (botDirection == "b")  //if the entered direction is backward
      {
        rightMotor(-x);   //drive the right wheel forward
        leftMotor(-x);    //drive the left wheel forward     
      }
      else if (botDirection == "r")  //if the entered direction is right
      {
        rightMotor(-x); //drive the right wheel forward
        leftMotor(x);   //drive the left wheel forward       
      }
      else if (botDirection == "l") //if the entered direction is left
      {
        rightMotor(x); //drive the right wheel forward
        leftMotor(-x); //drive the left wheel forward
      }
      else if (botDirection == "stop") //if user input is stop
      {
        rightMotor(0); //turn off motor
        leftMotor(0); //turn off motor
      }  
    }
  }
  
  else
  {
    rightMotor(0); //turn the right motor off if no user input
    leftMotor(0); //turn the left motor off if no user input
  }
}
/********************************************************************************/
void rightMotor(int motorSpeed)  //function for driving the right motor
{
  if (motorSpeed > 0)           //if the motor should drive forward (positive speed)
  {
    digitalWrite(AIN1, HIGH);   //set pin 13 voltage to on
    digitalWrite(AIN2, LOW);    //set pin 12 voltage to off
  }
  else if (motorSpeed < 0)     //if the motor should drive backward (negative speed)
  {
    digitalWrite(AIN1, LOW);    //set pin 13 voltage to off
    digitalWrite(AIN2, HIGH);   //set pin 12 voltage to on
  }
  else                       //if the motor should stop
  {
    digitalWrite(AIN1, LOW);  //set pin 13 voltage to off
    digitalWrite(AIN2, LOW);  //set pin 12 voltage to off
  }
  analogWrite(PWMA, abs(motorSpeed)); //now that the motor direction is set, drive it at the entered speed
}

/********************************************************************************/
void leftMotor(int motorSpeed) //function for driving the left motor
{
  if (motorSpeed > 0)        //if the motor should drive forward (positive speed)
  {
    digitalWrite(BIN1, HIGH); //set pin 8 voltage to on
    digitalWrite(BIN2, LOW);  //set pin 9 voltage to off
  }
  else if (motorSpeed < 0)   //if the motor should drive backward (negative speed)
  {
    digitalWrite(BIN1, LOW);  //set pin 8 voltage to off
    digitalWrite(BIN2, HIGH); //set pin 9 voltage to on
  }
  else                         //if the motor should stop
  {
    digitalWrite(BIN1, LOW);  //set pin 8 voltage to off
    digitalWrite(BIN2, LOW);  //set pin 9 voltage to off
  }
  analogWrite(PWMB, abs(motorSpeed));  //now that the motor direction is set, drive it at the entered speed
}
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
<img width="430" height="600" alt="image" src="https://github.com/user-attachments/assets/21e35fbd-e837-44ff-a2c5-23370844c81c" />

Image 1: App Designer user interface.

<img width="400" height="300" alt="image" src="https://github.com/user-attachments/assets/69528887-cc26-4ffa-b47c-b8ee26751196" />

<img width="400" height="450" alt="image" src="https://github.com/user-attachments/assets/281998a6-8eaf-482f-af2b-10d29d2f1913" />

<img width="400" height="450" alt="image" src="https://github.com/user-attachments/assets/1b76de44-43f7-41d9-aa98-2db02d969c4d" />

<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/d0fdf8c2-6f81-4626-9e78-13a4885eb7cf" />

Image 2-5: App Block Window

For the App Block Window, the flow first starts with initializing everything to begin the process. After the variables have been initialized, the next block allows the initialization of the code sequence to happen when the button "Initialize" is clicked. After that, the input position of forward, backward, left, and right is allowed to be selected via the app designer user interface. In these blocks, once the direction is set, the speed input in the user interface is read to get the car to move at a designated speed of slow, medium, or high, depending on the position of the slider. When "Stop" is clicked, the car will stop moving. 

Link to the app we created:
https://github.com/TrevorFryman/BAE305-SP26-Lab7/blob/d6ba02c43e49e3333f3d0f5f2ec0a930b4c44632/FryBakerOmega.aia

For the remaining code to enable a Bluetooth connection, we did not get it to work, nor did we complete the required steps. The time remaining for the lab came to a close when we reached this point, so we were unable to finish and test our new app design with Bluetooth capability.  

# Discussion

**Discussion Question: __In a previous lab, we found out the minimum speed that will move the motors.
What is the minimum speed that will move the complete car?__**

When testing speeds with the car, we found that the minimum value input required for our fully built car was 65. The added weight and friction due to the extra components on the car make the needed speed for the build to be significantly higher than just the motor itself. 


# Conclusion
In conclusion, using the app can allow us to quickly make a usable interface accessed through the smartphone. Although we did not complete the full Bluetooth app connection, we can identify how using the MIT App Inventor could be greatly beneficial in making an easy-to-use interface for the car and future project designs. In the user interface for the app, a label described as "ListPicker1" was added for the Bluetooth connection, but it is unclear what exactly this label is used for since it remained unnamed. Being more precise with naming and organization is something that we will have to take into greater consideration. Better organization and naming will create an easier workflow for us to follow for future projects.