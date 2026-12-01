# AI-ARD


 
Student ID: U23MTE1038
CHISOM OKEY-EZEOKAFOR .J.


Project Overview

This project demonstrates a basic digital switching operation using a microcontroller. A pushbutton serves as the input device, while an LED functions as the output indicator. Each time the button is activated, the LED changes its current state — switching from OFF to ON or from ON to OFF.

The circuit was implemented on two different development platforms: the Arduino Uno and the ESP32 DevKit. Both configurations perform the same operation, although their respective input and output pins differ.

The entire circuit arrangement and program functionality were developed and tested using the Wokwi online simulation environment.


**Project Directory Structure**

The project files are organized into two separate directories:

arduino_uno/ – Contains the source code designed for the Arduino Uno board.

esp32/ – Holds the corresponding program written for the ESP32 platform.



**Hardware Pin Configuration**

The following table outlines the connections assigned to the input and output components on each microcontroller:

Component

Arduino Uno

ESP32

LED

Digital Pin 5

GPIO 5

Pushbutton

Digital Pin 3

GPIO 4



Circuit Assembly and Connections



**1. Arduino Uno Configuration**

Connect digital pin 5 to a resistor, then to the LED's positive terminal (anode).

Attach the LED's negative terminal (cathode) to GND.

Connect one terminal of the pushbutton to digital pin 3.

Connect the diagonally opposite terminal of the pushbutton to GND.


**
**2. ESP32 Configuration****

Route GPIO 5 through a resistor to the LED's anode.

Connect the LED's cathode to the board's GND.


3. Attach one terminal of the pushbutton to GPIO 


4. Connect the diagonally opposite button terminal to GND.

Important: When installing the pushbutton, ensure that connections are made across diagonally opposite terminals. On a standard four-legged pushbutton, terminals positioned on the same side are internally connected.



**Simulation Procedure**

Follow these steps to execute and test the project:

Access Wokwi and create a new simulation workspace.

Select either the Arduino Uno or ESP32 DevKit V1 as the target microcontroller.

Insert the required electronic components: an LED, a suitable resistor, and a pushbutton.

Reproduce the circuit connections according to the pin assignments provided above.


Open the appropriate project directory and transfer its source code into the Wokwi code editor.

Initiate the simulation by selecting Start Simulation.

Press the pushbutton repeatedly to observe the LED alternate between its ON and OFF states.



The successful execution of the simulation confirms that both microcontrollers can perform the intended digital input detection and output switching operation.
