Welcome to the Lab-6-Moving-With-Purpose wiki!
# Laboratory Report for Lab 5 of BAE305 Spring 2026
# Lab 5 – Transistors As Switches
By: Ada Lasley and Allison Lundy

Submitted 3-3-2026
# Introduction


# Methods/Tests

UNMODIFIED CODES: 

The original code from the Arduino Project Hub
```c++
/*
 * HC-SR04 example sketch
 *
 * https://create.arduino.cc/projecthub/Isaac100/getting-started-with-the-hc-sr04-ultrasonic-sensor-036380
 *
 * by Isaac100
 */

const int trigPin = 9;
const int echoPin = 10;

float duration, distance;

void setup() {
  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);
  Serial.begin(9600);
}

void loop() {
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

  duration = pulseIn(echoPin, HIGH);
  distance = (duration*.0343)/2;
  Serial.print("Distance: ");
  Serial.println(distance);
  delay(100);
}

``` 
ORIGINAL MOTOR TEST CODE FROM ARDUINO SITE
```c++
/*
  SparkFun Inventor’s Kit
  Circuit 5B - Remote Control Robot

  Control a two wheeled robot by sending direction commands through the serial monitor.
  This sketch was adapted from one of the activities in the SparkFun Guide to Arduino.
  Check out the rest of the book at
  https://www.sparkfun.com/products/14326

  This sketch was written by SparkFun Electronics, with lots of help from the Arduino community.
  This code is completely free for any use.

  View circuit diagram and instructions at: https://learn.sparkfun.com/tutorials/sparkfun-inventors-kit-experiment-guide---v40
  Download drawings and code at: https://github.com/sparkfun/SIK-Guide-Code
*/


//the right motor will be controlled by the motor A pins on the motor driver
const int AIN1 = 13;           //control pin 1 on the motor driver for the right motor
const int AIN2 = 12;            //control pin 2 on the motor driver for the right motor
const int PWMA = 11;            //speed control pin on the motor driver for the right motor

//the left motor will be controlled by the motor B pins on the motor driver
const int PWMB = 10;           //speed control pin on the motor driver for the left motor
const int BIN2 = 9;           //control pin 2 on the motor driver for the left motor
const int BIN1 = 8;           //control pin 1 on the motor driver for the left motor

int switchPin = 7;             //switch to turn the robot on and off

const int driveTime = 20;      //this is the number of milliseconds that it takes the robot to drive 1 inch
                               //it is set so that if you tell the robot to drive forward 25 units, the robot drives about 25 inches

const int turnTime = 8;        //this is the number of milliseconds that it takes to turn the robot 1 degree
                               //it is set so that if you tell the robot to turn right 90 units, the robot turns about 90 degrees

                               //Note: these numbers will vary a little bit based on how you mount your motors, the friction of the
                               //surface that your driving on, and fluctuations in the power to the motors.
                               //You can change the driveTime and turnTime to make them more accurate

String botDirection;           //the direction that the robot will drive in (this change which direction the two motors spin in)
String distance;               //the distance to travel in each direction

/********************************************************************************/
void setup()
{
  pinMode(switchPin, INPUT_PULLUP);   //set this as a pullup to sense whether the switch is flipped

  //set the motor control pins as outputs
  pinMode(AIN1, OUTPUT);
  pinMode(AIN2, OUTPUT);
  pinMode(PWMA, OUTPUT);

  pinMode(BIN1, OUTPUT);
  pinMode(BIN2, OUTPUT);
  pinMode(PWMB, OUTPUT);

  Serial.begin(9600);           //begin serial communication with the computer

  //prompt the user to enter a command
  Serial.println("Enter a direction followed by a distance.");
  Serial.println("f = forward, b = backward, r = turn right, l = turn left");
  Serial.println("Example command: f 50");
}

/********************************************************************************/
void loop()
{
  if (digitalRead(7) == LOW)
  {                                                     //if the switch is in the ON position
    if (Serial.available() > 0)                         //if the user has sent a command to the RedBoard
    {
      botDirection = Serial.readStringUntil(' ');       //read the characters in the command until you reach the first space
      distance = Serial.readStringUntil(' ');           //read the characters in the command until you reach the second space

      //print the command that was just received in the serial monitor
      Serial.print(botDirection);
      Serial.print(" ");
      Serial.println(distance.toInt());

      if (botDirection == "f")                         //if the entered direction is forward
      {
        rightMotor(200);                                //drive the right wheel forward
        leftMotor(200);                                 //drive the left wheel forward
        delay(driveTime * distance.toInt());            //drive the motors long enough travel the entered distance
        rightMotor(0);                                  //turn the right motor off
        leftMotor(0);                                   //turn the left motor off
      }
      else if (botDirection == "b")                    //if the entered direction is backward
      {
        rightMotor(-200);                               //drive the right wheel forward
        leftMotor(-200);                                //drive the left wheel forward
        delay(driveTime * distance.toInt());            //drive the motors long enough travel the entered distance
        rightMotor(0);                                  //turn the right motor off
        leftMotor(0);                                   //turn the left motor off
      }
      else if (botDirection == "r")                     //if the entered direction is right
      {
        rightMotor(-200);                               //drive the right wheel forward
        leftMotor(255);                                 //drive the left wheel forward
        delay(turnTime * distance.toInt());             //drive the motors long enough turn the entered distance
        rightMotor(0);                                  //turn the right motor off
        leftMotor(0);                                   //turn the left motor off
      }
      else if (botDirection == "l")                   //if the entered direction is left
      {
        rightMotor(255);                                //drive the right wheel forward
        leftMotor(-200);                                //drive the left wheel forward
        delay(turnTime * distance.toInt());             //drive the motors long enough turn the entered distance
        rightMotor(0);                                  //turn the right motor off
        leftMotor(0);                                   //turn the left motor off
      }
    }
  }
  else
  {
    rightMotor(0);                                  //turn the right motor off
    leftMotor(0);                                   //turn the left motor off
  }
}
/********************************************************************************/
void rightMotor(int motorSpeed)                       //function for driving the right motor
{
  if (motorSpeed > 0)                                 //if the motor should drive forward (positive speed)
  {
    digitalWrite(AIN1, HIGH);                         //set pin 1 to high
    digitalWrite(AIN2, LOW);                          //set pin 2 to low
  }
  else if (motorSpeed < 0)                            //if the motor should drive backward (negative speed)
  {
    digitalWrite(AIN1, LOW);                          //set pin 1 to low
    digitalWrite(AIN2, HIGH);                         //set pin 2 to high
  }
  else                                                //if the motor should stop
  {
    digitalWrite(AIN1, LOW);                          //set pin 1 to low
    digitalWrite(AIN2, LOW);                          //set pin 2 to low
  }
  analogWrite(PWMA, abs(motorSpeed));                 //now that the motor direction is set, drive it at the entered speed
}

/********************************************************************************/
void leftMotor(int motorSpeed)                        //function for driving the left motor
{
  if (motorSpeed > 0)                                 //if the motor should drive forward (positive speed)
  {
    digitalWrite(BIN1, HIGH);                         //set pin 1 to high
    digitalWrite(BIN2, LOW);                          //set pin 2 to low
  }
  else if (motorSpeed < 0)                            //if the motor should drive backward (negative speed)
  {
    digitalWrite(BIN1, LOW);                          //set pin 1 to low
    digitalWrite(BIN2, HIGH);                         //set pin 2 to high
  }
  else                                                //if the motor should stop
  {
    digitalWrite(BIN1, LOW);                          //set pin 1 to low
    digitalWrite(BIN2, LOW);                          //set pin 2 to low
  }
  analogWrite(PWMB, abs(motorSpeed));                 //now that the motor direction is set, drive it at the entered speed
}
```






