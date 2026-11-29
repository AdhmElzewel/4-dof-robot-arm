# 4-dof-robot-arm

Pick-and-place color sorting with a 4-DOF robot arm, controlled by an Arduino Uno.

The sketch in `Pick_and_Place_Color_Sorting_Object_4DOF_RobotArm.ino`:

1. Detects an object with an HC-SR04 ultrasonic sensor.
2. Reads its color with a TCS230 color sensor.
3. Computes the arm's joint angles with inverse kinematics from the link lengths (L1-L4).
4. Drives the four joint servos and the gripper through the pick, move and place sequence for that color's drop-off position.

## Hardware

- 4-DOF servo robot arm with gripper
- Arduino Uno
- HC-SR04 ultrasonic sensor (pins 7, 8)
- TCS230 color sensor (pins A1-A5)
- Servos on pins 9, 5, 10, 6 and gripper on pin 3

Upload the sketch with the Arduino IDE.
