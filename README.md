# Arduino-Based Fire-Fighting Robot

An Arduino Uno–based mobile robot prototype that uses three flame sensors to detect the direction of a flame, moves toward the detected source, aims a water nozzle with a servo motor, and switches a mini water pump through a driver circuit.

## Project photographs

![Robot assembly](images/robot-assembly.jpg)
*Assembled prototype showing the chassis, Arduino Uno, wiring, servo and tubing.*

![Underside and motors](images/robot-bottom-view.jpg)
*Underside view showing the four DC gear motors and sensor modules.*

![Electronics layout](images/robot-electronics.jpg)
*Electronics arrangement and controller connections.*

## Hardware
- Arduino Uno
- Three flame sensor modules (left, centre and right)
- L298N motor driver
- Four DC gear motors and wheels
- SG90 servo motor
- Mini DC water pump and tubing
- MOSFET pump driver and flyback diode
- Chassis, battery supply and connecting wires

## Software
- Arduino IDE
- Arduino Servo library

## Working principle
1. Three flame sensors provide left, centre and right readings.
2. The Arduino compares the readings against configured thresholds.
3. The motor driver controls the robot's movement toward the detected direction.
4. When the robot is close to the flame, it stops and adjusts the nozzle using the servo.
5. The Arduino switches the pump driver to spray water for a short interval.

## Pin mapping in the supplied sketch

| Function | Arduino pin |
|---|---|
| Motor driver input 1 | D11 |
| Motor driver input 2 | D10 |
| Motor driver input 3 | D9 |
| Motor driver input 4 | D8 |
| Left flame sensor | A0 |
| Centre flame sensor | A1 |
| Right flame sensor | A2 |
| Servo signal | D6 |
| Pump driver control | D7 |

The pump must be powered from a suitable external supply through its MOSFET/driver stage, not directly from an Arduino I/O pin. Ensure grounds are correctly referenced and the motor/pump supply is appropriate for the components.

## Future improvements
- Add temperature and smoke sensing.
- Add wireless status monitoring or IoT telemetry.
- Add obstacle detection and safer navigation.
- Improve nozzle aiming and sensor calibration.

## Author
**Jashwanth Uppala**  
Electronics and Communication Engineering (ECE)

> **Safety:** This is an educational prototype, not a certified fire-safety device. Test only in a controlled environment with appropriate supervision. Do not use it to fight real fires or as a replacement for certified fire-protection equipment.