<p align="center">
<img width="482" height="521" alt="Screenshot 2026-03-01 at 10 06 25 PM" src="https://github.com/user-attachments/assets/f03ad8fc-ed4d-44d7-9f2d-9eb44a46735b" />
<br>
  <em>
  <br> Image 7. Reference diagram for circuit 4 with the motors </em>
</p>


# Results

In order to create the groundwork for being able to read distances through the serial monitor, first we created this simple circuit with the ultrasonic sensor.

In the provided schematic, the trig pin of the sensor was connected to pin 11 and the echo pin was connected to pin 12, so we modified Code 1 to reflect these pin connections. 

```c++
const int trigPin = 11; //trig pin connected to pin 11
const int echoPin = 12; //echo pin connected to pin 12

float duration, distance; //holds length of sound wave and distance to object

void setup() {
  pinMode(trigPin, OUTPUT); //sets trigpin as output
  pinMode(echoPin, INPUT);  //sets echopin as input
  Serial.begin(9600);       //establish communications 
}

void loop() {
  digitalWrite(trigPin, LOW);   //make sure loop starts with pin LOW
  delayMicroseconds(2);         //make sure pin is LOW for 2 ms
  digitalWrite(trigPin, HIGH);  //set to HIGH to send out sound waves
  delayMicroseconds(10);        //send out sound waves for 10 ms
  digitalWrite(trigPin, LOW);   //turn off sound waves with LOW

  duration = pulseIn(echoPin, HIGH);  //we want to start timing when the echo pin is HIGH
  distance = (duration*.0343)/2;      //calculate distance
  Serial.print("Distance: ");         //print distance label
  Serial.println(distance);           //print distance
  delay(100);                         //wait 
}

```
Using this code, we were able to successfully observe a live feed of changing distances in the serial monitor.

