# ECE528 Final Project - Robotic Pet

## Objective
The objective of this project was to make a robotic pet with happiness and hunger levels that require care and interaction, and allows the user to control and interact with the pet using a PS4 controller.

## Background and Methodology
The robotic pet’s food level will be represented by the brightness of the red LED on the MSP432 Launchpad board, while the RGB LED will represent its happiness level by displaying different colors. As the pet’s hunger decreases, the red LED will become dimmer. The RGB LED changes from green to yellow, blue, and red as the pet's happiness level decreases. 

A PS4 controller is used to interact with the robotic pet. When the X button is pressed, the pet will dance, which increases its happiness level. When the triangle button is pressed and held, the user will be able to manually control the pet’s movement using the controller’s joystick.

Pressing the square button will feed the pet. When the circle button is pressed, the pet will go on an autonomous walk using a random number generator to determine its movements. Bumper switches are used to detect obstacles, which allows the pet to back up and turn away and continue walking. Completing a walk increases the pet's hunger level. If either the food or happiness level reaches zero, the pet throws a tantrum by alternating between spinning left and right until its needs are addressed. During this state, the pet cannot be manually controlled. 

An ESP32 microcontroller will be used to establish Bluetooth communication between the controller and the pet. The ESP32 will use the Bluepad32 library to receive inputs from the PS4 controller and give the corresponding commands to the MSP432 microcontroller through UART. 

A finite state machine (FSM) is used to keep track of the pet's current activity and determine which functions control the motors. This lets certain behaviors to take priority over others and prevents conflict between behaviors. 

## System Architecture
<img width="541" height="541" alt="blockdiagram3" src="https://github.com/anna-bagdishyan/ECE528_Final_Project/blob/main/Screenshots/block_diagram.png" />

## Interfaces and Peripherals
| Function | Pin | Description |
| --- | --- | --- |
| X (PS4 Controller) | N/A (Bluetooth) | The robotic pet will dance when the user holds X. |
| △ (PS4 Controller) | N/A (Bluetooth) | Manual control over the robotic pet when △ is held. |
| □ (PS4 Controller) | N/A (Bluetooth) | Pressing □ will restore the pet's hunger by feeding. |
| ○ (PS4 Controller) | N/A (Bluetooth) | The robotic pet will go on a “walk” when the user presses ○. |
| RGB LED | P2.0-P2.2 | Represents the pet's happiness level by displaying green, yellow, blue, or red. |
| Red LED | P1.0 | The red LED will indicate the pet’s hunger level. |
| ESP32 UART TX | GPIO 17 | Transmits controller commands from the ESP32 to the MSP432. |
| MSP432 UART RX | P3.2 | Receives commands from the ESP32 to control the robotic pet. |

The ESP32 handles Bluetooth communication with the PS4 controller using the Bluepad32 library. It receives inputs from the controller and sends the corresponding commands to the MSP432 through UART at a baud rate of 9600. The MSP432 is used to manage the pet’s behaviors, control the motors, read the bumper switches, and update the LEDs.

## Verification and Testing
To verify the design, each behavior was tested individually. Communication between the PS4 controller, ESP32, and MSP432 was first verified using the serial terminal to ensure that the correct commands were being sent and received. For hunger and happiness, the values were monitored through the serial terminal to check that the LEDs changed accordingly. For dancing and walking, the motor speeds and movements were adjusted until the desired movements were observed. 

## Video Demonstration
[Demonstration Video Result](https://drive.google.com/file/d/17Dupo6ys-Wrxz99HXrk58GibRlGzcEnR/view?usp=sharing)