Next, we constructed the motor portion of the circuit with the motor driver and two motors. 

While the original motor test code had a switch portion, we were not using a switch in this lab. Therefore, we removed that section from the motor test code. 

```c++
//the right motor will be controlled by the motor A pins on the motor driver
const int AIN1 = 13;           //control pin 1 on the motor driver for the right motor
const int AIN2 = 12;            //control pin 2 on the motor driver for the right motor
const int PWMA = 11;            //speed control pin on the motor driver for the right motor

//the left motor will be controlled by the motor B pins on the motor driver
const int PWMB = 10;           //speed control pin on the motor driver for the left motor
const int BIN2 = 9;           //control pin 2 on the motor driver for the left motor
const int BIN1 = 8;           //control pin 1 on the motor driver for the left motor

const int driveTime = 20;      //this is the number of milliseconds that it takes the robot to drive 1 inch
                               //it is set so that if you tell the robot to drive forward 25 units, the robot drives about 25 inches

const int turnTime = 8;        //this is the number of milliseconds that it takes to turn the robot 1 degree
                               //it is set so that if you tell the robot to turn right 90 units, the robot turns about 90 degrees

                               //Note: these numbers will vary a little bit based on how you mount your motors, the friction of the
                               //surface that your driving on, and fluctuations in the power to the motors.
                               //You can change the driveTime and turnTime to make them more accurate

String botDirection;           //the direction that the robot will drive in (this change which direction the two motors spin in)
String distance;               //the distance to travel in each direction

/********************************************************************************/
void setup()
{
  
  //set the motor control pins as outputs
  pinMode(AIN1, OUTPUT);
  pinMode(AIN2, OUTPUT);
  pinMode(PWMA, OUTPUT);

  pinMode(BIN1, OUTPUT);
  pinMode(BIN2, OUTPUT);
  pinMode(PWMB, OUTPUT);

  Serial.begin(9600);           //begin serial communication with the computer

  //prompt the user to enter a command
  Serial.println("Enter a direction followed by a distance.");
  Serial.println("f = forward, b = backward, r = turn right, l = turn left");
  Serial.println("Example command: f 50");
}

/********************************************************************************/
void loop()
{
  if (true)
  {                                                     //if the switch is in the ON position
    if (Serial.available() > 0)                         //if the user has sent a command to the RedBoard
    {
      botDirection = Serial.readStringUntil(' ');       //read the characters in the command until you reach the first space
      distance = Serial.readStringUntil(' ');           //read the characters in the command until you reach the second space

      //print the command that was just received in the serial monitor
      Serial.print(botDirection);
      Serial.print(" ");
      Serial.println(distance.toInt());

      if (botDirection == "f")                         //if the entered direction is forward
      {
        rightMotor(200);                                //drive the right wheel forward
        leftMotor(200);                                 //drive the left wheel forward
        delay(driveTime * distance.toInt());            //drive the motors long enough travel the entered distance
        rightMotor(0);                                  //turn the right motor off
        leftMotor(0);                                   //turn the left motor off
      }
      else if (botDirection == "b")                    //if the entered direction is backward
      {
        rightMotor(-200);                               //drive the right wheel forward
        leftMotor(-200);                                //drive the left wheel forward
        delay(driveTime * distance.toInt());            //drive the motors long enough travel the entered distance
        rightMotor(0);                                  //turn the right motor off
        leftMotor(0);                                   //turn the left motor off
      }
      else if (botDirection == "r")                     //if the entered direction is right
      {
        rightMotor(-200);                               //drive the right wheel forward
        leftMotor(255);                                 //drive the left wheel forward
        delay(turnTime * distance.toInt());             //drive the motors long enough turn the entered distance
        rightMotor(0);                                  //turn the right motor off
        leftMotor(0);                                   //turn the left motor off
      }
      else if (botDirection == "l")                   //if the entered direction is left
      {
        rightMotor(255);                                //drive the right wheel forward
        leftMotor(-200);                                //drive the left wheel forward
        delay(turnTime * distance.toInt());             //drive the motors long enough turn the entered distance
        rightMotor(0);                                  //turn the right motor off
        leftMotor(0);                                   //turn the left motor off
      }
    }
  }
  else
  {
    rightMotor(0);                                  //turn the right motor off
    leftMotor(0);                                   //turn the left motor off
  }
}
/********************************************************************************/
void rightMotor(int motorSpeed)                       //function for driving the right motor
{
  if (motorSpeed > 0)                                 //if the motor should drive forward (positive speed)
  {
    digitalWrite(AIN1, HIGH);                         //set pin 1 to high
    digitalWrite(AIN2, LOW);                          //set pin 2 to low
  }
  else if (motorSpeed < 0)                            //if the motor should drive backward (negative speed)
  {
    digitalWrite(AIN1, LOW);                          //set pin 1 to low
    digitalWrite(AIN2, HIGH);                         //set pin 2 to high
  }
  else                                                //if the motor should stop
  {
    digitalWrite(AIN1, LOW);                          //set pin 1 to low
    digitalWrite(AIN2, LOW);                          //set pin 2 to low
  }
  analogWrite(PWMA, abs(motorSpeed));                 //now that the motor direction is set, drive it at the entered speed
}

/********************************************************************************/
void leftMotor(int motorSpeed)                        //function for driving the left motor
{
  if (motorSpeed > 0)                                 //if the motor should drive forward (positive speed)
  {
    digitalWrite(BIN1, HIGH);                         //set pin 1 to high
    digitalWrite(BIN2, LOW);                          //set pin 2 to low
  }
  else if (motorSpeed < 0)                            //if the motor should drive backward (negative speed)
  {
    digitalWrite(BIN1, LOW);                          //set pin 1 to low
    digitalWrite(BIN2, HIGH);                         //set pin 2 to high
  }
  else                                                //if the motor should stop
  {
    digitalWrite(BIN1, LOW);                          //set pin 1 to low
    digitalWrite(BIN2, LOW);                          //set pin 2 to low
  }
  analogWrite(PWMB, abs(motorSpeed));                 //now that the motor direction is set, drive it at the entered speed
}
```
Using this code, we were able to verify that both motors worked and could turn forwards, backwards, and in opposite directions to each other.

Next, our goal was to be able to send commands to the serial port to move both motors with at least 3 different speeds while stopping if the distance read by the sensor was less than 10 cm. We chose to do this by having the user input a string of `"direction[space]speed[space]"`, where the program would take this string, split it up into separate direction and speed strings, and then assign a motor direction and speed based on these string identities. In order to make sure that the motors would only run at a sensed distance of over 10 cm, we replaced the `if(true)` statement in the motor test code with an 'if(distance > 10)` statement, meaning that the loop would only run if the sensors detected the robot was far enough away from the obstacle.

```c++
//the right motor will be controlled by the motor A pins on the motor driver
const int AIN1 = 13;           //control pin 1 on the motor driver for the right motor
const int AIN2 = 12;            //control pin 2 on the motor driver for the right motor
const int PWMA = 11;            //speed control pin on the motor driver for the right motor

//the left motor will be controlled by the motor B pins on the motor driver
const int PWMB = 10;           //speed control pin on the motor driver for the left motor
const int BIN2 = 9;           //control pin 2 on the motor driver for the left motor
const int BIN1 = 8;           //control pin 1 on the motor driver for the left motor

const int driveTime = 20;      //this is the number of milliseconds that it takes the robot to drive 1 inch
                               //it is set so that if you tell the robot to drive forward 25 units, the robot drives about 25 inches

const int turnTime = 8;        //this is the number of milliseconds that it takes to turn the robot 1 degree
                               //it is set so that if you tell the robot to turn right 90 units, the robot turns about 90 degrees

                               //Note: these numbers will vary a little bit based on how you mount your motors, the friction of the
                               //surface that your driving on, and fluctuations in the power to the motors.
                               //You can change the driveTime and turnTime to make them more accurate

String botDirection;           //the direction that the robot will drive in (this change which direction the two motors spin in)
String speedInput;               //the inputted speed by the user
int motor;
int duration;
int distance;

const int trigPin = 6; //trig pin connected to pin 6
const int echoPin = 7; //echo pin connected to pin 7
/********************************************************************************/
void setup()
{

  //set the motor control pins as outputs
  pinMode(AIN1, OUTPUT);
  pinMode(AIN2, OUTPUT);
  pinMode(PWMA, OUTPUT);

  pinMode(BIN1, OUTPUT);
  pinMode(BIN2, OUTPUT);
  pinMode(PWMB, OUTPUT);

  Serial.begin(9600);           //begin serial communication with the computer

  //prompt the user to enter a command
  Serial.println("Enter a direction followed by a speed.");
  Serial.println("f = forward, b = backward, r = turn right, l = turn left fast = fast, med = medium, slow = slow, stop = stop motor");
  Serial.println("Example command: f fast");

float duration, distance; //holds length of sound wave and distance to object

  pinMode(trigPin, OUTPUT); //sets trigpin as output
  pinMode(echoPin, INPUT);  //sets echopin as input
  Serial.begin(9600);       //establish communications 

}

/********************************************************************************/

void loop()
{

  digitalWrite(trigPin, LOW);   //make sure loop starts with pin LOW
  delayMicroseconds(2);         //make sure pin is LOW for 2 ms
  digitalWrite(trigPin, HIGH);  //set to HIGH to send out sound waves
  delayMicroseconds(10);        //send out sound waves for 10 ms
  digitalWrite(trigPin, LOW);   //turn off sound waves with LOW

  duration = pulseIn(echoPin, HIGH);  //we want to start timing when the echo pin is HIGH
  distance = (duration*.0343)/2;      //calculate distance
  Serial.print("Distance: ");         //print distance label
  Serial.println(distance);           //print distance
  delay(100);                         //wait 
  
  if (distance > 10)  //if the switch is in the ON position
  {
    if (Serial.available() > 0)                         //if the user has sent a command to the RedBoard
    {
      botDirection = Serial.readStringUntil(' ');       //read the characters in the command until you reach the first space
      speedInput = Serial.readStringUntil(' ');           //read the characters in the command until you reach the second space

      //print the command that was just received in the serial monitor
      Serial.print(botDirection);
      Serial.print(" ");
      Serial.println(speedInput);

      motor = decSpeed(speedInput);                   //set variable motor equal to the translated value from the decSpeed function
 
      Serial.println(motor);                          //debugging print line in command window

      if (botDirection == "f")                         //if the entered direction is forward
      {
        rightMotor(motor);                                //drive the right wheel forward
        leftMotor(motor);                                 //drive the left wheel forward
        
      }
      else if (botDirection == "b")                    //if the entered direction is backward
      {
        rightMotor(-motor);                               //drive the right wheel forward
        leftMotor(-motor);                                //drive the left wheel forward
       
      }
      else if (botDirection == "r")                     //if the entered direction is right
      {
        rightMotor(-motor);                               //drive the right wheel forward
        leftMotor(motor);                                 //drive the left wheel forward
       
      }
      else if (botDirection == "l")                   //if the entered direction is left
      {
        rightMotor(motor);                                //drive the right wheel forward
        leftMotor(-motor);                                //drive the left wheel forward
        
      }
    }
  }
  else
  {
    rightMotor(0);                                  //turn the right motor off
    leftMotor(0);                                   //turn the left motor off
  }
     
}
/********************************************************************************/
void rightMotor(int motorSpeed)                       //function for driving the right motor
{
  if (motorSpeed > 0)                                 //if the motor should drive forward (positive speed)
  {
    digitalWrite(AIN1, HIGH);                         //set pin 1 to high
    digitalWrite(AIN2, LOW);                          //set pin 2 to low
  }
  else if (motorSpeed < 0)                            //if the motor should drive backward (negative speed)
  {
    digitalWrite(AIN1, LOW);                          //set pin 1 to low
    digitalWrite(AIN2, HIGH);                         //set pin 2 to high
  }
  else                                                //if the motor should stop
  {
    digitalWrite(AIN1, LOW);                          //set pin 1 to low
    digitalWrite(AIN2, LOW);                          //set pin 2 to low
  }
  analogWrite(PWMA, abs(motorSpeed));                 //now that the motor direction is set, drive it at the entered speed
}

/********************************************************************************/
void leftMotor(int motorSpeed)                        //function for driving the left motor
{
  if (motorSpeed > 0)                                 //if the motor should drive forward (positive speed)
  {
    digitalWrite(BIN1, HIGH);                         //set pin 1 to high
    digitalWrite(BIN2, LOW);                          //set pin 2 to low
  }
  else if (motorSpeed < 0)                            //if the motor should drive backward (negative speed)
  {
    digitalWrite(BIN1, LOW);                          //set pin 1 to low
    digitalWrite(BIN2, HIGH);                         //set pin 2 to high
  }
  else                                                //if the motor should stop
  {
    digitalWrite(BIN1, LOW);                          //set pin 1 to low
    digitalWrite(BIN2, LOW);                          //set pin 2 to low
  }
  analogWrite(PWMB, abs(motorSpeed));                 //now that the motor direction is set, drive it at the entered speed
}

/*******************************************************************************/
int decSpeed(String speedInput)                      //fucntion to translate speed input into motor speed
{
  int newMotor;                                      //ner variable newMotor for this chunk

if (speedInput == "fast")                           //if user inputs fast, set speed to 250
      {
        newMotor = 250;

      }
       else if (speedInput == "med")              //if user inputs med, set speed to 175
      {
        newMotor = 175;

      }
       else if (speedInput == "slow")              //if user inputs slow, set speed to 100
      {
        newMotor = 100;

      }
       else if (speedInput == "stop")              //if user inputs stop, set speed to 0
      {
        newMotor = 0;

      }
      return newMotor;
}
```

In order to convert the second string segment into a readable motor speed, we also created a function with an if-elseif statement at the very end where the function-specific variable `newMotor` would be set to different values depending on the contents of `speedInput` (the speed section of the string). This variable `newMotor` would then be called in the main loop by ` motor = decSpeed(speedInput);`, setting the main code variable `motor` equal to the numerical motor value, and using this variable as the speed in the if-elseif statement that reads the motor direction and outputs motor behavior. 

While this concept of reading the string, converting it into a motor value in a function, and then calling it as a variable in the main function should be sound, our group was unable to get this code to work during the lab time, and the block shown above is as far as we got.

# Discussion

When using the sensing system to calculate distances to an obstacle, we found that the output was constrained by 2 decimal places and measured in centimeters, meaning that the resolution of the sensing system was .1mm. After moving the obstacle by one millimeter by using a ruler, we were able to observe that the accuracy of the sensing system was far less than its actual decimal-place constraint, with the serial monitor reading a one millimeter change in difference as a .34 centimeter one. Even while the sensor and the obstacle were being held completely still, the distance value oscillated between 9.54 and 9.42, indicating that the distance readings are not very precise on the millimeter scale. However, these reading fluctuations did not impact the system's ability to reasonably determine distance on the centimeter scale, meaning that we would be able to use this device and code for measuring larger values later in the lab, such as making the robot stop moving 10 cm from an obstacle. If this distance was 10 millimeters, though, we would have needed a system that could more accurately and precisely discern distances at that small spatial scale.

When testing the motors, the minimum speed number in the `rightMotor()` and `leftMotor()` statements statement that would move the motors was 130.

Our main issue in this lab was debugging the final code that would allow the user to input direction and speed as a string and output them as motor behaviors. While this program was able to read distances and output them in the serial monitor, we had trouble actually getting the motors to move. We suspect that this is due to some kind of nested bracket issue that is responsible for the code not being read correctly. For debugging purposes, we included several string outputs to the serial monitor during different sections in order to diagnose which parts of the code were actually being executed. While we were trying to fix the code, we reached several different states of failure to complete the objective, including but not limited to:
- The serial monitor not registering user inputs at all and only showing a scrolling line of read distances
- The code not assigning a motor speed or direction even when the serial monitor acknowledged the correct speedInput and botDirection strings
- The motor speed being set to 0 even when the serial monitor acknowledged the speedInput string as being fast, medium, or slow

These specific errors caused us to believe that our issues were somewhere with the logic, as it was clear that certain parts of the code were just not connecting in the way that we had intended, and there was likely some issue with brackets or failing to complete an if-elseif statement that were preventing the code from working as we had intended.


# Conclusion



